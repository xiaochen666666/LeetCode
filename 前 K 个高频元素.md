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
