# 51. N 皇后

[力扣题面](https://leetcode.cn/problems/n-queens/) · Java · 回溯

## 30 秒速记

n 个皇后放到 n 行，同行不能冲突，所以每行恰好放一个。按行递归，path[r]=c 表示第 r 行的皇后在第 c 列。

本层枚举列 c，只检查已放好的 i<r 行。若 path[i]==c，表示同列；若 Math.abs(path[i]-c)==r-i，表示同斜线。有任何冲突就不能放，否则写入 path[r]，递归 r+1。

r==n 时，把列号数组转换为 n 行棋盘字符串并保存。path 是固定数组，下次选择直接覆盖，不需要删除元素或把当前位置清空。入口为 dfs(0,n,path,ans)。

## 从题意一步步推导

### 1. 为什么可以每行放一个

皇后能攻击同一行、同一列和同一斜线上的棋子。每行至多放一个皇后，而棋盘有 n 行、需要放 n 个皇后，因此合法方案中每行必然恰好一个。

这样可以按行决定位置：第 r 层只选择第 r 行的列号。同行冲突由递归结构自动避免，不需要额外扫描这一行是否已有皇后。

同列限制意味着完整方案的列号也是 0～n-1 的一种排列，但还要排除斜线冲突。这能联系到已做的[全排列](全排列.md)，本题增加了位置之间的限制。

### 2. path 保存什么

用 int[n] 保存每行皇后的列号，不需要在搜索过程中维护整个字符棋盘：

```text
n=4
path=[1,3,0,2]

第 0 行 → 第 1 列
第 1 行 → 第 3 列
第 2 行 → 第 0 列
第 3 行 → 第 2 列
```

进入 dfs(r,...) 时，只有 path[0..r-1] 是当前已确定的有效前缀。path[r..n-1] 还不属于当前方案，可能是初始零值，也可能是之前分支遗留的值，合法性检查不能读取这些未确定的行。

### 3. 同列冲突怎样判断

准备在 (r,c) 放一个皇后，前面第 i 行的皇后位置是 (i,path[i])。两者在同一列，就有：

```java
path[i] == c
```

例如前面某行已在第 1 列放皇后，当前再选择第 1 列就会相互攻击。

### 4. 两个方向的斜线怎样统一判断

沿斜线每走一格，行和列都变化一格，所以同斜线的两个格子，行距离等于列距离：

```java
Math.abs(path[i] - c) == r - i
```

因为只检查 i<r，行距离 r-i 已经为正；列可能向左也可能向右，使用绝对值统一两种方向。

- (0,0) 与 (2,2)：行距、列距都是 2，冲突。
- (0,2) 与 (2,0)：行距、列距也都是 2，冲突。
- (0,1) 与 (1,3)：行距 1、列距 2，不因斜线冲突。

因此只要同列或同斜线之一成立，就返回 false；扫描完前面所有皇后都没有冲突，才返回 true。

### 5. 下一层与完成条件

当前列合法时，先写 path[r]=c，再调用 dfs(r+1,n,path,ans)。本层只放一个皇后，不需要改变 n，也不能把下一层行号改为 c+1。

从 r=0 开始，r==n 表示 0～n-1 行都已经放好。最后一行的下标是 n-1，但刚进入 r=n-1 时，这一行还没有放，不能提前收集答案。

n=2、n=3 没有合法完整摆法，递归自然找不到任何叶子方案，返回空答案即可，不需要硬编码特殊情况。

### 6. 为什么固定 path 无需恢复成 -1

本层下次选择另一个合法列时，会覆盖 path[r]；而 isValid(r,c,path) 只读取 i<r 的前缀，不读取当前或后面遗留的列号。

从更深层返回后，即使 path[r+1] 等位置仍保留旧值，也不会参与当前层的检查。只有再次进入对应行并选好合法列后，它才成为有效前缀的一部分。

这与[括号生成](括号生成.md)中固定 char[] 按位置覆盖相似，和[分割回文串](分割回文串.md)中的动态 List.add/remove 不同。是否要删除取决于数据结构和读取范围，不能仅凭“使用回溯”决定。

### 7. 怎样把列号转换成棋盘

在 r==n 的分支里，新建 List<String> board。每行新建 char[n] 并填为点号，在 path[i] 对应的位置写入 Q，再转换为 String。

```java
char[] row = new char[n];
Arrays.fill(row, '.');
row[path[i]] = 'Q';
board.add(new String(row));
```

例如 path=[1,3,0,2]，生成：

```text
.Q..
...Q
Q...
..Q.
```

每个成功分支都创建新的 board 列表，每行也生成新的字符串；加入 ans 后不再修改这个 board。后续覆盖 path 不会影响已保存的棋盘，所以可以直接 ans.add(board)，不用保存列号数组的引用。

本轮用户曾写原始类型 List board，逻辑可运行但失去泛型检查。整理时改为 List<String> board，避免原始类型和未检查调用的警告。

## Java 代码 · 用户逐段完成的实现

保留用户写出的 isValid、终止分支、列枚举与递归、入口调用，合并到此前讨论的骨架；仅补齐集合与 Arrays 导入、Solution 包装、入口返回语句，并将原始类型 board 补为 List<String>。未换成列/对角线布尔数组或位运算算法。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> ans = new ArrayList<>();
        int[] path = new int[n];
        dfs(0, n, path, ans);
        return ans;
    }

    private void dfs(int r, int n, int[] path, List<List<String>> ans) {
        if (r == n) {
            List<String> board = new ArrayList<>();
            for (int i = 0; i < n; i++) {
                char[] row = new char[n];
                Arrays.fill(row, '.');
                row[path[i]] = 'Q';
                board.add(new String(row));
            }
            ans.add(board);
            return;
        }
        for (int c = 0; c < n; c++) {
            if (isValid(r, c, path)) {
                path[r] = c;
                dfs(r + 1, n, path, ans);
            }
        }
    }

    private boolean isValid(int r, int c, int[] path) {
        for (int i = 0; i < r; i++) {
            if (path[i] == c || Math.abs(path[i] - c) == r - i) {
                return false;
            }
        }
        return true;
    }
}
```

## 手推 n=4 的一条成功路线

只展示一条成功路线，搜索仍会尝试其他合法前缀；进入无合法列的行时，该调用自然返回父层。

```text
r=0：选 c=1 → path 有效前缀 [1]
r=1：选 c=3 → [1,3]
r=2：选 c=0 → [1,3,0]
r=3：选 c=2 → [1,3,0,2]
r=4：四行完成，生成并保存棋盘
```

另一完整解的列号为 [2,0,3,1]。它与第一种棋盘是不同方案，不需要把镜像方案去重。

## 为什么正确、完整且不重复

每层只放当前行，避免同行冲突；放置之前检查所有前面的皇后，排除同列和斜线冲突。因此到 r==n 时，全部 n 个皇后两两不攻击。

对任一合法棋盘，其每一行的列号都是本层枚举范围内且能通过前缀检查的选择，沿这些列号一定能走到完成分支，所以不会遗漏。

不同摆法必然在某行列号不同，对应不同递归分支；每组列号只沿唯一顺序生成一次，因此没有重复。

## 易错点

- path 的下标表示行，值表示列，不要把两者反过来使用。
- isValid 只检查已确定的 i<r 行；不能扫描整个 path，把初始值或旧分支尾部当作当前皇后。
- 同列和同斜线用 || 合并，有任何一种冲突就不能放。
- 列距要取绝对值，否则只排除一个斜线方向。
- 完成条件是 r==n，不能在 r==n-1 但最后一行尚未放置时保存。
- 递归前先 path[r]=c，再递归 r+1；不用 add/remove 固定数组，也不依赖 -1 表示是否已放。
- 生成棋盘时先用点号填满 char[]，不能保留默认零字符；下标用 path[i]，不要写成 i。
- List<String> board 每个完整方案新建一次，不要把同一个可变列表反复清空并存入答案。
- n=1 的答案为 [["Q"]]；n=2、n=3 的答案为空列表。
- ans 和 path 是本次调用的局部对象，复用同一个 Solution 不会累积以前的答案。

## 复杂度

设 S 为实际进入的非终止递归状态数，K 为完整棋盘数。

- 每个非终止状态枚举 n 列，每个候选扫描至多 n 个已放皇后，搜索部分时间 O(n²*S)。
- 每个答案要创建 n 行、每行 n 个字符，输出构造时间 O(K*n²)。总时间可写为 **O(n²*S+K*n²)**。
- 同列检查限制前缀列号不重复，各层前缀数量最多是相应长度的排列数，其总和为 O(n!)。因此一个计入扫描检查的宽松输入规模上界是 **O(n²*n!+K*n²)**。当前实现的合法性判断不是常数时间，不能直接用另一种常数检查实现的分析代替。
- 不计返回棋盘的辅助空间 **O(n)**：path、递归栈和正在生成的一行临时 char[]；完整 board 列表及其字符串属于正在构建的输出。
- 返回结果占 **O(K*n²)** 空间。排除结果空间时，不要把所有棋盘的字符存储忽略后又称为算法无额外输出成本。

## 复习自查

1. n 个皇后为什么可以每行恰好放一个？这自动排除了哪种冲突？
2. path[r]=c 的准确含义是什么，进入第 r 层时哪些位置有效？
3. 为什么同斜线可以用行距等于列距判断，为什么列距要取绝对值？
4. isValid 为什么只遍历 i<r，而不是整个 path？
5. 最后一行下标是 n-1，完成条件为什么却是 r==n？
6. 当前固定数组为什么不需要 remove 或恢复成 -1？
7. 为什么 ans.add(board) 后，覆盖 path 不会改掉已经保存的棋盘？
8. 为什么使用 List<String> 而不是原始 List，为什么每行字符数组要先填点号？

## 本次验证

2026-12-13，本次验证范围与结果：

- 将用户逐段给出的代码合并，补齐导入、类和入口返回，并修正 board 的原始类型；静态审阅正确。
- 从本笔记提取代码，以 JDK 25 使用 javac -Xlint:all -classpath . 编译，无源代码告警；运行通过。
- 覆盖题面全部合法参数 **n=1～9，共 501 个棋盘**，各 n 的结果数依次为 **1、0、0、2、10、4、40、92、352**。
- 独立方法迭代生成每个 n 的全部列排列，累计检查 **409,113 个排列**，不使用待测的按行回溯或 isValid；通过行列和 r+c、r-c 两类对角线编号筛选，再与返回棋盘集合对照，完全一致。
- 检查每个棋盘恰有 n 行、每行 n 个字符且仅含 Q/点、每行恰好一个皇后、列和斜线均不冲突、无重复方案、不同方案的列表对象独立。
- 针对全部返回棋盘的有效前缀，另外将 path 未确定尾部填为无效列号 999，验证 isValid 不依赖尾部旧值，共 **36,787 次检查**。
- 复用同一 Solution 连续计算 n=1～9，并再调用 n=1，确认之前返回的所有结果保持不变。
- 临时验证目录：`C:\Users\123\AppData\Local\Temp\codex-nqueens51-ma1kqppv`。
- **未执行力扣提交**，以上为本地编译和全部题面参数的对照验证，不标记平台通过。

## 补充来源：用列与斜线标记代替扫描前缀

参考用户指定的[灵茶山艾府题解：排列型回溯与列、斜线标记](https://leetcode.cn/problems/n-queens/solutions/2079586/hui-su-tao-lu-miao-sha-nhuang-hou-shi-pi-mljv/)。2026-12-13 通过力扣公开 solutionArticle 接口核对正文；直接网页抓取仅返回外壳。

保留用户完成的主实现，下面追加标记数组参考版及对照。它仍然逐行枚举列号，仍用 path 保存每行的皇后位置，改变的是冲突检查方式：每次读取已占用的列与斜线编号，不再逐个比较之前的皇后。

### 1. 为什么可以给斜线编号

两类斜线分别有固定的行列和或行列差：

```text
(0,3)、(1,2)、(2,1)、(3,0) → r+c 都等于 3
(0,0)、(1,1)、(2,2)、(3,3) → r-c 都等于 0
```

同一条行列和斜线上的格子，r+c 相等；同一条行列差斜线上的格子，r-c 相等。此前的行距等于列距条件，也正好可以拆成这两种情况：

```text
c-path[i] = r-i   → r-c = i-path[i]
path[i]-c = r-i   → r+c = i+path[i]
```

所以可以直接标记整条斜线是否已被某个皇后占用，不必再扫描占用它的皇后位于哪一行。

### 2. 数组长度与负数偏移

行列下标都在 0～n-1：

| 标记 | 含义 | 下标范围 | 数组长度 |
| --- | --- | --- | --- |
| usedColumns[c] | 第 c 列已占用 | 0～n-1 | n |
| usedSums[r+c] | 行列和为 r+c 的斜线已占用 | 0～2*n-2 | 2*n-1 |
| usedDifferences[r-c+n-1] | 行列差为 r-c 的斜线已占用 | 0～2*n-2 | 2*n-1 |

r-c 最小为 -(n-1)，最大为 n-1。Java 数组不能用负数下标，因此统一加 n-1，平移到从 0 开始的范围。加上相同偏移不会改变两个差值是否相等。

例如 n=4，位置 (0,3) 的行列差为 -3，加 3 后下标为 0；(3,0) 的行列差为 3，加 3 后下标为 6。所以数组长度是 7，也就是 2*n-1，而不是 n。

### 3. 放置条件与恢复现场

当前格子 (r,c) 只有在三类标记都未被占用时才能放：

```java
int sum = r + c;
int difference = r - c + n - 1;
if (!usedColumns[c] && !usedSums[sum] && !usedDifferences[difference]) {
    // 当前列与两条斜线都可用
}
```

每个条件都要满足，因此用 && 连接；而用户主实现判断“是否有任何冲突”时用 ||，两者表达的逻辑相对应。

放置后将三个标记设为 true，递归到下一行，返回后将本次三个标记设回 false。否则一条分支占用的列或斜线会错误限制其他分支。

恢复不会清掉前面皇后的占用：本层只有在三个位置原本都为 false 时才放置，说明它们不属于任何祖先皇后，本层拥有撤销这些标记的责任。

path[r] 则仍然无需清空。它是按行覆盖的结果记录，合法性检查依靠三个占用数组，不读取未确定的 path 尾部。不能因为 path 无需清空，就省掉三个布尔标记的恢复。

### 4. Java 参考实现

沿用用户熟悉的 path 名称和棋盘生成代码，增加三个布尔数组，通过参数传入 search。下面是补充参考实现，用户完成的主实现仍保留在前面。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> ans = new ArrayList<>();
        int[] path = new int[n];
        boolean[] usedColumns = new boolean[n];
        boolean[] usedSums = new boolean[2 * n - 1];
        boolean[] usedDifferences = new boolean[2 * n - 1];
        search(0, n, path, usedColumns, usedSums, usedDifferences, ans);
        return ans;
    }

    private void search(int r, int n, int[] path, boolean[] usedColumns,
                        boolean[] usedSums, boolean[] usedDifferences,
                        List<List<String>> ans) {
        if (r == n) {
            List<String> board = new ArrayList<>();
            for (int i = 0; i < n; i++) {
                char[] row = new char[n];
                Arrays.fill(row, '.');
                row[path[i]] = 'Q';
                board.add(new String(row));
            }
            ans.add(board);
            return;
        }

        for (int c = 0; c < n; c++) {
            int sum = r + c;
            int difference = r - c + n - 1;
            if (!usedColumns[c] && !usedSums[sum] && !usedDifferences[difference]) {
                path[r] = c;
                usedColumns[c] = true;
                usedSums[sum] = true;
                usedDifferences[difference] = true;

                search(r + 1, n, path, usedColumns, usedSums, usedDifferences, ans);

                usedColumns[c] = false;
                usedSums[sum] = false;
                usedDifferences[difference] = false;
            }
        }
    }
}
```

### 5. 与用户主实现的关系

两种方法排除的冲突完全相同，按相同顺序枚举列时，也会访问相同的合法行前缀。标记数组版本优化的是每个候选的检查成本，不是减少了合法结果或改变了答案。

| 比较项 | 用户主实现 | 标记数组参考版 |
| --- | --- | --- |
| 当前行与位置记录 | r、path[r] | 保留 |
| 判断同列 | 扫描 path[i]==c | 查询 usedColumns[c] |
| 判断斜线 | 扫描绝对列距与行距 | 查询 r+c、r-c+n-1 对应标记 |
| 单个候选检查 | O(r)，最多 O(n) | O(1) |
| path 是否清空 | 不需要 | 不需要 |
| 其他恢复操作 | 无额外标记数组 | 三类占用标记都要恢复 |
| 棋盘生成 | 每个完整解生成 n 行字符串 | 保留 |

### 6. 复杂度要包含答案生成

设 S 为实际进入的非终止状态数、K 为完整棋盘数。每个状态仍枚举 n 列，但每个候选只做常数次标记检查，所以搜索时间为 O(n*S)，生成输出另需 O(K*n²)。

总时间可写为 **O(n*S+K*n²)**，相比主实现的 O(n²*S+K*n²)，省去了扫描前面皇后的因子。利用 S=O(n!)，可给出宽松上界 O(n*n!+K*n²)，也可以进一步粗略地统一写成来源中的 O(n²*n!)。

辅助空间仍为 O(n)：path、三个标记数组、递归栈及当前行临时字符数组都为线性规模，不计输出棋盘。结果空间仍为 O(K*n²)。未做运行时间对比，不把常数检查直接写成已实测的耗时或击败比例。

### 7. 补充自查

1. 为什么同一条斜线可以用 r+c 或 r-c 唯一编号？
2. r-c 为什么要加 n-1，两个斜线数组为什么长度为 2*n-1？
3. 判断可放时为什么用 &&，原来的冲突判断为什么用 ||？
4. 为什么布尔标记要恢复，而 path[r] 无需清空？
5. 本层恢复为 false 为什么不会抹掉祖先皇后的占用？
6. 从扫描改为查表后，改变的是哪些操作，生成一个棋盘的 O(n²) 成本是否还存在？

## 补充方法验证

2026-12-13：从本笔记提取用户主实现与标记数组参考实现，确认原题解正文没有被替换。两版均以 JDK 25、javac -Xlint:all -classpath . 编译通过，无源代码告警。

- **每版均覆盖 n=1～9，共 501 个棋盘**，数量仍为 1、0、0、2、10、4、40、92、352；分别与迭代枚举的 409,113 个列排列独立筛选结果完全一致。
- 检查棋盘尺寸、仅含 Q/点、每行恰好一个皇后、列和斜线无冲突、方案无重复、方案列表独立，以及复用同一 Solution 后之前结果保持不变。
- 新增标记状态检查：从完整空前缀及选定合法方案的各行前缀开始调用 search，并将尚未确定的 path 尾部填为 999。核对其完成结果恰好是独立答案集合中具有该前缀的子集，且返回后三类占用数组均与调用前一致、祖先 path 前缀不被修改，共 **49 次检查**。其中包含 n=2、n=3 无解时的根调用，以及放满 n 行时的终止调用。
- 临时验证目录：`C:\Users\123\AppData\Local\Temp\codex-nqueens51-flags-bgb2hagt`。
- 未做运行时间基准，也未执行力扣提交，不将常数检查的理论改进当作平台耗时或排名结果。
