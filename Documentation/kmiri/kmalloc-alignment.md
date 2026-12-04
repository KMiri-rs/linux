# kmalloc / krealloc 对齐机制分析

> 基于本树(Linux,仅启用 SLUB)源码分析,行号对应当前工作区。
> 关键文件:`include/linux/slab.h`、`mm/slub.c`、`mm/slab_common.c`。

## 1. `krealloc_node_align` 与 `krealloc` 的区别

`krealloc_node_align` 是底层最通用的函数,`krealloc` 是它的特例。关系见 `include/linux/slab.h:588-593`:

```c
#define krealloc_node_align(p, new_size, align, flags, nid) \
	alloc_hooks(krealloc_node_align_noprof(p, PASS_TOKEN_PARAMS(new_size, __kmalloc_token(new_size)), align, flags, nid))

#define krealloc_node(_o, _s, _f, _n)	krealloc_node_align(_o, _s, 1, _f, _n)
#define krealloc(...)			krealloc_node(__VA_ARGS__, NUMA_NO_NODE)
```

展开链:

```
krealloc(p, size, flags)
  → krealloc_node(p, size, flags, NUMA_NO_NODE)
    → krealloc_node_align(p, size, 1, flags, NUMA_NO_NODE)
```

### 区别总结

| | `krealloc` | `krealloc_node_align` |
|---|---|---|
| 签名 | `krealloc(p, new_size, flags)` | `krealloc_node_align(p, new_size, align, flags, nid)` |
| **align** | 固定为 `1`(任意地址都满足) | 由调用者指定 |
| **nid** | 固定为 `NUMA_NO_NODE`(不关心节点) | 由调用者指定目标 NUMA 节点 |

`krealloc_node` 是中间态:多了 `nid`,但 `align` 仍为 `1`。

### 两个参数的语义(`mm/slub.c:__do_krealloc`)

**`align`(对齐)**:在决定"原地扩容"还是"重新分配"时起作用。`mm/slub.c:6920-6922`:

```c
/* If the old object doesn't satisfy the new alignment, allocate a new one */
if (!IS_ALIGNED((unsigned long)p, align))
    goto alloc_new;
```

即:旧对象地址不满足 `align` 时,即使 `new_size <= ks` 也放弃原地复用,转而 `kmalloc` 新内存。

**`nid`(NUMA 节点)**:在设置 `__GFP_THISNODE` 时生效。`slub.c:6912-6914`:

```c
if (unlikely(flags & __GFP_THISNODE) && nid != NUMA_NO_NODE &&
	     nid != page_to_nid(virt_to_page(p)))
    goto alloc_new;
```

即:要求分配到特定节点而旧对象不在该节点时,重新分配。

## 2. `krealloc_node_align` 一定采用 SLUB/SLAB 吗?

结论:**不是严格意义的"一定走 slab 缓存",而是永远走 kmalloc(本树即 SLUB)接口,底层按大小分叉,且绝不 fallback 到 vmalloc。**

### 2.1 分配器层面:本树只有 SLUB

`mm/Makefile:72` 直接 `obj-y += slub.o`,目录里没有 `slab.c` / `slob.c`(经典 SLAB、SLOB 均已移除)。所以 `krealloc_node_align_noprof` 唯一实现在 `mm/slub.c:6957`。

### 2.2 大小层面:大对象绕过 slab 缓存,走页分配器

分配路径:

```
krealloc_node_align → __do_krealloc → (重分配时) __kmalloc_node_track_caller_noprof
                                        → __do_kmalloc_node
```

`__do_kmalloc_node`(`slub.c:5394`)按大小分叉:

```c
if (unlikely(size > KMALLOC_MAX_CACHE_SIZE)) {
    ret = __kmalloc_large_node_noprof(size, flags, node);   // 页分配器(伙伴系统)
    ...
    return ret;
}
...
s = kmalloc_slab(size, b, flags, token, ac->alloc_flags);
ret = slab_alloc_node(s, flags, node, ac);                  // slab 缓存
```

- **`size <= KMALLOC_MAX_CACHE_SIZE`**:从 kmalloc 的 slab 缓存(kmalloc-* caches)分配,`slab_alloc_node`。
- **`size > KMALLOC_MAX_CACHE_SIZE`**:直接 `__kmalloc_large_node` → 页分配器(伙伴系统)。

大块内存虽不经 slab 缓存,但仍是 **kmalloc 语义**(物理连续、直接映射、`kfree` 释放),不是 vmalloc。`krealloc` 里对大对象原地扩容的对应判断在 `slub.c:6894-6898`:拿不到 slab 就当 "Big kmalloc object",用 `page_size(page)` 作为当前容量 `ks`。

### 2.3 它不做 vmalloc fallback

`krealloc_node_align` kmalloc 失败就返回 `NULL`,**不会**退回 vmalloc。需要回退的是 `kvrealloc_node_align`(`slub.c:7101`):

```c
void *kvrealloc_node_align_noprof(...) {
    if (is_vmalloc_addr(p))
        return vrealloc_node_align_noprof(...);
    n = krealloc_node_align_noprof(...);      // 先试 kmalloc
    if (!n) {
        n = __kvmalloc_node_noprof(...);       // 失败 → kvmalloc(vmalloc) 回退
        ...
    }
}
```

## 3. `KMALLOC_MAX_CACHE_SIZE` 的值

定义在 `include/linux/slab.h:666-675`:

```c
#define KMALLOC_SHIFT_HIGH	(PAGE_SHIFT + 1)
#define KMALLOC_SHIFT_MAX	(MAX_PAGE_ORDER + PAGE_SHIFT)

#define KMALLOC_MAX_SIZE	(1UL << KMALLOC_SHIFT_MAX)
#define KMALLOC_MAX_CACHE_SIZE	(1UL << KMALLOC_SHIFT_HIGH)   // = 2 * PAGE_SIZE
```

```
KMALLOC_MAX_CACHE_SIZE = 1 << (PAGE_SHIFT + 1) = 2 * PAGE_SIZE
```

| 页面大小 (`PAGE_SIZE`) | `PAGE_SHIFT` | `KMALLOC_MAX_CACHE_SIZE` |
|---|---|---|
| 4 KiB(x86_64 默认) | 12 | **8 KiB** |
| 16 KiB(arm64 部分配置) | 14 | 32 KiB |
| 64 KiB(arm64 64K 页) | 16 | 128 KiB |

注释(`slab.h:663-665`):SLUB 直接把 order-1(2 页)内的请求放进 slab 缓存,更大的交给页分配器。

语义边界(`slub.c:5401`):

- `size <= KMALLOC_MAX_CACHE_SIZE` → slab 缓存;
- `size >  KMALLOC_MAX_CACHE_SIZE` → 页分配器(严格大于才绕过;8 KiB 本身仍走 slab)。

x86_64、4KB 页下,阈值 = **8192 字节(8 KiB)**。

## 4. SLUB 小对齐的处理

核心:**对齐不是运行时算出来的,而是通过 slab 缓存本身内置保证的**——每个 kmalloc 缓存 = 固定尺寸 + 固定对齐。

### 4.1 每个缓存的对齐 = 该缓存 size 的最大 2 幂因子

`slab_common.c:701-717`(`create_boot_cache`):

```c
unsigned int align = ARCH_KMALLOC_MINALIGN;
...
if (flags & SLAB_KMALLOC)
    align = max(align, 1U << (ffs(size) - 1));   // size 的最大 2 幂因子
kmem_args.align = calculate_alignment(flags, align, size);
```

> kmalloc caches guarantee alignment of at least the largest power-of-two divisor of the size. For power-of-two sizes, it is the size itself.

即 kmalloc 缓存的自然对齐 = size 的最大 2 幂因子(kmalloc-8 对齐 8、kmalloc-96 对齐 32、kmalloc-8k 对齐 8k)。

`calculate_alignment`(`slab_common.c:128-150`)再约束:

```c
align = max(align, arch_slab_minalign());      // 不低于 ARCH_SLAB_MINALIGN
return ALIGN(align, sizeof(void *));           // 向上取整到指针大小(8)
```

### 4.2 尺寸桶:请求被"向上归整"到某个缓存

`kmalloc_slab()` → `__kmalloc_index()`(`slab.h:798-838`)把 size 映射到缓存索引。小尺寸映射表 `kmalloc_size_index[24]`(`slab_common.c:763-788`),条目 = `size / 8` 对应的索引:

```c
u8 kmalloc_size_index[24] = {
	3,  /* 8   → kmalloc-8   */
	4,  /* 16  → kmalloc-16  */
	5,  /* 24  → kmalloc-32  */
	5,  /* 32  → kmalloc-32  */
	6,  /* 40  → kmalloc-64  */
	6,  /* 48  → kmalloc-64  */
	6,  /* 56  → kmalloc-64  */
	6,  /* 64  → kmalloc-64  */
	1,  /* 72  → kmalloc-96  */
	1,  /* 80  → kmalloc-96  */
	...
	7,  /* 128 → kmalloc-128 */
	2,  /* 136 → kmalloc-192 */
	...
	2   /* 192 → kmalloc-192 */
};
```

对应 `kmalloc_info[]`(`slab_common.c:879-902`):索引 0..13 = 0, 96, 192, 8, 16, 32, 64, 128, 256, 512, 1k, 2k, 4k, 8k。

所以请求 56 字节 → 落 kmalloc-64 → 天然 64 对齐;请求 80 字节 → 落 kmalloc-96 → 天然 32 对齐(96=32×3)。对齐由缓存"内置",无需逐次运算。

### 4.3 上限与 DMA 提升

`new_kmalloc_cache`(`slab_common.c:962-1020`):

```c
unsigned int minalign = __kmalloc_minalign();   // = max(dma_get_cache_alignment(), arch_slab_minalign())
...
if (minalign > ARCH_KMALLOC_MINALIGN) {
    aligned_size = ALIGN(aligned_size, minalign);
    ...
}
```

只有 DMA/arch 要求比 `ARCH_KMALLOC_MINALIGN` 更大时,才把缓存尺寸整体 `ALIGN` 上去(选择更大的缓存)。小缓存自然对齐最大到 32(96、192 是 3×2^n 的"不整"桶),索引设计的上限是 256 字节(`slab_common.c:909-912`)。

### 4.4 默认数值(x86_64)

- `ARCH_SLAB_MINALIGN` / `ARCH_KMALLOC_MINALIGN` 默认都是 `__alignof__(unsigned long long)` = **8**。另外,`include/linux/cache.h` 会在未定义 `ARCH_DMA_MINALIGN` 时给出默认值并定义 `ARCH_HAS_DMA_MINALIGN`,因此此处不应写成"x86 没定义 `ARCH_HAS_DMA_MINALIGN`"。
- 因此 `__kmalloc_minalign()` = 8,不触发对齐提升。

## 5. `krealloc_node_align` 实际对齐结果示例

关键结论:

> **`align` 参数不是"请给我 N 对齐"的请求,而只是"原地复用判断":`IS_ALIGNED(p, align)` 成立才复用旧指针,否则重分配。最终对齐由 `new_size` 落的桶(桶自然对齐)决定。**

证据在 `__do_krealloc`(`slub.c:6873-6946`),`align` 只出现在 `slub.c:6921` 的复用判断,`alloc_new` 的 `__kmalloc_node_track_caller_noprof`(`slub.c:6946`)**不接收 align**。这也正是 kernel-doc 那句 *"Only alignments up to those guaranteed by kmalloc() will be honored"* 的含义。

### 桶 → 自然对齐表(x86_64,`KMALLOC_MIN_SIZE=8`)

| 请求 size 范围 | 落到的桶 | 自然对齐 |
|---|---|---|
| 1–8 | kmalloc-8 | 8 |
| 9–16 | kmalloc-16 | 16 |
| 17–32 | kmalloc-32 | 32 |
| 33–64 | kmalloc-64 | 64 |
| 65–96 | kmalloc-96 (=32×3) | 32 |
| 97–128 | kmalloc-128 | 128 |
| 129–192 | kmalloc-192 (=64×3) | 64 |
| 193–256 | kmalloc-256 | 256 |
| … | …(2 幂桶) | = size |
| 4097–8192 | kmalloc-8k | 8192 |
| > 8192 | 页分配器 | `4096 << get_order(size)`(≥ 16k) |

### 示例

**① 大小够、对齐够 → 原地复用,返回原指针**

```c
p = kmalloc(100);        // 落 kmalloc-128,自然对齐 128
q = krealloc_node_align(p, 100, 8, GFP_KERNEL, NUMA_NO_NODE);
// new_size=100 ≤ 128,align=8,IS_ALIGNED(p,8) 恒真 → q == p,仍是 128 对齐
```

**② 大小不够 → 增长驱动重分配,最终对齐 = 新桶自然对齐**

```c
p = kmalloc(100);        // kmalloc-128,对齐 128
q = krealloc_node_align(p, 200, 1, GFP_KERNEL, NUMA_NO_NODE);
// new_size=200 > 128 → alloc_new;200 落 kmalloc-256 → q 是 256 对齐
// align=1 没起作用,是 size 增长触发的
```

**③ `align` 超出 kmalloc 保证 → 强制重分配,但新对齐 = 新桶自然对齐(甚至更小)**

这是最反直觉的一条:

```c
p = kmalloc(16);         // kmalloc-16,对齐 16
q = krealloc_node_align(p, 16, 32, GFP_KERNEL, NUMA_NO_NODE);
// 32 > 16,IS_ALIGNED(p,32) 不一定成立 → alloc_new
// 但 16 仍落 kmalloc-16 → q 还是 16 对齐!请求 32 并未被满足
```

把这条再拆成两步看会更清楚:

1. `align=32` 只用于检查旧指针能否复用(`IS_ALIGNED(p, 32)`)。
2. 一旦进入 `alloc_new`,分配调用是 `__kmalloc_node_track_caller_noprof(new_size, ...)`,并不接收 `align`;因此新指针对齐仍由 `new_size` 选中的 kmalloc 桶决定。

可对比两个场景(都以 `p = kmalloc(16)` 为起点):

```c
// A) 旧指针刚好 32 对齐:允许复用
q1 = krealloc_node_align(p, 16, 32, GFP_KERNEL, NUMA_NO_NODE);
// 若 IS_ALIGNED(p, 32) 为真,则 q1 == p

// B) 旧指针不是 32 对齐:触发重分配
q2 = krealloc_node_align(p, 16, 32, GFP_KERNEL, NUMA_NO_NODE);
// 若 IS_ALIGNED(p, 32) 为假,则进入 alloc_new
// 但 new_size=16 仍落 kmalloc-16,所以 q2 的保证对齐仍是 16,不是 32
```

因此 `krealloc_node_align` 的 `align` 应理解为"复用门槛",而不是"新分配强制对齐参数"。

更极端:

```c
p = kmalloc(64);         // kmalloc-64,对齐 64
q = krealloc_node_align(p, 8, 128, GFP_KERNEL, NUMA_NO_NODE);
// 128 > 64 → 重分配;8 落 kmalloc-8 → q 只有 8 对齐!
// 请求 128,实际拿到 8 对齐 —— align 绝不是"分配请求"
```

**④ 缩小 size 不会真正缩桶**

```c
p = kmalloc(200);        // kmalloc-256,对齐 256
q = krealloc_node_align(p, 64, 64, GFP_KERNEL, NUMA_NO_NODE);
// new_size=64 ≤ 256,align=64 ≤ 256 → 原地复用,q == p,仍是 kmalloc-256 / 256 对齐
```

**⑤ `__GFP_THISNODE` + `nid` 触发跨节点重分配(即使大小、对齐都够)**

```c
p = kmalloc_node(64, GFP_KERNEL, node0);   // node0 上的 kmalloc-64,对齐 64
q = krealloc_node_align(p, 64, 64, GFP_KERNEL | __GFP_THISNODE, node1);
// size 够、align 够,但 __GFP_THISNODE && node1 != page_to_nid(p)
// → alloc_new 到 node1,q 在 node1 上,kmalloc-64 / 64 对齐
```

**⑥ 大对象(>8k)走页分配器,对齐 = 向上取整的 2 幂**

```c
p = kmalloc(9000);       // >8192 → 页分配器,get_order(9000)=2,对齐 16k
q = krealloc_node_align(p, 16384, 4096, GFP_KERNEL, NUMA_NO_NODE);
// new_size=16384 ≤ 16k,原地;对齐 4096 ≤ 16k → 复用
```

### 建模规则(精确版)

```
最终对齐 = (原地复用 ? 原指针的桶自然对齐 : new_size 落桶的自然对齐)
复用条件 = (p 非空) && (new_size ≤ ks) && IS_ALIGNED(p, align)
           && !(__GFP_THISNODE && nid 有效 && nid != page_to_nid(p))
```

`align` 只进入第二个 `IS_ALIGNED` 判断,绝不进入分配结果。这一点与 `__kvmalloc_node_noprof`(`align` 会一路传给 `__vmalloc_node_range_noprof`,真正生效)相反,建模时需区别对待。

## 6. 程序分析工具的对齐冲突处理

核心:把两个概念拆开——**requirement(访问需求,类型/语义)** 与 **guarantee(分配器保证,指针元数据)**。二者之间不存在"冲突",只有"够不够"的判断,因为对齐是**向下封闭**的偏序(16 对齐 ⇒ 8 对齐 ⇒ 4 对齐)。

### 6.1 两个不同的量

| | 来源 | 性质 | 例子 |
|---|---|---|---|
| **requirement(需求)** | 类型/访问语义 | 访问的前置条件 | `*u32` 要 4、`*u64` 要 8、`*__m256` 要 32 |
| **guarantee(保证)** | 分配器 | 指针携带的事实 | `malloc` 给 16、`aligned_alloc(32)` 给 32、`kmalloc` 给 8 |

程序说"按 4 字节访问"、OS 给"16 字节对齐",**不是冲突**(16 ≥ 4,子集关系成立)。工具的正确动作是子集/上界判断:

```
访问合法  ⇔  guarantee(指针) ≥ requirement(访问)
```

### 6.2 建模方式

把对齐当作指针的**元数据(下界)**,而非"算地址余数":

- 分配时按保证设置 `ptr.align = guarantee`;
- 传播时通过 cast/加法保持下界;
- 访问时检查 `ptr.align >= alignof(T)`,不满足才报"未对齐访问"。

Miri 正是如此——用抽象地址,拿不到真实 `addr % N`,所以把"至少 N 对齐"作为元数据,做符号化子集判断。

### 6.3 建模"契约"还是"实际"

guarantee 取哪个值决定漏报/误报方向:

- **建模过强**(假设 guarantee 比实际大)→ **漏报**(放过依赖不存在对齐的 bug),损害 soundness。
- **建模过弱**(假设 guarantee 比实际小)→ **误报**(把正确代码报错),损害可用性。
- **正解 = 建模"规定的保证"(契约)**。`malloc` 的契约是 `alignof(max_align_t)`(x86_64 = 16),不是 glibc 某次恰好给的 32;`aligned_alloc(32,n)` 的契约才是 32。

### 6.4 内核活例:kmalloc 的"实际 > 契约"

SLUB 的 `kmalloc` **实际**给"桶自然对齐",但内核向编译器/分析器**承诺**的只有 `ARCH_KMALLOC_MINALIGN`(= 8)。`include/linux/slab.h:650-655`:

```c
/*
 * kmalloc and friends return pointers aligned to both ARCH_KMALLOC_MINALIGN
 * and ARCH_SLAB_MINALIGN, but here we only assume the former alignment.
 */
#define __assume_kmalloc_alignment __assume_aligned(ARCH_KMALLOC_MINALIGN)
#define __assume_slab_alignment __assume_aligned(ARCH_SLAB_MINALIGN)
```

即内核自己都只 `assume` 8,尽管 SLUB 实际给的更多。

工具取哪个取决于目标:

- **契约级工具**(可移植性/API 正确性分析):取 `ARCH_KMALLOC_MINALIGN = 8`。依赖"kmalloc(64) 一定 64 对齐"会判为依赖实现细节。
- **忠实级工具(KMiri)**:取**实际桶自然对齐**——忠实复现真实内核、在真实内核代码里找真 bug;真实内核代码大量依赖桶对齐,只按 8 建模会产生海量误报。

两者都对,差别在目标。这是 KMiri 需显式拍板的建模决策,且要与 `__kmalloc_index` + `kmalloc_info[]` + `max(8, size 最大 2 幂因子)` 保持同步。

### 6.5 真正的"冲突"长什么样

真正触发对齐报错的只有两种:

1. **程序声称的比保证的还大**(真 bug):

   ```c
   void *p = malloc(32);            // guarantee = 16
   __m256 *v = (__m256 *)p;        // requirement = 32 > 16 → 报错
   ```

   要合法的 32 对齐,需 `aligned_alloc(32, …)` / `posix_memalign`。内核 `kmalloc` 接口并不存在 `GFP_ALIGN32` 或 `__kmalloc_node(..., align, ...)` 这类对齐参数路径。

2. **模型与事实不符**(建模错误,修模型,非语义冲突):工具假设的 guarantee ≠ 分配器实际的 guarantee(过强→漏报,过弱→误报)。

## 7. 结论速览

1. `krealloc` = `krealloc_node_align` 的特例(align=1、nid=NUMA_NO_NODE)。
2. `krealloc_node_align` 永远走 kmalloc(SLUB),大对象落页分配器但仍是 kmalloc 语义,不做 vmalloc 回退(vmalloc 回退是 `kvrealloc*` 的职责)。
3. `KMALLOC_MAX_CACHE_SIZE = 2 * PAGE_SIZE`,x86_64 下为 8 KiB。
4. SLUB 小对齐靠缓存"内置"。在常见默认配置下可近似写为: 对齐 ≈ `max(ARCH_KMALLOC_MINALIGN, size 最大 2 幂因子)`,经 `__kmalloc_index` + `kmalloc_info[]` 选桶实现;更严格地还会受 `minalign`/`calculate_alignment` 约束。
5. `krealloc_node_align` 的 `align` 只用于原地复用判断,不进入分配结果;最终对齐 = 新 size 落桶的自然对齐。
6. 对齐分析框架 = guarantee ≥ requirement;KMiri 应建模 SLUB 的实际桶自然对齐,并与 kmalloc 桶映射实现严格一致。
