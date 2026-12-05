# 208. 实现 Trie（前缀树）

[力扣题面](https://leetcode.cn/problems/implement-trie-prefix-tree/) · Java · 前缀树

## 30 秒速记

从根节点出发，把字符串的每个字符对应到一条向下的边。相同前缀共用路径。每个节点用 `Node[26]` 保存孩子，用 `isEnd` 标记是否有完整单词在这里结束。

- `insert`：路径不存在就创建，走完后将末尾节点的 `isEnd` 置为 `true`。
- `search`：路径不存在返回 `false`；走完后返回 `cur.isEnd`。
- `startsWith`：路径不存在返回 `false`；走完后直接返回 `true`。

## 从题意一步步推导

### 1. 路径存在，为什么不一定是完整单词

只插入 `apple` 后，`app` 是它的前缀，但没有被单独插入。因此 `startsWith("app")` 为 `true`，`search("app")` 为 `false`。

如果只存字符路径，无法区分这两种查询。还要记录有没有完整单词在当前节点结束。学习时先想到“出现次数”，这里应理解为**在这个节点结束的完整单词次数**，而非经过次数。本题只判断存在与否，所以一个布尔标记就够了。

### 2. 为什么可以共用前缀

```text
只插入 apple：
根 → a → p → p → l → e（结束）

再插入 app：
根 → a → p → p（结束）→ l → e（结束）
```

第二次插入时复用已有的 `a → p → p`，把第二个 p 的 `isEnd` 设为 `true`。原来 e 的结束标记仍保留，所以两个单词都能查到。一个节点可以既是单词结尾，又有孩子。

### 3. 一个节点里保存什么

题目只含小写字母 a～z，每个节点最多有 26 种不同字符的孩子位置。下标 0 对应 a，25 对应 z，字符差 `c - 'a'` 就是数组下标。根节点不代表任何字符。

`new Node[26]` 只创建保存引用的数组，26 个位置起初都是 `null`；实际遇到缺失路径时才执行 `new Node()`。

### 4. 插入时如何向下走

每次操作从同一个根节点开始，用局部变量 `cur` 向下移动：

1. 将当前字符映射到 0～25。
2. 孩子为 `null` 时，创建节点并赋给该孩子位置。
3. 无论是新建还是复用，都把 `cur` 移到孩子节点。
4. 整个循环结束后，再设置 `cur.isEnd = true`。

不能在每次循环内设置结束标记，否则插入 apple 会把 a、ap、app 等前缀也误认为已插入的完整单词。移动的是 `cur`，根节点 `root` 始终保留，供下一次操作使用。

### 5. 查询时为什么不创建节点

查询只检查已有路径。遇到缺失孩子，立即返回 `false`，避免查询本身改变前缀树。

若所有字符都走完了，`search` 再检查结束标记；`startsWith` 已经确认路径存在，不要求这里是完整单词的结尾。

## Java 代码 · 用户完成的实现

保留用户的 Node 结构、独立根节点、三个方法及 `c -= 'a'` 写法，仅整理排版。

```java
class Trie {
    private static class Node {
        Node[] children = new Node[26];
        boolean isEnd;
    }

    private final Node root = new Node();

    public Trie() {

    }

    public void insert(String word) {
        Node cur = root;
        for (char c : word.toCharArray()) {
            c -= 'a';
            if (cur.children[c] == null) {
                cur.children[c] = new Node();
            }
            cur = cur.children[c];
        }
        cur.isEnd = true;
    }

    public boolean search(String word) {
        Node cur = root;
        for (char c : word.toCharArray()) {
            c -= 'a';
            if (cur.children[c] == null) {
                return false;
            }
            cur = cur.children[c];
        }
        return cur.isEnd;
    }

    public boolean startsWith(String prefix) {
        Node cur = root;
        for (char c : prefix.toCharArray()) {
            c -= 'a';
            if (cur.children[c] == null) {
                return false;
            }
            cur = cur.children[c];
        }
        return true;
    }
}
```

## 手推操作

| 操作 | 结果 | 原因 |
| --- | --- | --- |
| `insert("apple")` | 无返回值 | 创建路径，仅标记 e 为结尾 |
| `search("apple")` | `true` | 路径存在，e 有结束标记 |
| `search("app")` | `false` | 路径存在，第二个 p 尚无结束标记 |
| `startsWith("app")` | `true` | 前缀路径存在 |
| `insert("app")` | 无返回值 | 复用路径，标记第二个 p 为结尾 |
| `search("app")` | `true` | 第二个 p 现在有结束标记 |
| `search("apple")` | `true` | 原有路径及 e 的标记仍保留 |
| `startsWith("apz")` | `false` | 第二步之后没有 z 对应的孩子 |

## 易错点与 Java 对照

- “被经过”不等于“有单词在这里结束”。结束标记与路径是否存在需要分别判断。
- 下标必须是 0～25。例如字符 d 的编码是 100，不能未经映射就访问长度 26 的数组。
- 用户代码的 `c -= 'a'` 是合法的复合赋值，效果相当于 `c = (char) (c - 'a')`。执行后 c 保存的数值已是 0～25，因此随后 `children[c]` 合法。与仍保存字母的 c 直接作下标不同。
- `-=` 必须连写，不能写成 `- =`。若不修改字符变量，也可用 `int index = c - 'a'`，再使用 `children[index]`。
- `new Node()` 后必须接入 `cur.children[...]`，且创建或复用后都要向下移动 cur。
- 结束标记必须放在整个插入循环结束后；查询时不能把 `isEnd` 改成 `true`。
- `root` 是每个 Trie 实例自己的字段。`Node` 为 static 嵌套类不表示根节点是静态共享的。字段初始化已经创建根节点，所以空构造方法合法。
- 重复插入同一个单词只会重复设置 `isEnd = true`，不会清除已有结果，也不会重复创建已有路径。

## 复杂度

设本次操作的字符串长度为 L，所有已插入字符串的长度之和为 S。

- 三个方法的时间复杂度均为 **O(L)**：字符数组复制及逐字符遍历都在线性时间内完成。
- 整棵树最多有 S + 1 个节点，每个节点有 26 个引用位置，存储空间为 **O(26S)**；字符集大小固定时可记作 **O(S)**（计入空树根节点则为 O(S + 1)）。
- 这份实现使用 `toCharArray()`，每次操作还会创建长度 L 的临时字符数组，因此查询的临时辅助空间为 **O(L)**，不能将本代码的查询额外空间直接写成 O(1)。插入另可能创建 O(L) 个新节点，每个节点有 26 个孩子位置。

## 复习自查

1. 为什么只插入 apple 时，search(app) 与 startsWith(app) 的结果不同？
2. 为什么不能用“节点被经过过”代替 isEnd？
3. 插入 app 后，为什么原来的 apple 仍能搜索到？
4. `new Node[26]` 是否会同时创建 26 个 Node 对象？
5. 为什么每次操作都从 root 出发，却只移动 cur？
6. `c -= 'a'` 后，c 的数值发生了什么变化？
7. 这份代码的查询操作为什么有 O(L) 的临时空间？

## 验证记录

- 2026-12-05：用户完成完整 Java 实现。笔记代码使用本机 JDK 25 编译，通过 **30,073 项断言**：30,000 次固定种子的随机操作与 HashSet 完整单词集合、独立前缀集合对照；另有 73 项断言覆盖题目样例、共享前缀、先插短词再插长词、重复插入、全部 26 个字母、实例隔离、查询缺失路径与长度 2000 的字符串。测试未调用空串或非小写字母等题目范围之外的输入。
- 力扣提交状态尚未验证。
