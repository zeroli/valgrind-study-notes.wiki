## `search_transtab` 函数代码逻辑分析

这是 Valgrind 翻译表（Translation Table）中的核心查找函数，用于根据客户机地址（guest address）查找对应的翻译代码。

### **函数签名**
```c
Bool VG_(search_transtab) ( 
    /*OUT*/Addr*  res_hcode,   // 输出：主机代码地址
    /*OUT*/SECno* res_sNo,     // 输出：扇区编号
    /*OUT*/TTEno* res_tteNo,   // 输出：翻译表条目编号
    Addr          guest_addr,   // 输入：要查找的客户机地址
    Bool          upd_cache )   // 输入：是否更新快速缓存
```

### **核心数据结构**
- **Sector（扇区）**：翻译表被分成多个扇区，每个扇区包含：
  - `htt`：哈希表（大小为 `N_HTTES_PER_SECTOR` = 65521）
  - `ttC` 和 `ttH`：翻译表条目数组
- **sector_search_order[]**：扇区搜索顺序数组，作为启发式优化

### **算法逻辑**

#### **1. 初始化阶段** ([line 1928-1933](coregrind/m_transtab.c#L1928-L1933))
```c
vg_assert(init_done);
n_full_lookups++;
kstart = HASH_TT(guest_addr);
vg_assert(kstart >= 0 && kstart < N_HTTES_PER_SECTOR);
```
- 验证初始化完成
- 统计完整查找次数
- 使用 `HASH_TT()` 计算哈希值（XOR 高低32位，循环右移7位，模 65521）
- `kstart` 是所有扇区的共同起始探测位置

#### **2. 扇区遍历** ([line 1938-1940](coregrind/m_transtab.c#L1938-L1940))
```c
for (i = 0; i < n_sectors; i++) {
   sno = sector_search_order[i];
   if (UNLIKELY(sno == INV_SNO))
      return False;
```
- 按 `sector_search_order[]` 顺序搜索扇区（不是简单的 0, 1, 2...）
- 这个顺序会动态调整，最近命中的扇区会靠前

#### **3. 哈希表线性探测** ([line 1943-1975](coregrind/m_transtab.c#L1943-L1975))
```c
k = kstart;
for (j = 0; j < N_HTTES_PER_SECTOR; j++) {
   n_lookup_probes++;
   tti = sectors[sno].htt[k];
```
在当前扇区的哈希表中进行线性探测：

**找到匹配条目：**
```c
if (tti < N_TTES_PER_SECTOR
    && sectors[sno].ttC[tti].entry == guest_addr) {
```
- 验证 `tti` 是有效索引（不是 `HTT_EMPTY`=0xFFFE 或 `HTT_DELETED`=0xFFFF）
- 比较客户机地址是否匹配

**命中后的操作：** ([line 1949-1965](coregrind/m_transtab.c#L1949-L1965))
1. **更新快速缓存**（如果 `upd_cache=True`）
2. **返回结果**：主机代码地址、扇区号、条目编号
3. **启发式优化**（MRU策略）：
   ```c
   if (i > 0) {
      Int tmp = sector_search_order[i-1];
      sector_search_order[i-1] = sector_search_order[i];
      sector_search_order[i] = tmp;
   }
   ```
   将命中的扇区与前一个扇区交换位置，使其向前移动（Move-to-Front近似）

**未命中继续探测：**
```c
if (sectors[sno].htt[k] == HTT_EMPTY)
   break;  // 遇到空槽，说明此扇区中不存在
k++;
if (k == N_HTTES_PER_SECTOR)
   k = 0;  // 循环回到数组开头
```

#### **4. 返回结果**
- 找到匹配：返回 `True`，输出参数包含结果
- 遍历所有扇区都未找到：返回 `False`

### **关键优化技术**

1. **哈希函数**：混合高低位，循环右移，提高分布均匀性
2. **线性探测**：冲突解决策略简单高效
3. **扇区搜索顺序优化**：动态调整，最近命中的扇区优先（注释说"对大型应用，探测次数减半"）
4. **提前终止**：遇到 `HTT_EMPTY` 立即停止当前扇区的搜索

### **性能统计**
- `n_full_lookups`：完整查找次数
- `n_lookup_probes`：哈希表探测次数（用于分析平均探测深度）

这是一个典型的**开放寻址哈希表 + 多扇区分层 + MRU优化**的查找算法实现，专为高性能动态二进制翻译设计。