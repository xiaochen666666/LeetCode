# 437. 路径总和 III

[力扣题面](https://leetcode.cn/problems/path-sum-iii/) · Java

## 30 秒速记

沿当前 DFS 路径维护从根到各祖先的前缀和频次。到达节点时先查 `sum - targetSum`，再登记当前 `sum`。左右子树处理完后，把本层登记的频次减一。入口预置 `0L → 1`。

## 一步步推导

1. 固定路径的终点为当前节点。设根到这里的和为 `sum`，从中减去路径起点之前的前缀和，就得到目标路径的和。因此要查的前缀和是 `sum - targetSum`，每出现一次就对应一个合法起点。
2. 查询时，哈希表中大于零的频次来自当前节点的祖先和根之前的空前缀。预置频次 `0L → 1`，从根开始的路径也能通过相减被计入。
3. 要先查再登记。目标为 `0` 时，先登记当前节点的这一次会让它与自身相减，多算一条空路径。
4. 当前前缀在处理两个孩子时都有效。两个孩子各自完成回溯后，本层只需把当前前缀和的频次减一。

## 手推样例

```text
      1
     / \
    2   3
   /
  1
```

目标为 `3`。到节点 `2` 时，前缀和为 `3`，减去空前缀 `0`，得到「根 `1` → `2`」。到左下的 `1` 时，前缀和为 `4`，减去根的前缀和 `1`，得到 `2 → 1`。到右侧的 `3` 时，前缀和也为 `4`，减去根的前缀和 `1`，得到单节点路径 `3`。总数是 `3`。

把目标改为 `1` 时，右侧 `3` 会查询前缀和 `3`。左节点 `2` 的前缀和恰好是 `3`，但它与右节点没有祖先关系。回溯时撤销这一次前缀，右侧就不会误算出路径。

## 前缀和与 DFS（我的代码）

```java
import java.util.HashMap;
import java.util.Map;

class Solution {

    public int pathSum(TreeNode root, int targetSum) {
        Map<Long, Integer> count = new HashMap<>();
        count.put(0L, 1);
        return dfs(root, 0, targetSum, count);
    }

    public int dfs(TreeNode node, long sum, int targetSum, Map<Long, Integer> count) {
        if (node == null) {
            return 0;
        }
        //更新前缀和
        sum += node.val;
        // 先查祖先的前缀和，统计以当前节点结尾的路径。
        int paths = count.getOrDefault(sum - targetSum, 0);
        // 登记当前前缀，两个子树都可以用它计算路径和。
        count.put(sum, count.getOrDefault(sum, 0) + 1);
        paths += dfs(node.left, sum, targetSum, count);
        paths += dfs(node.right, sum, targetSum, count);
        count.put(sum, count.get(sum) - 1);
        return paths;
    }
}
```

## 易错点

- `sum - targetSum` 是查找的键，`getOrDefault` 返回匹配前缀的次数。递归最终返回路径条数。
- 根为 `1`、左孩子为 `0` 时，两者的前缀和都是 `1`。左孩子返回后，键 `1` 仍需保留根的那一次。
- 题目允许每个节点值达到 `10^9`，前缀和用 `long`。入口和辅助方法都声明 `Map<Long, Integer>`，让 Java 保留键和值的类型信息。

## 复杂度与自测

每个节点访问一次，哈希表操作平均 **O(1)**，总时间平均 **O(n)**。递归栈使用 **O(h)** 空间，`h` 为树高。哈希表保留频次为零的键，最多存下 **O(n)** 个不同的前缀和，因此额外空间最坏为 **O(n)**。

1. 目标为 `0` 时，先登记再查询会多算什么？
2. 两个祖先的前缀和相同，查询命中这个值时，会对应几个路径起点？
3. 为什么不能在递归右子树之前撤销当前节点的前缀？

[常用代码索引](算法题总结/08%20二叉树遍历.md)

## 补充解法：暴力 DFS

1. **先固定起点。** 外层 DFS 遍历整棵树，让每个节点都当一次起点。每条向下路径恰好有一个起点，所以可以把各起点得到的条数相加。
2. **再枚举终点。** `rootSum(node, remaining)` 表示从 `node` 开始连续向下走，路径和等于 `remaining` 的条数。当前节点值等于 `remaining` 时，可以在当前节点结束，先计一条。继续向左或向右走时，剩余目标变成 `remaining - node.val`。
3. **命中后继续往下。** 例如从 `3` 出发，下面接着 `0`，目标为 `3` 时，路径 `[3]` 和 `[3, 0]` 都要计入。节点也可能为负数，因此剩余目标为负时仍要搜索。

以笔记里的示例为例，外层选根节点 `1` 为起点时，目标 `3` 经过根后还差 `2`，走到左孩子 `2` 就计一条。轮到左孩子 `2` 当起点时，重新从目标 `3` 出发，找到另一条 `2 → 1`。

```java
class Solution {
    public int pathSum(TreeNode root, int targetSum) {
        if (root == null) {
            return 0;
        }

        // 统计以当前根为起点的路径，再遍历左右子树中的其他起点。
        int paths = rootSum(root, targetSum);
        return paths + pathSum(root.left, targetSum) + pathSum(root.right, targetSum);
    }

    private int rootSum(TreeNode node, long remaining) {
        if (node == null) {
            return 0;
        }

        // 减去当前值。剩余为零时，就可以在当前节点结束。
        long nextRemaining = remaining - node.val;
        int paths = nextRemaining == 0 ? 1 : 0;
        return paths + rootSum(node.left, nextRemaining) + rootSum(node.right, nextRemaining);
    }
}
```

最坏时间为 **O(n²)**。链状树中，每次选起点都要扫描它下方的节点，访问量是 `n + (n - 1) + ... + 1`。额外空间为 **O(h)**，链状树上最坏为 **O(n)**。剩余目标用 `long`，因为连续减去节点值时可能超出 `int` 的范围。

[力扣官方题解 · 方法一](https://leetcode.cn/problems/path-sum-iii/solutions/1021296/lu-jing-zong-he-iii-by-leetcode-solution-z9td/)
