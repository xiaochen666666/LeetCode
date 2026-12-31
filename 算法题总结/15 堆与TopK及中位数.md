# 堆与TopK及中位数

[返回常用代码索引](00%20常用代码索引.md)

[215 用小顶堆保留最大的一组数](#用小顶堆保留最大的一组数) · [347 先统计再按频率淘汰](#先统计再按频率淘汰) · [295 用两个堆夹住中位数](#用两个堆夹住中位数)

**先写出堆顶要代表谁。** 保留最大的 k 个时，每次超员都应该淘汰其中最小的，所以要用小顶堆。要保留最小的 k 个时反过来。

| 题目目标 | 堆中元素 | 堆顶的用途 |
| --- | --- | --- |
| 第 k 大 | 数值，重复数字各占一个名次 | 淘汰最小值，最后读第 k 大 |
| 前 k 个高频元素 | 每个不同值的一条 `{值,频次}` | 淘汰低频项，最后取出 k 个值 |
| 动态中位数 | 左半部大顶堆，右半部小顶堆 | 读出中间相邻的两个边界值 |
| 合并 k 个升序链表 | 各条非空链表当前的头节点 | 取出全局最小节点接入答案，再补同一条链的后继 |

`new PriorityQueue<>()` 默认小顶堆，`new PriorityQueue<>(Comparator.reverseOrder())` 是整数大顶堆。`peek()` 只读堆顶，`poll()` 删除堆顶。遍历 PriorityQueue 不保证有序。比较 int 用 `Integer.compare(a, b)` 可以避免相减溢出。

## 用小顶堆保留最大的一组数

[215. 数组中的第K个最大元素](../数组中的第K个最大元素.md)

处理完前 t 个数，堆中恰好留下最大的 min(t,k) 个。旧数据中已经被淘汰的值，之前就有至少 k 个数不小于它，后面再加入新数也无需找回它。

```java
public int findKthLargest(int[] nums, int k) {
    // 创建小顶堆
    PriorityQueue<Integer> heap = new PriorityQueue<>();
    // 遍历数组，将元素加入堆中
    for (int num : nums) {
        heap.add(num);
        // 堆的大小超过 k 时，删除堆顶元素
        if (heap.size() > k) {
            heap.poll();
        }
    }
    // 返回堆顶元素
    return heap.peek();
}
```

以 `[3,2,1,5,6,4]`、k = 2 为例。表内为便于阅读按升序列出保留值，实际堆只保证堆顶最小。

| 读入 | 超员时移除 | 保留的值 | 当前第 2 大 |
| --- | --- | --- | --- |
| 3 | — | [3] | 还未满 |
| 2 | — | [2,3] | 2 |
| 1 | 1 | [2,3] | 2 |
| 5 | 2 | [3,5] | 3 |
| 6 | 3 | [5,6] | 5 |
| 4 | 4 | [5,6] | 5 |

时间 O(n log(k+1))，空间 O(k)。`[5,5,4]` 的第 2 大仍是 5，不能先去重。k = 1 时相当于维护最大值。

## 先统计再按频率淘汰

[347. 前 K 个高频元素](../前%20K%20个高频元素.md)

沿用引导完成的主解。`[9,9,9,2,2,100]`、k = 2，堆中比较的是 3、2、1 三个频率，最后要返回 9 和 2。直接比较元素值会错留 100。

```java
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
```

记 m 为不同元素个数。哈希计数的期望时间 O(n)，筛选和取出共 O(m log(k+1))，辅助空间 O(m + k)。弹出顺序按频率从低到高，原题允许任意顺序。若要求高频在前，可以倒着填结果数组。

**为什么要先计数？** 这份写法在入堆时就固定了频率。如果在堆外更新次数，Java 不会自动调整已入堆元素的位置。

## 用两个堆夹住中位数

[295. 数据流的中位数](../数据流的中位数.md)

同时保持两个条件。左侧所有数不大于右侧所有数，且左侧与右侧一样多或多一个。按值决定新数放哪边，再检查数量。左边过多时移走左侧最大值，右边过多时移走右侧最小值，跨边界移动后仍然有序。

```java
class MedianFinder {
    // 两个堆是实例字段，所有操作共享同一份数据。
    PriorityQueue<Integer> left = new PriorityQueue<>(Comparator.reverseOrder()); // 大顶堆
    PriorityQueue<Integer> right = new PriorityQueue<>(); // 小顶堆

    public MedianFinder() {
    }

    public void addNum(int num) {
        // 先插入。第一次插入时，短路求值避免读取空堆的堆顶。
        if (left.isEmpty() || num <= left.peek()) {
            left.offer(num);
        } else {
            right.offer(num);
        }

        // 再平衡。左边只能与右边一样多，或多一个。
        if (left.size() > right.size() + 1) {
            right.offer(left.poll()); // 左边最大的数移到右边
        } else if (right.size() > left.size()) {
            left.offer(right.poll()); // 右边最小的数移到左边
        }
    }

    public double findMedian() {
        if (left.size() > right.size()) {
            return left.peek();
        } else {
            return (left.peek() + right.peek()) / 2.0;
        }
    }
}
```

依次加入 5、1、9、2。每行均为本次插入并平衡后的状态，半区按数值顺序展示。

| 加入 | 左半部 | 右半部 | 发生的移动 | 中位数 |
| --- | --- | --- | --- | --- |
| 5 | [5] | [] | 无 | 5 |
| 1 | [1] | [5] | 5 移到右边 | 3 |
| 9 | [1,5] | [9] | 5 移回左边 | 5 |
| 2 | [1,2] | [5,9] | 5 移到右边 | 3.5 |

若只在插入前平衡，加入 1 后就会出现左边两个、右边零个，查询失效。每次插入 O(log(n+1))，非空时查询 O(1)，共用 O(n) 空间。主解按题面数值范围保留。推广到任意 int 时，平均值写成 `((long) left.peek() + right.peek()) / 2.0`，在相加前扩大范围。

## 什么时候换一种方法

| 已知条件 | 可以复用的解法 | 代价与限制 |
| --- | --- | --- |
| 数据陆续到达，只关心第 k 大 | [215. 数组中的第K个最大元素](../数组中的第K个最大元素.md) 的定长小顶堆 | 保存 k 个数即可，读满 k 个才有答案 |
| 一次性数组允许改动，只求一个名次 | [215. 数组中的第K个最大元素](../数组中的第K个最大元素.md) 的随机快速选择 | 定位升序下标 n−k，期望 O(n)，最坏 O(n²) |
| 频率是 1 到 n 的整数，可多用空间 | [347. 前 K 个高频元素](../前%20K%20个高频元素.md) 的频率桶 | 哈希计数后按频率分桶，倒序取满 k 个，期望 O(n) 时间、O(n) 空间 |
| 已有两个有序数组 | [4. 寻找两个正序数组的中位数](../寻找两个正序数组的中位数.md) 的二分划分 | 直接找分界，不必把所有元素重新入堆 |
| 每条链表已有序 | [23. 合并 K 个升序链表](../合并%20K%20个升序链表.md) 的小顶堆 | 同时只看各链表头。共 N 个节点，含初始化 O(k + N log(k+1)) 时间、O(k) 空间 |

**自测**　215 和 23 都用小顶堆，弹出的值分别去哪里？215 的堆顶是被淘汰的候选，23 的堆顶是下一个确定要输出的节点。295 的堆顶还承担了在两个半区之间移动边界的任务。
