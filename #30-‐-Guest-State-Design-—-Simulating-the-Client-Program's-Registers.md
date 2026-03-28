# Guest State Design — Simulating the Client Program's Registers

## The Core Problem

Valgrind cannot let the client (guest) program use the real CPU registers, because Valgrind's own JIT-compiled code also needs them. The solution: **virtualize the entire CPU register file into a C struct in memory**, and make all translated code read/write that struct instead of real registers.

## Diagram 1: The Memory Layout Around the Baseblock Pointer

Source: libvex.h

At runtime, the host register `%rbp` is permanently dedicated as the **baseblock pointer**, pointing to the start of this contiguous memory region:

```
                     %rbp (dedicated host register)
                       │
                       ▼
  ┌────────────────────────────────────────┐  offset 0
  │                                        │
  │         Primary Guest State            │
  │       (VexGuestAMD64State)             │
  │                                        │
  │   All client CPU registers live here   │
  │                                        │
  │   Standard:  ~760 bytes                │
  │   AVX-512:   ~2800+ bytes              │
  │   (must be 16-aligned size)            │
  │                                        │
  ├────────────────────────────────────────┤  offset = sizeof(GuestState)
  │                                        │
  │         Shadow State 1                 │
  │    (same size as Primary)              │
  │                                        │
  │   Used by Memcheck for V-bits:         │
  │   shadow_RAX, shadow_ZMM0, etc.        │
  │   Exact 1:1 layout mirror              │
  │                                        │
  ├────────────────────────────────────────┤  offset = 2 × sizeof(GuestState)
  │                                        │
  │         Shadow State 2                 │
  │    (same size as Primary)              │
  │                                        │
  │   Used by Memcheck for origin bits     │
  │   (tracks where undefined values       │
  │    originally came from)               │
  │                                        │
  ├────────────────────────────────────────┤  offset = 3 × sizeof(GuestState)
  │                                        │
  │         VEX Spill Area                 │
  │                                        │
  │   Standard:    4,096 bytes             │
  │   AVX-512: 8,388,608 bytes            │
  │   (register allocator temporaries)     │
  │                                        │
  └────────────────────────────────────────┘

  All 4 regions: 16-byte aligned, placed back-to-back, no gaps.
```

**Key insight**: The two shadow copies exist at a _fixed offset_ from the primary state. When Memcheck instruments a `PUT(offset=16)` (write to `guest_RAX`), it simultaneously emits a `PUT(offset=16 + sizeof_guest_state)` to write the V-bits into Shadow 1 at the same relative position.

## Diagram 2: VexGuestAMD64State Struct — Exact Layout

Source: libvex_guest_amd64.h (standard) and libvex_guest_amd_AVX512.h (AVX-512)

```
 VexGuestAMD64State (Standard AVX2 build)
 ═════════════════════════════════════════

 Offset   Size   Field                 Real CPU Register
 ──────   ────   ─────                 ─────────────────
    0      8     host_EvC_FAILADDR     (internal: event check)
    8      4     host_EvC_COUNTER      (internal: event check)
   12      4     pad0                  (alignment padding)
 ─── Integer General-Purpose Registers ─────────────────────
   16      8     guest_RAX             %rax
   24      8     guest_RCX             %rcx
   32      8     guest_RDX             %rdx
   40      8     guest_RBX             %rbx
   48      8     guest_RSP             %rsp  ← stack pointer
   56      8     guest_RBP             %rbp  ← frame pointer
   64      8     guest_RSI             %rsi
   72      8     guest_RDI             %rdi
   80      8     guest_R8              %r8
   88      8     guest_R9              %r9
   96      8     guest_R10             %r10
  104      8     guest_R11             %r11
  112      8     guest_R12             %r12
  120      8     guest_R13             %r13
  128      8     guest_R14             %r14
  136      8     guest_R15             %r15
 ─── Condition Code Thunk (lazy flags) ─────────────────────
  144      8     guest_CC_OP           which operation set flags
  152      8     guest_CC_DEP1         operand 1
  160      8     guest_CC_DEP2         operand 2
  168      8     guest_CC_NDEP         non-dep info (e.g., old flags)
 ─── Other Flags & IP ──────────────────────────────────────
  176      8     guest_DFLAG           RFLAGS.DF (stored as -1 or +1)
  184      8     guest_RIP             %rip  ← instruction pointer
  192      8     guest_ACFLAG          RFLAGS.AC (0 or 1)
  200      8     guest_IDFLAG          RFLAGS.ID (0 or 1)
  208      8     guest_FS_CONST        %fs base addr (TLS)
 ─── SSE/AVX State ─────────────────────────────────────────
  216      8     guest_SSEROUND        MXCSR rounding mode
  224     32     guest_YMM0            %ymm0 (256-bit)    ← AVX2
  256     32     guest_YMM1            %ymm1               build
  ...    ...     ...                   ...                  uses
  736     32     guest_YMM16           (scratch register)   U256
 ─── x87 FPU State ─────────────────────────────────────────
  768      4     guest_FTOP            FPU stack top
  772      4     pad1
  776     64     guest_FPREG[8]        ST(0)..ST(7)
  840      8     guest_FPTAG[8]        tag bits
  848      8     guest_FPROUND         FPU rounding
  856      8     guest_FC3210          FPU condition codes
 ─── Misc ──────────────────────────────────────────────────
  864      4     guest_EMNOTE          emulation warning
  868      4     pad
  872      8     guest_CMSTART         (cache invalidation, unused amd64)
  880      8     guest_CMLEN
  888      8     guest_NRADDR          non-redirected address
  896      8     guest_SC_CLASS        syscall class (Darwin)
  904      8     guest_GS_CONST        %gs base addr
  912      8     guest_IP_AT_SYSCALL   RIP at last syscall
  920      8     pad3                  (16-align padding)
 ──────────────────────────────────────
  total: ~928 bytes (16-aligned)
```

### AVX-512 Variant: What Changes

Source: libvex_guest_amd_AVX512.h

```
 AVX-512 Build Differences (after offset 216):
 ═══════════════════════════════════════════════

  216      8     guest_SSEROUND
  224     64     guest_ZMM0            %zmm0  (512-bit = 64 bytes each!)   ─┐
  288     64     guest_ZMM1            %zmm1                                │
  352     64     guest_ZMM2            %zmm2                                │
  ...    ...     ...                   ...                                  │ 33 ZMM regs
 2272     64     guest_ZMM31           %zmm31                               │ × 64 bytes
 2336     64     guest_ZMM32           (scratch, like YMM16)               ─┘ = 2,112 bytes
 ─── NEW: Mask Registers ───────────────────────
 2400     64     guest_MASKREG[8]      k0–k7  (8 × 8 bytes)
 ─── x87 FPU State ─────────────────────────────
 2464      4     guest_FTOP
  ...    ...     (same as standard build)
 ──────────────────────────────────────
  total: ~2800+ bytes

  Key: #define guest_YMM0 guest_ZMM0    ← backward compatibility macros
       #define guest_YMM1 guest_ZMM1       ensure existing AVX2 code
       ...                                 still compiles unchanged
```

**Size explosion**: AVX2 build has 17 × 32 = 544 bytes of vector state; AVX-512 has 33 × 64 + 64 = 2,176 bytes — a **4× increase** in just the vector region.

## Diagram 3: How IR GET/PUT Access Guest State

All guest register accesses in VEX IR are through **byte offsets** into the struct:

```
 Guest x86-64 instruction:      add %rbx, %rax
                                    │
                                    ▼
 VEX Frontend decodes to IR:

   t0 = GET:I64(16)          ─── read 8 bytes at offset 16 = guest_RAX
   t1 = GET:I64(40)          ─── read 8 bytes at offset 40 = guest_RBX
   t2 = Add64(t0, t1)        ─── perform the addition
   PUT(16) = t2               ─── write result to offset 16 = guest_RAX
   ... (flag thunk update)

 How guest_amd64_toIR.c computes the offsets:
 ┌──────────────────────────────────────────────────────────────────┐
 │  static Int integerGuestReg64Offset ( UInt archreg ) {          │
 │      switch (archreg) {                                         │
 │          case R_RAX: return offsetof(VexGuestAMD64State,        │
 │                                      guest_RAX);    // = 16     │
 │          case R_RCX: return offsetof(VexGuestAMD64State,        │
 │                                      guest_RCX);    // = 24     │
 │          case R_RDX: return offsetof(VexGuestAMD64State,        │
 │                                      guest_RDX);    // = 32     │
 │          ...                                                    │
 │      }                                                          │
 │  }                                                              │
 └──────────────────────────────────────────────────────────────────┘

 For SIMD registers (AVX-512 build):

   putZMMReg(5, expr_512)    →  PUT(offset_of_ZMM5) = expr_512
   getZMMRegLane128(5, 0)    →  GET:V128(offset_of_ZMM5 + 0)
   getZMMRegLane128(5, 1)    →  GET:V128(offset_of_ZMM5 + 16)
   getZMMRegLane256(5, 0)    →  GET:V256(offset_of_ZMM5 + 0)
   getZMMRegLane256(5, 1)    →  GET:V256(offset_of_ZMM5 + 32)
```

**Everything is just byte offsets** — no register numbers, no register names in the IR. The IR is purely offset-based.

## Diagram 4: Dispatch Loop — %rbp Is the Key

Source: dispatch-amd64-linux.S

```
 VG_(disp_run_translations)(two_words, guest_state, host_addr):
 ═══════════════════════════════════════════════════════════════

 Caller passes:
   %rdi = two_words   (return values)
   %rsi = guest_state  (pointer to VexGuestAMD64State)
   %rdx = host_addr    (first translated block to execute)

 Preamble:
 ┌───────────────────────────────────────────────────────────┐
 │  push all callee-saved regs (rbx, r12-r15, etc.)         │
 │  finit                    // reset x87                    │
 │  fldcw 0x027F             // standard FPU control word    │
 │  ldmxcsr 0x1F80           // standard SSE control word    │
 │                                                           │
 │  movq %rsi, %rbp   ◄──── THIS IS THE CRITICAL LINE       │
 │                           %rbp = guest state pointer      │
 │                           ALL translated code uses %rbp   │
 │                           to access the guest state       │
 │                                                           │
 │  jmpq *%rdx        ◄──── jump into translated code       │
 └───────────────────────────────────────────────────────────┘

 Translated code example (from VEX backend):
 ┌───────────────────────────────────────────────────────────┐
 │  ; t0 = GET:I64(16)        →  guest_RAX                  │
 │  movq 16(%rbp), %rax       ; load from baseblock+16      │
 │                                                           │
 │  ; t1 = GET:I64(40)        →  guest_RBX                  │
 │  movq 40(%rbp), %rcx       ; load from baseblock+40      │
 │                                                           │
 │  ; t2 = Add64(t0, t1)                                    │
 │  addq %rcx, %rax                                         │
 │                                                           │
 │  ; PUT(16) = t2            →  guest_RAX                   │
 │  movq %rax, 16(%rbp)       ; store to baseblock+16       │
 └───────────────────────────────────────────────────────────┘

 Note: host %rax, %rcx here are TEMPORARY — they don't correspond
 to guest RAX/RCX. The register allocator picks whatever host
 registers are free. The "real" guest register values always live
 in the struct at %rbp+offset.
```

## Diagram 5: Lazy Flag Computation (the CC Thunk)

The most clever design decision in the guest state:

```
 Problem: x86-64 has an RFLAGS register updated by almost every
 instruction. Computing all 6 flags (O,S,Z,A,C,P) after every
 operation would be extremely expensive.

 Solution: LAZY EVALUATION via the "CC Thunk"
 ═══════════════════════════════════════════════

 Instead of computing flags, just record WHAT HAPPENED:

 ┌─────────────────────────────────────────────────────────────────┐
 │  guest_CC_OP   = which operation   (e.g., AMD64G_CC_OP_ADDQ)  │
 │  guest_CC_DEP1 = operand 1         (e.g., the result)          │
 │  guest_CC_DEP2 = operand 2         (e.g., one input)           │
 │  guest_CC_NDEP = extra info        (e.g., old flags for ADC)   │
 └─────────────────────────────────────────────────────────────────┘

 Example: addq %rbx, %rax

   IR generated:
     t0 = GET:I64(16)                    // guest_RAX
     t1 = GET:I64(40)                    // guest_RBX
     t2 = Add64(t0, t1)
     PUT(16)  = t2                       // guest_RAX = result
     PUT(144) = AMD64G_CC_OP_ADDQ        // guest_CC_OP
     PUT(152) = t2                       // guest_CC_DEP1 = result
     PUT(160) = t0                       // guest_CC_DEP2 = original RAX
     PUT(168) = <don't care>             // guest_CC_NDEP

   No flags computed yet!

 Later, when flags are actually NEEDED (e.g., jnz):

   t5 = amd64g_calculate_condition(
           AMD64_CC_OP_ADDQ,             // "it was an ADD"
           guest_CC_DEP1,                // result
           guest_CC_DEP2,                // original operand
           guest_CC_NDEP
        )

   This is a CLEAN HELPER CALL — only invoked at the consumption
   point, not at every flag-setting instruction.

 ┌──────────────────────────────────────────────────┐
 │  Why this matters for performance:                │
 │                                                  │
 │    mov $1, %rax       ← sets flags              │
 │    add $2, %rbx       ← sets flags (overwrites) │
 │    add $3, %rcx       ← sets flags (overwrites) │
 │    jnz somewhere      ← reads flags             │
 │                                                  │
 │  Only the LAST CC thunk matters. The IR optimizer│
 │  eliminates the first two thunk writes as dead   │
 │  code → massive speedup.                        │
 └──────────────────────────────────────────────────┘
```

## Diagram 6: The VexGuestLayout — Telling Tools About the State

Source: libvex.h

```
  VexGuestLayout  (provided to tool instrumentation callbacks)
  ═══════════════════════════════════════════════════════════

  typedef struct {
      Int total_sizeB;          // e.g., 928 (AVX2) or ~2800 (AVX-512)
      Int offset_SP;            // 48  (guest_RSP)
      Int sizeof_SP;            // 8
      Int offset_FP;            // 56  (guest_RBP)
      Int sizeof_FP;            // 8
      Int offset_IP;            // 184 (guest_RIP)
      Int sizeof_IP;            // 8
      Int n_alwaysDefd;         // number of "always defined" regions
      struct {
          Int offset;
          Int size;
      } alwaysDefd[24];         // regions Memcheck always treats as defined
  } VexGuestLayout;

  The "alwaysDefd" array tells Memcheck:
  ┌───────────────────────────────────────────────────────────────────┐
  │  "These parts of the guest state are ALWAYS valid — don't track  │
  │   V-bits for them, just assume they're defined."                 │
  │                                                                  │
  │  Includes:                                                       │
  │   · host_EvC_FAILADDR, host_EvC_COUNTER (internal bookkeeping)  │
  │   · guest_CC_OP         (the thunk operation code)               │
  │   · guest_CC_NDEP       (non-dependent data, always safe)        │
  │   · guest_DFLAG         (always -1 or +1)                        │
  │   · guest_IDFLAG, guest_ACFLAG                                   │
  │   · guest_CMSTART, guest_CMLEN                                   │
  │   · guest_EMNOTE, guest_IP_AT_SYSCALL, etc.                      │
  │                                                                  │
  │  This avoids false positives and reduces shadow computation.     │
  └───────────────────────────────────────────────────────────────────┘
```

## Diagram 7: How Memcheck Shadows the Guest State

```
  %rbp + 0                    %rbp + S                   %rbp + 2S
  │                           │                          │
  ▼                           ▼                          ▼
  ┌───────────────────┐       ┌───────────────────┐      ┌───────────────────┐
  │ Primary Guest     │       │ Shadow 1 (V-bits) │      │ Shadow 2 (Origin) │
  │                   │       │                   │      │                   │
  │ off 16: RAX=0x42  │       │ off 16: 0x00      │      │ off 16: 0x0       │
  │   (defined value) │       │ (all bits defined) │      │ (no origin)       │
  │                   │       │                   │      │                   │
  │ off 24: RCX=????  │       │ off 24: 0xFF..FF  │      │ off 24: 0x12340002│
  │   (uninitialized) │       │ (all bits undef!) │      │ (came from alloc  │
  │                   │       │                   │      │  #0x1234, byte 2) │
  │                   │       │                   │      │                   │
  │ off 224: ZMM0     │       │ off 224: shadow   │      │ off 224: origin   │
  │   [64 bytes data] │       │ [64 bytes V-bits] │      │ [64 bytes origins]│
  │                   │       │                   │      │                   │
  └───────────────────┘       └───────────────────┘      └───────────────────┘
                  S = sizeof(VexGuestAMD64State)

  When VEX generates:                   Memcheck also emits:
  ─────────────────────                 ────────────────────
  t0 = GET:I64(16)                      t_v = GET:I64(16 + S)
                                        //  read V-bits for RAX

  PUT(16) = t2                          PUT(16 + S) = t_v2
                                        //  write V-bits for RAX

  The same offset arithmetic, just shifted by total_sizeB.
```

## Summary: Why This Design Works Well

```
 ┌──────────────────┬──────────────────────────────────────────────┐
 │ Design Choice    │ Benefit                                      │
 ├──────────────────┼──────────────────────────────────────────────┤
 │ Flat C struct    │ Simple, efficient: just load/store at offset │
 │                  │ No virtual dispatch, no hash lookups         │
 ├──────────────────┼──────────────────────────────────────────────┤
 │ %rbp dedicated   │ Every guest reg access = one mov instruction │
 │ as baseblock ptr │ e.g., movq 16(%rbp), %rax                   │
 ├──────────────────┼──────────────────────────────────────────────┤
 │ Offset-based IR  │ Architecture independent at IR level:        │
 │ (GET/PUT)        │ GET(offset, type) works for any guest arch   │
 ├──────────────────┼──────────────────────────────────────────────┤
 │ Lazy CC thunk    │ Flags computed only when needed (~90% elim.) │
 ├──────────────────┼──────────────────────────────────────────────┤
 │ Shadow at fixed  │ Tool instrumentation is trivial:             │
 │ offset           │ shadow_off = real_off + sizeof(guest_state)  │
 ├──────────────────┼──────────────────────────────────────────────┤
 │ alwaysDefd[]     │ Avoid tracking internal/constant fields      │
 │                  │ → fewer false positives, less overhead        │
 ├──────────────────┼──────────────────────────────────────────────┤
 │ #define YMM→ZMM  │ AVX-512 reuses AVX2 code paths transparently│
 │ compatibility    │ Only the struct layout and sizes change       │
 └──────────────────┴──────────────────────────────────────────────┘
```