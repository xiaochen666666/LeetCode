# 347. 前 K 个高频元素

[力扣题面](https://leetcode.cn/problems/top-k-frequent-elements/) · Java · 哈希表 + 小顶堆

> 学习状态：**引导完成**（参考本次一步步推导整理；建议合上笔记独立重写一遍）。

## 30 秒速记

**先用 `HashMap` 统计每个元素的出现次数，再用大小为 `k` 的小顶堆按频率保留目前最高的 `k` 个 `{元素, 频率}`。** 堆里超过 `k` 个时弹出频率最小的堆顶，最后把堆中 `k` 个元素的 `[0]` 取出来放进结果数组。

## 从题意一步步推导

1. **先统计什么？** 不扫完整个数组，就无法确定每个元素最终出现多少次。所以第一步要用 `HashMap<Integer, Integer>` 统计 `元素 -> 出现次数`。不用数组直接下标计数，是因为题目的元素值可能为负数或范围很大。
2. **筛前 `k` 高时，该和谁比？** 假设 `k = 2`，手里先留了 `1(5次)` 和 `2(2次)`，新来 `3(3次)`。如果只和手里**最大**的 `5` 比，会误把 `3` 丢掉；真正该被挤掉的是手里频率**最小**的 `2`。
3. **为什么用小顶堆？** 为了每轮都能快速找到并淘汰当前保留集合里频率最小的那个元素，Java 的 `PriorityQueue` 默认把比较结果更小的元素放在堆顶。
4. **堆里要存什么？** 如果只存频率，最后没法还原对应的元素值；所以把元素和频率打包成 `int[]{num, freq}` 一起存进堆里。比较器按 `a[1]` 和 `b[1]` 升序排列：
   ```java
   PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));
   ```
   使用 `Integer.compare` 比 `a[1] - b[1]` 更稳妥，不会出现整数溢出。
5. **什么时候淘汰？** 上一轮结束时堆里最多有 `k` 个元素，本轮新加入一个后最多变成 `k + 1` 个；只要 `heap.size() > k`，就执行一次 `heap.poll()` 弹走频率最小的堆顶。

### 为什么最后留下的就是频率前 `k` 高的元素？

每轮结束后，堆里最多保留 `k` 个不同的元素。每次被弹出的元素，在弹出的那一刻，堆里至少还有 `k` 个频率大于或等于它的元素。后续加入新的候选只会让竞争更激烈，不会改变“至少有 `k` 个元素频率不低于它”的事实。因此遍历结束时，堆里保留的正是频率前 `k` 高的 `k` 个元素。

## 手推示例

取 `nums = [1, 1, 1, 2, 2, 3]`，`k = 2`。

1. 统计得到 `countMap`：`{1 -> 3, 2 -> 2, 3 -> 1}`。
2. 逐个加入小顶堆（下表按频率升序展示堆内元素）：

| 遍历到的键值对 | 入堆后堆内元素 `{元素, 频率}` | `heap.size() > 2`？ | 弹出的堆顶 | 本轮结束保留 |
| --- | --- | --- | --- | --- |
| `{1, 3}` | `{1, 3}` | 否（1 ≤ 2） | 无 | `{1, 3}` |
| `{2, 2}` | `{2, 2}`, `{1, 3}` | 否（2 ≤ 2） | 无 | `{2, 2}`, `{1, 3}` |
| `{3, 1}` | `{3, 1}`, `{2, 2}`, `{1, 3}` | 是（3 > 2） | `{3, 1}` | `{2, 2}`, `{1, 3}` |

3. 依次弹出并取下标 `0`：`res[0] = 2`，`res[1] = 1`，返回 `[2, 1]`（题目不要求顺序，`[1, 2]` 也正确）。

## Java 实现

这里将弹出与取元素值拆成两行 `int[] pair = heap.poll(); res[i] = pair[0];`，便于阅读和调试（等价于简写 `res[i] = heap.poll()[0];`）。

```java
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        // 1. 统计每个元素的出现频率
        Map<Integer, Integer> countMap = new HashMap<>();
        for (int num : nums) {
            countMap.put(num, countMap.getOrDefault(num, 0) + 1);
        }

        // 2. 用小顶堆保留频率最高的 k 个 {元素, 频率}
        PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));
        for (Map.Entry<Integer, Integer> entry : countMap.entrySet()) {
            int num = entry.getKey();
            int freq = entry.getValue();
            heap.offer(new int[]{num, freq});
            if (heap.size() > k) {
                heap.poll();
            }
        }

        // 3. 依次弹出堆里的 k 个元素值
        int[] res = new int[k];
        for (int i = 0; i < k; i++) {
            int[] pair = heap.poll();
            res[i] = pair[0];
        }
        return res;
    }
}
```

## 易错点

- **误和最大频率比。** 留前 `k` 大时，新元素要挤掉的是当前集合里频率**最小**的那个，所以用小顶堆，而不是大顶堆。
- **堆里只存频率。** 返回值是元素值本身，只存频率会丢失对应关系，需要打包成 `{元素, 频率}`（或者只存元素并查 `countMap` 比较）。
- **比较器参数和下标写错。** `a`、`b` 是 `int[]` 数组，不能直接写 `Integer.compare(a, b)`；约定 `{元素, 频率}` 后，比较频率必须取下标 `1`：`Integer.compare(a[1], b[1])`。
- **弹出条件写反。** 写成 `heap.size() <= k` 会把刚放进去的元素立刻弹出，堆永远存不满；必须超过 `k`（`heap.size() > k`）才弹出。
- **直接写 `res = heap` 或看不懂 `heap.poll()[0]`。** `heap` 是 `PriorityQueue<int[]>`，`res` 是 `int[]`，类型不同，需要循环弹出 `k` 次。`heap.poll()` 返回的是 `int[]`，后面直接接 `[0]` 表示取返回数组的第 `0` 格；拆成 `int[] pair = heap.poll(); res[i] = pair[0];` 更直观，也避免误取 `[1]`（频率）。
- **看不懂 `for (Map.Entry<Integer, Integer> entry : countMap.entrySet())`。** `countMap.entrySet()` 把所有“元素 -> 次数”键值对打包成一组，`Map.Entry<Integer, Integer>` 就是其中“一组键值对”的类型；`entry.getKey()` 拿元素，`entry.getValue()` 拿次数。也可以改写为 `for (int num : countMap.keySet()) { int freq = countMap.get(num); ... }`。
- **边界检查。** 题目保证 `1 <= k <= 不同元素个数`，所以弹出 `k` 次不会空指针。元素含负数、`Integer.MIN_VALUE` 和 `Integer.MAX_VALUE` 时，`HashMap` 与 `Integer.compare` 均能正常处理。

## 复杂度与验证

设 `n` 为数组长度，`m` 为不同元素个数（`k <= m <= n`）。

- **时间复杂度**：统计频率为 **O(n)**（哈希表均摊），堆操作最多遍历 `m` 个不同元素，每次入堆/出堆为 **O(log k)**，总计 **O(n + m log k)**，最坏（元素全不相同、`m = n`）为 **O(n log k)**；当 `k = 1` 时为 **O(n)**。
- **辅助空间复杂度**：`countMap` 存 `m` 个键值对，堆最多临时存 `k + 1` 个元素，总计 **O(m)**，最坏 **O(n)**。

**验证结果**：
- 本地临时目录 `javac` / `java` 编译运行通过：
  - 6 组固定与边界用例（题目示例、`k = 1`、负数、`k = 不同元素个数`、`Integer.MIN_VALUE` / `Integer.MAX_VALUE`）；
  - 500 组随机用例（保证频率各不相同，与按频率降序排序的对照解逐一比对）；
  - 1 组大规模用例（长度 100,000、`k = 99`）。
- **未提交力扣**（尚无力扣运行或提交通过记录）。

## 复习自测

1. 假设 `k = 2`，堆里已有 `{1, 5}` 和 `{2, 2}`，新来 `{3, 3}`。为什么是 `2` 被淘汰，而不是 `1`？
   - 答案：小顶堆堆顶是频率最小的 `{2, 2}`。加入 `{3, 3}` 后堆里有 3 个元素，超过 `k = 2`，弹出频率最小的 `{2, 2}`，留下频率更高的 `{3, 3}` 和 `{1, 5}`。
2. `new int[]{num, freq}` 存进 `PriorityQueue<int[]>` 后，比较器取下标几？组装 `res` 时取下标几？
   - 答案：比较器按频率排，取下标 `1`（`Integer.compare(a[1], b[1])`）；组装 `res` 返回元素值，取下标 `0`（`pair[0]`）。
3. 为什么不把 `if (heap.size() > k)` 改成 `if (heap.size() <= k)`？
   - 答案：当堆里还没装满 `k` 个时，`<= k` 也会触发 `poll()`，刚放进去的元素马上就被弹走，堆始终攒不满 `k` 个。

## 补充解法：按出现次数分桶

参考灵茶山艾府的[桶排序，O(n) 线性做法](https://leetcode.cn/problems/top-k-frequent-elements/solutions/3655287/tong-pai-xu-on-xian-xing-zuo-fa-pythonja-oqq2/)。下面保留原题解的两种计数方式，沿用主解的 `countMap` 和 `res` 命名。桶用 `List<List<Integer>>` 表示，两个 Java 版本均可独立运行。

### 从小顶堆改到桶排序

主解把 `{num, freq}` 放进堆，用比较器按 `freq` 选择。换个角度想，长度为 n 的数组中，任何元素的出现次数都在 1 到 n 之间。可以直接用次数做下标。假如 7 出现了两次，就把 7 放到 2 号桶里。

```java
int num = entry.getKey();     // 元素值
int freq = entry.getValue();  // 出现次数
buckets.get(freq).add(num);
```

这一步遍历的是已经统计好的 `countMap`。每个键只放入一次，所以即使 7 在原数组里出现了两次，2 号桶里也只有一个 7。

### 和第 215 题的桶有什么区别？

| 题目 | 下标代表什么 | 桶里存什么 | 从大到小遍历时做什么 |
| --- | --- | --- | --- |
| [215. 数组中的第K个最大元素](数组中的第K个最大元素.md) | 元素值经过偏移后的下标 | 该值出现的次数 | 按次数扣减排名，找第 k 大的值 |
| 347. 前 K 个高频元素 | 出现次数 | 所有出现这么多次的不同元素 | 逐个取出元素，收集满 k 个就返回 |

第 347 题里即使元素为负数，它的出现次数也一定是正数。使用哈希表计数时，可以直接用频率下标访问桶。

### 手推含有相同频率的例子

取 `nums = [4, 4, 4, -2, -2, 7, 7, 9]`，`k = 3`。先统计每个元素出现几次，再按相同次数归组。

| 频率 f | 该桶中的元素 | 从高到低取出后的结果 |
| --- | --- | --- |
| 3 | `[4]` | `[4]`，还差 2 个 |
| 2 | `[-2, 7]` | `[4, -2, 7]`，已取满 3 个 |
| 1 | `[9]` | 无需访问 |

为什么每个桶要用列表？因为 -2 和 7 都出现了两次，2 号桶要同时保存它们。[力扣题面](https://leetcode.cn/problems/top-k-frequent-elements/)允许任意返回顺序，所以 `[4, 7, -2]` 也正确。题目保证的是入选元素的集合唯一，同一频率可以有多个元素。上例若改成 k = 2，就会在 -2 和 7 之间产生歧义，因此不属于本题保证的输入。

### 写法一：哈希表统计次数，再按频率分桶

1. 沿用小顶堆版的计数代码，每次更新次数时顺便维护最大频率 `maxFreq`。
2. 创建下标 0 到 `maxFreq` 的列表，0 号桶留空。用 `countMap.entrySet()` 把每个不同元素放进对应的桶。
3. 从 `maxFreq` 向 1 扫描。每取出一个元素，就写入结果数组。收集满 k 个立即返回。

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> countMap = new HashMap<>();
        int maxFreq = 0;
        for (int num : nums) {
            int freq = countMap.getOrDefault(num, 0) + 1;
            countMap.put(num, freq);
            maxFreq = Math.max(maxFreq, freq);
        }

        List<List<Integer>> buckets = new ArrayList<>(maxFreq + 1);
        for (int f = 0; f <= maxFreq; f++) {
            buckets.add(new ArrayList<>());
        }
        for (Map.Entry<Integer, Integer> entry : countMap.entrySet()) {
            int num = entry.getKey();
            int freq = entry.getValue();
            buckets.get(freq).add(num);
        }

        int[] res = new int[k];
        int index = 0;
        for (int f = maxFreq; f >= 1; f--) {
            for (int num : buckets.get(f)) {
                res[index++] = num;
                if (index == k) {
                    return res;
                }
            }
        }
        return res;
    }
}
```

注意 `new ArrayList<>(maxFreq + 1)` 只预留了容量，此时列表的长度仍是 0。要先逐个 `add(new ArrayList<>())`，才能使用 `buckets.get(freq)`。每个频率都要有自己的列表。

### 写法二：用数组统计次数，再按频率分桶

[题目](https://leetcode.cn/problems/top-k-frequent-elements/)给定的元素范围为 -10000 到 10000，可用数组统计。先找出实际最小值 `min` 和最大值 `max`，只开 `max - min + 1` 个位置。两次下标转换尤其容易混淆。

- 计数时，用 `num - min` 把元素值映射到非负下标。上例中 `min = -2`，所以元素 7 的计数位置是 `7 - (-2) = 9`。
- 分桶时，`count[9] = 2` 表示原值 `9 + (-2) = 7` 出现了两次。因此把 7 放入 2 号桶。跳过次数为 0 的位置，避免把没有出现过的元素写入桶中。

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        int min = nums[0];
        int max = nums[0];
        for (int num : nums) {
            min = Math.min(min, num);
            max = Math.max(max, num);
        }

        int[] count = new int[max - min + 1];
        int maxFreq = 0;
        for (int num : nums) {
            int freq = ++count[num - min];
            maxFreq = Math.max(maxFreq, freq);
        }

        List<List<Integer>> buckets = new ArrayList<>(maxFreq + 1);
        for (int f = 0; f <= maxFreq; f++) {
            buckets.add(new ArrayList<>());
        }
        for (int i = 0; i < count.length; i++) {
            int freq = count[i];
            if (freq > 0) {
                int num = i + min;
                buckets.get(freq).add(num);
            }
        }

        int[] res = new int[k];
        int index = 0;
        for (int f = maxFreq; f >= 1; f--) {
            for (int num : buckets.get(f)) {
                res[index++] = num;
                if (index == k) {
                    return res;
                }
            }
        }
        return res;
    }
}
```

### 为什么桶排序满足进阶要求？

设 n 为输入长度，m 为不同元素个数，F 为最大频率，U 为最大值与最小值之差加一。

每个元素值只进入一个桶，所有桶合计只有 m 个元素。倒序遍历时，外层至多访问 F 个桶，内层合计只取出 k 个元素。因此这段嵌套循环最多花 O(F + k) 时间。由于高频桶先被访问，收集满 k 个时，未取出的元素都不可能比已取出的元素出现得更频繁。

| 写法 | 时间复杂度 | 辅助空间（不含结果） |
| --- | --- | --- |
| 原小顶堆 | O(n + m log(k + 1))，哈希表按均摊计 | O(m + k) |
| 哈希表 + 频率桶 | 平均 O(n + m + F) = O(n) | O(m + F) |
| 计数数组 + 频率桶 | O(n + U + F) = O(n + U) | O(U + F) |

F 和 m 都不超过 n。数组版在本题中 U 至多为 20001，按固定值域计为线性时间。若元素值非常分散，先用哈希表计数更合适。小顶堆适合 k 较小的情形，当 m、k 都随 n 增长时，一般的堆算法无法保证优于 O(n log n)。

### 验证与复习自测

本地按 Java 8 兼容模式编译，原小顶堆与两种桶排序实现各通过 22,951 组用例。先穷举长度 1 至 8、元素取 -1、0、1 的数组，测试每个答案集合唯一的 k，共 22,944 组。另测 3 组题面示例、上面的同频示例、包含值域两端的输入，以及两组长度为 100,000 的数组（全部相同和 20,000 个值各出现 5 次）。按元素集合核对结果，忽略返回顺序。本次未提交力扣。

**复习自测**　若 `nums = [8, 8, 8, 8, 3, 3, 1]`，`k = 2`，从 4 号桶取出 8 后，为什么还要继续往下扫描？

4 是 8 出现的次数，结果里只增加了 1 个元素。跳过空的 3 号桶，从 2 号桶取出 3，得到 `[8, 3]`。
