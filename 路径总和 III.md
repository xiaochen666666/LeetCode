# 437. 路径总和 III

[力扣题面](https://leetcode.cn/problems/path-sum-iii/) · Java

## 30 秒速记

沿当前 DFS 路径维护从根到各祖先的前缀和频次。到达节点时先查 `sum - targetSum`，再登记当前 `sum`。左右子树处理完后，恢复登记前的频次。入口预置 `0L → 1`。

## 一步步推导

1. 固定路径的终点为当前节点。设根到这里的和为 `sum`，从中减去路径起点之前的前缀和，就得到目标路径的和。因此要查的前缀和是 `sum - targetSum`，每出现一次就对应一个合法起点。
2. 哈希表只统计当前节点的祖先前缀和，再加上根之前的一次空前缀。预置频次 `0L → 1`，从根开始的路径也能通过相减被计入。
3. 要先查再登记。目标为 `0` 时，如果当前前缀已经在表里，它与自身相减会多算一条空路径。
4. 当前前缀在处理两个孩子时都有效。处理完后，恢复之前的频次。如果旧频次为 `0`，就删键。若祖先已出现同一个前缀，恢复成旧值即可。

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

## Java 代码

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int pathSum(TreeNode root, int targetSum) {
        Map<Long, Integer> prefixCount = new HashMap<>();
        prefixCount.put(0L, 1); // 根之前的空前缀，用来计入从根开始的路径。
        return dfs(root, 0L, targetSum, prefixCount);
    }

    private int dfs(TreeNode node, long parentSum, int targetSum,
                    Map<Long, Integer> prefixCount) {
        if (node == null) {
            return 0;
        }

        long sum = parentSum + node.val;

        // 先查询祖先前缀，统计以当前节点结尾的路径。
        int paths = prefixCount.getOrDefault(sum - targetSum, 0);

        // 登记当前前缀，左右子树都能用到它。
        int previousCount = prefixCount.getOrDefault(sum, 0);
        prefixCount.put(sum, previousCount + 1);
        paths += dfs(node.left, sum, targetSum, prefixCount);
        paths += dfs(node.right, sum, targetSum, prefixCount);

        // 回溯时恢复旧次数，避免把当前分支的前缀带到别处。
        if (previousCount == 0) {
            prefixCount.remove(sum);
        } else {
            prefixCount.put(sum, previousCount);
        }

        return paths;
    }
}
```

### 我的写法：回溯时直接减一次

登记时把当前前缀和的次数加一。左右子树各自撤销自己的登记，所以本层返回前只需把当前前缀和的次数减一。

```java
// 登记当前前缀，供左右子树查询。
count.put(sum, count.getOrDefault(sum, 0) + 1);
paths += dfs(node.left, sum, targetSum, count);
paths += dfs(node.right, sum, targetSum, count);

// 撤销本层登记，保留祖先登记的次数。
count.put(sum, count.get(sum) - 1);
```

如果次数减到了 `0`，这个键对后续答案的贡献也是 `0`，所以结果仍然正确。哈希表会保留遍历中见过的不同前缀和，最坏额外空间为 **O(n)**。例如在一棵节点值均为正数的满二叉树上，只要各节点的根到节点之和都不同，遍历后就会保留线性数量的键。上面的完整版本在频次归零时删键，额外空间为 **O(h)**。两种写法的平均时间都是 **O(n)**。

## 易错点

- `sum - targetSum` 是查找的键，`getOrDefault` 返回匹配前缀的次数。递归最终返回路径条数。
- 根为 `1`、左孩子为 `0` 时，两者的前缀和都是 `1`。左孩子返回后，键 `1` 仍需保留根的那一次。
- 题目允许每个节点值达到 `10^9`，前缀和用 `long`。入口和辅助方法都声明 `Map<Long, Integer>`，让 Java 保留键和值的类型信息。

## 复杂度与自测

哈希表操作平均 **O(1)**，总时间平均 **O(n)**。采用归零删键时，额外空间为 **O(h)**，其中 `h` 为树高。递归栈及哈希表中的有效前缀只随当前路径增长。

1. 目标为 `0` 时，先登记再查询会多算什么？
2. 两个祖先的前缀和相同，查询命中这个值时，会对应几个路径起点？
3. 为什么不能在递归右子树之前撤销当前节点的前缀？

[常用代码索引](算法题总结/08%20二叉树遍历.md)
