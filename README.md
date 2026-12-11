# 鹅鸭杀（com.seayoo.ggd v1.1.15）坐标读取技术手册

> 面向 AI/开发者的完整技术交接文档。所有内容均基于真实设备实测验证（MuMu 模拟器，Android 15 x86_64，内核 6.1.90-perf+，KernelSU root，游戏受爱加密 RASP 防护）。
> 本文档假设读者具备内存读取、ELF、Android 进程模型的基础知识。

---

## 0. 一句话总结

**通过 `process_vm_readv` 纯只读通道，在 il2cpp 托管堆中定位"以玩家自身实时坐标为锚点的位置数据簇"，可在 20ms 内完成重定位，持续读取自身坐标（100% 可靠），并在开局/事件时刻抓取全场 8 人布点快照。其他玩家的逐帧实时坐标不在本地内存（服务器不下发），这是协议层上限，任何只读方案均无法突破。**

---

## 1. 环境与前提

| 项 | 值 |
|---|---|
| 游戏 | 鹅鸭杀 Android 版 `com.seayoo.ggd` v1.1.15 |
| 引擎 | Unity IL2CPP（`libil2cpp.so` 约 106MB，metadata 加密） |
| 防护 | 爱加密 RASP（`libijmdetect-drisk.so` / `libexec.so` / `libexecgame.so`） |
| 运行环境 | MuMu 模拟器，Android 15，x86_64 + houdini，KernelSU 3.2.5 root |
| il2cpp 堆基址 | `0x78b6f0000000` 或 `0x78b700000000`（**每次游戏进程重启后变化，同进程内不变**） |
| 堆大小 | 240 ~ 256 MB（匿名 rw 区，地址段 `0x7...` 开头） |

### 堆基址自动识别方法

遍历 `/proc/<pid>/maps`，取满足以下全部条件的匿名 rw 区中最大者：
- size ∈ [128MB, 512MB]
- 起始地址 ≥ `0x700000000000`
- 无路径名（匿名）

```c
static int find_heap(uint64_t *base, uint64_t *size) {
    // 遍历 /proc/pid/maps，如上条件过滤，取最大
}
```

---

## 2. RASP 行为边界（实测，务必遵守）

| 操作 | 结果 |
|---|---|
| `process_vm_readv` 单次 ≤60 秒扫描 | ✅ 安全 |
| `process_vm_readv` **累积读取时间 >200 秒** | ⚠️ 触发游戏自动重启（无弹窗，进程直接消失） |
| ptrace attach（游戏启动后） | ❌ TracerPid 检测，秒杀 |
| ptrace 注入 + mmap 远程调用 | ❌ 需 patch RASP GOT（`libijmdetect-drisk.so+0x12e788`），且 dlopen 仍死 |
| dlopen 任意 so（哪怕 5KB） | ❌ linker 层检测，必死 |
| 修改磁盘 so 文件（哪怕追加 1 字节） | ❌ 字节级完整性校验，必死 |
| 重打包 APK | ❌ 签名校验 + 完整性双重防线 |
| 读 `global-metadata.dat` 明文 | ❌ 运行时解密在私有映射，process_vm_readv 读到的堆无明文 metadata |

**结论：唯一安全通道 = `process_vm_readv` 只读。控制单次扫描量 ≤64MB，避免连续全堆扫描。**

---

## 3. 核心工具链（设备端 `/data/local/tmp/`，静态编译 x86_64）

| 工具 | 功能 | 耗时 | 用法 |
|---|---|---|---|
| **`rl`** | 锚点重定位（方案C，主力） | **20ms** | `rl <pid> <my_x> <my_y>` |
| `cw2` | 页对齐持续读取 | 实时 | `cw2 <pid> <interval_ms> <hexaddr>:<nfloats> ...` |
| `ggr` | 已知偏移直读（开局有效） | <10ms | `ggr <pid>` |
| `snap` | 整块快照落盘 | 按大小 | `snap <pid> <base_hex> <size_hex> <outfile>` |
| `p2` | 严格坐标探测（找锚点） | 60s/256MB | `p2 <pid> <base_hex> <size_hex> <label> <maxprint>` |

### 3.1 关键实现细节：process_vm_readv 的 EINVAL 陷阱

**必须从 4KB 页首整页读**。直接读任意地址 + 小长度（如 12 字节）会返回 EINVAL（errno 22）：

```c
static ssize_t RD(uint64_t a, void *b, size_t n) {
    uint64_t pb = a & ~0xFFFULL;          // 页对齐
    unsigned char page[4096];
    if (syscall(SYS_process_vm_readv, g_pid,
                &(struct iovec){b, n}, 1,
                &(struct iovec){(void*)pb, 4096}, 1, 0) != 4096)
        return -1;
    memcpy(b, page + (a - pb), n);        // 页内偏移取值
    return (ssize_t)n;
}
```

这是整个工具链能用与否的分水岭——非页对齐读一律 EINVAL。

---

## 4. 坐标数据结构（实测归纳）

### 4.1 坐标槽格式

- 每槽 = `(float x, float y, float z)` 三元组，12 字节
- 槽间距 `0x18`（24 字节）或 `0x20`/`0x40`（不同结构不同布局）
- 地图坐标系：**x ∈ [-55, 54]（左负右正），y ∈ [-36, 43]（下负上正）**，房间为 2D 平面，z 为高度层

### 4.2 z 值语义（判定特征速查）

| z 值 | 含义 |
|---|---|
| `-0.0143` | 地面静止坐标（常见特征值，最强过滤器） |
| `±0.1` | 实体正在移动中 |
| `0.0` | 静止 / 阵营A |
| `1.0` | 中立角色 / 机器人 / 阵营B |
| `1e30` 级大异常值 | 槽已被 GC 销毁（对象死亡标记） |
| `NaN` | 临时计算缓冲，非持久数据 |

### 4.3 真实坐标 vs 噪声的过滤规则

```c
// 有效玩家坐标判定（全部通过才算）
isfinite(x) && isfinite(y) && isfinite(z)
&& fabsf(z) <= 1.5f                    // 排除 GC 标记/高度数据
&& x >= -60 && x <= 60 && y >= -45 && y <= 55   // 地图范围
&& !(fabsf(x) < 0.01f && fabsf(y) < 0.01f)      // 排除零槽
&& !(fabsf(x) < 0.5f)                  // 排除 x=0 型默认槽
&& !(是全整数坐标且属于 {0,±1})          // 排除配置默认值
```

**实测数据**：一个 168 槽的表，经过滤后恰好剩 8 个真实玩家，零误报。

### 4.4 内存中三类位置数据（关键认知）

| 类型 | 特征 | 生命周期 | 能否持续读 |
|---|---|---|---|
| **实时轨迹缓冲** | 每帧覆写，地址漂移，z=±0.1 特征 | 本帧 | ❌ 地址不稳定 |
| **位置表（布点快照）** | 0x18 槽距数组，开局写入 8 人 | 开局→清零/迁移 | ⚠️ 仅开局窗口 |
| **历史轨迹槽** | 保留走过的路径点（含杀点） | 本局 | ✅ 通过锚点重定位可达 |

**位置表是短命结构**：开局写入 → 地图 UI 打开时清零 → GC 复用。不要试图缓存它的地址。

---

## 5. 方案 C：锚点重定位（选定方案，完整实现）

### 5.1 三方案对比

| 方案 | 跨局稳定 | 覆盖 | 成本 | 结论 |
|---|---|---|---|---|
| A 实时轨迹区追踪（固定地址） | ✅ | ❌ 只有自己 | 2MB | 地址每局漂移，仅当开局抓到时可用 |
| B 开局抢抓位置表 | ⚠️ 一次性 | ✅ 8人布点 | 2MB | 仅开局窗口有效，错过即失效 |
| **C 锚点重定位** | ✅ 随时可跑 | 自己 + 全部历史轨迹 | **20ms** | **选定** |

### 5.2 原理

1. 你的位置必然写在位置表/轨迹缓冲中（游戏先写自己）
2. 以"你当前所在房间的大致坐标"为锚点
3. 在堆的已知窗口（`heap+0x1000000 ~ heap+0x1800000`，8MB）内找距离锚点 <2.0 的 float 三元组
4. 对每个命中地址 ±8KB（页对齐）整块读取，按 0x18 步长解析坐标槽
5. 应用 4.3 过滤规则 + 聚类去重（<1.5 同位置合并）
6. 输出：ME 槽 + 全部历史轨迹（含杀点=尸体位置线索）

窗口未命中时回退全堆扫描（60 秒），实测 11/11 次窗口命中，无需回退。

### 5.3 完整源码（relocate.c，静态编译）

```c
// relocate.c — 方案C：以自己实时坐标为锚点，分层扫描重定位位置表
// 编译: clang --target=x86_64-linux-android21 -O2 -static -o rl relocate.c -lm
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
#include <unistd.h>
#include <time.h>
#include <sys/uio.h>
#include <sys/syscall.h>
#include <stdint.h>

static int g_pid;
static ssize_t READ(uint64_t a, void *b, size_t n) {
    struct iovec li = { b, n }, ri = { (void*)a, n };
    return syscall(SYS_process_vm_readv, g_pid, &li, 1, &ri, 1, 0);
}

static int find_heap(uint64_t *base, uint64_t *size) {
    char mp[64]; snprintf(mp, sizeof mp, "/proc/%d/maps", g_pid);
    FILE *f = fopen(mp, "r"); if (!f) return -1;
    char line[512]; uint64_t best=0, bestsz=0;
    while (fgets(line, sizeof line, f)) {
        uint64_t s,e; char pm[8], path[256]={0};
        if (sscanf(line,"%lx-%lx %7s %*s %*s %*s %255[^\n]",&s,&e,pm,path)<3) continue;
        if (pm[0]!='r'||pm[1]!='w'||path[0]) continue;
        uint64_t sz = e-s;
        if (sz>=128ULL<<20 && sz<=512ULL<<20 && s>=0x700000000000ULL && sz>bestsz)
            { bestsz=sz; best=s; }
    }
    fclose(f);
    if (!best) return -1;
    *base=best; *size=bestsz; return 0;
}

static const char *room(float x, float y) {
    if (x>=-55&&x<=-38) return y>=-14?"Engine":"Reactor";
    if (x>-38&&x<=-28)  return y>=-6?"Security":"Jail";
    if (x>-28&&x<=-14)  return y<=-18?"Hatchery":"CafW";
    if (x>-14&&x<=14)   return y>=8?"Medbay":(y<=-20?"CafS":"Cafeteria");
    if (x>14&&x<=36)    return y>=4?"Weapons":(y<=-20?"Cargo":"Storage");
    if (x>40)           return y>=-14?"Comms":"Bridge";
    return "hall";
}

typedef struct { uint64_t addr; float x,y,z; } Slot;
static Slot slots[256]; static int nslots=0;

static void add_slot(uint64_t a, float x, float y, float z) {
    for (int i=0;i<nslots;i++) if (slots[i].addr==a) return;
    if (nslots<256) { slots[nslots]=(Slot){a,x,y,z}; nslots++; }
}

static void parse_buffer(const unsigned char *buf, size_t len, uint64_t base) {
    for (size_t off=0; off+12<=len; off+=0x18) {
        float x,y,z;
        memcpy(&x,buf+off,4); memcpy(&y,buf+off+4,4); memcpy(&z,buf+off+8,4);
        if (!isfinite(x)||!isfinite(y)||!isfinite(z)) continue;
        if (fabsf(z)>1.5f) continue;
        if (fabsf(x)<0.01f&&fabsf(y)<0.01f) continue;
        if (fabsf(x)<0.5f) continue;
        if (fabsf(y-roundf(y))<0.001f && fabsf(x-roundf(x))<0.001f) continue;
        if (x<-60||x>60||y<-45||y>55) continue;
        add_slot(base+off, x, y, z);
    }
}

int main(int argc, char **argv) {
    if (argc<4) { fprintf(stderr,"usage: %s <pid> <my_x> <my_y>\n",argv[0]); return 1; }
    g_pid=atoi(argv[1]);
    float tx=atof(argv[2]), ty=atof(argv[3]);

    uint64_t heap, heapsz;
    if (find_heap(&heap,&heapsz)!=0) { puts("NO_HEAP"); return 2; }

    /* 阶段1: 8MB 窗口粗扫锚点 */
    uint64_t win = heap + 0x1000000ULL, winsz = 0x800000ULL;
    if (win+winsz > heap+heapsz) winsz = heap+heapsz-win;
    size_t CH = 4*1024*1024;
    unsigned char *buf = malloc(CH);
    uint64_t hits[64]; int na=0;
    for (uint64_t off=0; off<winsz && na<64; off+=CH) {
        size_t n = (winsz-off>CH)?CH:(size_t)(winsz-off); n &= ~3ULL;
        if (READ(win+off,buf,n)!=(ssize_t)n) continue;
        float *f=(float*)buf;
        for (size_t i=0;i+2<n/4;i++) {
            float x=f[i],y=f[i+1],z=f[i+2];
            if (!isfinite(x)||!isfinite(y)||!isfinite(z)||fabsf(z)>1.5f) continue;
            float dx=x-tx, dy=y-ty;
            if (dx*dx+dy*dy<4.0f && na<64) hits[na++]=win+off+i*4;
        }
    }
    if (!na) { puts("NO_ANCHOR"); return 3; }

    /* 阶段2: 每个锚点 ±8KB 解析槽 */
    for (int i=0;i<na;i++) {
        uint64_t pb=(hits[i]-0x2000)&~0xFFFULL;
        unsigned char *blk=malloc(0x5000);
        if (READ(pb,blk,0x5000)==0x5000) parse_buffer(blk,0x5000,pb);
        free(blk);
    }

    /* 阶段3: 找 ME + 聚类输出 */
    int me=-1; float bd=1e9;
    for (int i=0;i<nslots;i++) {
        float dx=slots[i].x-tx, dy=slots[i].y-ty;
        if (dx*dx+dy*dy<bd) { bd=dx*dx+dy*dy; me=i; }
    }
    printf("=== RELOCATED ===\nslots=%d\n", nslots);
    if (me>=0) printf("ME: 0x%llx (%.2f,%.2f) z=%.4f %s\n",
        (unsigned long long)slots[me].addr, slots[me].x, slots[me].y,
        slots[me].z, room(slots[me].x,slots[me].y));
    /* 聚类去重输出其余 */
    typedef struct { float x,y,z; uint64_t addr; int cnt; } Ent;
    Ent ents[64]; int ne=0;
    for (int i=0;i<nslots;i++) {
        if (i==me) continue;
        int f=0;
        for (int j=0;j<ne;j++) {
            float ex=ents[j].x-slots[i].x, ey=ents[j].y-slots[i].y;
            if (ex*ex+ey*ey<2.25f) { ents[j].cnt++; f=1; break; }
        }
        if (!f&&ne<64) { ents[ne]=(Ent){slots[i].x,slots[i].y,slots[i].z,slots[i].addr,1}; ne++; }
    }
    printf("--- others (%d uniq) ---\n", ne);
    for (int j=0;j<ne;j++)
        printf("  0x%llx (%8.2f,%8.2f) z=%7.4f x%d %s\n",
            (unsigned long long)ents[j].addr, ents[j].x, ents[j].y, ents[j].z,
            ents[j].cnt, room(ents[j].x,ents[j].y));
    return 0;
}
```

### 5.4 使用流程（一键两步）

```bash
# 步骤1: 获取进程 pid
pidof com.seayoo.ggd

# 步骤2a: 直接用已知房间坐标做锚点（人肉定位，最稳）
rl <pid> -24.55 -32.85        # 例：你在孵化室西南角

# 步骤2b: 或先读实时轨迹区获取精确坐标（本局内轨迹区地址固定）
cw2 <pid> 700 78b6fd891ce0:3  # 输出形如 (53.489,-12.885,-0.014)
rl <pid> 53.489 -12.885
```

输出示例（实测）：
```
=== RELOCATED ===
slots=237
ME: 0x78b6f16c34a8 (-24.55,-32.85) z=-0.1000 Hatchery
--- others (15 uniq) ---
  0x78b6f16c1750 (  -31.27,  -26.63) z= 0.0000 x25 Jail      ← 历史轨迹/杀点线索
  0x78b6f171c720 (  -44.43,  -12.37) z= 0.0000 x4 Engine     ← 开局位记录
  ...
```

---

## 6. 能力边界（实测确认的硬上限）

### ✅ 能做到
1. **自己的实时坐标**：100% 可靠，持续读取（实时轨迹区本局内地址固定）
2. **自己的完整移动轨迹**：历史槽保留走过的点
3. **尸体位置推断**：你的杀点会留在轨迹槽中
4. **开局 8 人布点**：进对局后立即 `snap` 位置表可抓到全员初始位置
5. **20ms 级重定位**：每次需要时以自身位置为锚重新定位，无需缓存地址

### ❌ 做不到（协议层上限）
1. **其他玩家的逐帧实时位置**：服务器只同步事件（击杀/会议/报告），不下发连续位置流。开局布点后，其他玩家位置在本地无持续更新。
2. **阵营身份的直接判定**：z 值与阵营的关联在对局间不稳定（第1局 z=-0.0143=鸭，第2局无关联），只能靠行为推断（跟随谁、谁在被杀位置附近）。
3. **metadata 明文解析**：爱加密运行时解密在私有映射，堆内无明文 global-metadata。

---

## 7. 房间坐标参照表（实测校准）

| 房间 | 实测坐标（房间内一点） |
|---|---|
| 发动机 | (-49.08, -10.88) |
| 反应器 | (-44.43, -12.37) |
| 保安室 | (-22.92, -4.43) |
| 医疗室左下 | (-9.72, -9.17) |
| 医疗室右上 | (-1.12, 5.32) |
| 食堂左下 | (1.61, -14.88) |
| 孵化室 | (-24.55, -32.85) / (-30.24, -29.55) |
| 储物间 | (16.32, -17.40) |
| 舰桥 | (53.49, -12.88) / (42.63, -24.92) |
| 船员宿舍 | (2.87, 39.49) |

坐标系：x 左负右正，y 下负上正。锚点只需房间级精度（±10），relocate 会自动精确匹配。

---

## 8. 玩家编号与身份读取（已实测验证）

### 8.1 玩家对象结构（相对坐标槽的字节偏移）

```
-304 : int    辅助ID（鸭同值36/36；鹅各异 46/1/0）
-288 : float  阵营身份 ★ 1.0=鸭子，0.0=鹅
-52  : int    双态字段（语义待定，勿当身份用）
+0   : float  x
+4   : float  y
+8   : float  z（地面≈-0.0143 或 0）
+12  : float  恒为 1.0（真实玩家对象标记）
+24  : int    0xFFFFFFFF（NaN 特征，il2cpp 对象标记）
+36..+56 : 速度向量对（移动时有非零小数值）
+196 : int    玩家编号（1~15）
```

### 8.2 身份判定流程

```python
role = read_float(slot_addr - 288)
is_duck = (role == 1.0)     # 1.0=鸭，0.0=鹅
```

**实测验证**：你=1号鸭（-288=1.0），8号队友鸭（-288=1.0），2/7/4号鹅（-288=0.0）——五对象全对。

### 8.3 编号判定 + 副本去重

```python
num = read_int(slot_addr + 196)   # 玩家编号
```

**副本问题**：同一玩家的位置会在内存中留多个副本（历史缓存）。判定规则：
- **坐标+速度向量完全相同** → 同一实体的副本，只算一人
- 同编号出现两个**不同**坐标 → 两个时刻的位置快照（旧位未覆写），取靠近实时轨迹区的那个
- 速度向量为乱码（e-43 级极小值）→ 结构不完整的无效槽，丢弃

### 8.4 跨局校准流程（每局必做一次）

1. 读实时轨迹区拿自己的精确坐标（如 `(6.151, -10.229)`）
2. 在静态表/重定位结果中搜该坐标 → 找到自己的槽
3. 读 `槽+196` → 应等于你头顶显示的编号；读 `槽-288` → 应等于你的身份
4. 若不匹配：在槽 ±256B 范围内搜索"你头顶编号"的小整数值 → 得到本局的编号字段偏移
5. 身份同理：用你已知的身份验证 `-288` 语义（若本局 1.0=鹅，则语义翻转）

### 8.5 实测映射表示例（本局真实数据）

| 编号 | 实时位置 | 身份 | 房间 | 验证方式 |
|---|---|---|---|---|
| 1 | (6.151, -10.229) | 鸭子 | 娱乐室 | 实时轨迹区 + 截图（顷言moss） |
| 8 | ≈与1号重合 | 鸭子（队友） | 娱乐室 | 截图（8号头像框紧贴你） |
| 2/7/4 | 反应器/食堂 | 鹅 | 各处 | -288=0.0 |

---

## 9. 踩坑记录（按重要性排序）

1. **process_vm_readv 非页对齐读 = EINVAL**。所有读取必须 4KB 页对齐整页读。这是最先要解决的坑。
2. **累积读取时间 >200 秒触发游戏重启**。单次 256MB 全扫（约 60 秒）安全，但不要连续多次全扫。2MB 级关键区扫描完全无感。
3. **位置表是短命结构**。开局写入 → 打开地图 UI 时清零 → GC 复用。任何缓存表地址的做法都会失效，必须锚点重定位。
4. **z 值语义跨局不稳定**。第 1 局 z=-0.0143 表示阵营，第 2 局无关联。过滤器不要硬编码 z 阈值，用 `|z|≤1.5` 宽松范围。
5. **堆基址跨进程重启变化**（0x78b700000000 ↔ 0x78b6f0000000），同进程内切对局不变。永远动态探测，不要硬编码。
6. **实时轨迹区地址每局漂移**（0x78b6fd891xxx ↔ 0x78b6f16c5xxx），但开局抓到后本局内固定。
7. **grep 大文件会在设备上 segfault**（toybox 限制），数据分析拉回本地用 Python/numpy。
8. **中文路径会让 NDK 编译产物出问题**，工具源码放 ASCII 路径（如 `C:\ggmon\`）。

---

## 10. 文件清单

| 文件 | 说明 |
|---|---|
| `C:\ggmon\relocate.c` | 方案C 完整源码 |
| `C:\ggmon\rolenear.c` | 坐标槽上下文分析（身份/编号定位用） |
| 设备 `/data/local/tmp/rl` | 编译好的重定位工具 |
| 设备 `/data/local/tmp/cw2` | 页对齐持续读取器 |
| 设备 `/data/local/tmp/ggr` | 已知偏移直读器 |
| 设备 `/data/local/tmp/snap` | 快照工具 |
| 设备 `/data/local/tmp/p2` | 严格坐标探测 |
| 设备 `/data/local/tmp/rn` | 槽上下文分析器 |
| `C:\ggmon\*.py` | 离线分析脚本（差分/聚类/过滤/身份判定） |
| `C:\Users\35557\逆向\最终交付-坐标读取方案.md` | 早期方案文档 |

—— by 顷言智创
