# 网格连通块与多源 BFS

[返回常用代码索引](00%20常用代码索引.md)

适用于上下左右相邻的二维网格。先区分目标：只判断能走到哪里、统计连通块，还是求多个起点同时扩散所需的轮数。这里的实现均沿用已完成题解，原地修改网格。

## 从一块陆地出发，标记整个连通块

外层扫描找到尚未访问的陆地时，岛屿数加一，再由 DFS 标记整座岛。递归本身只负责标记，不给每个格子都增加岛屿数。必须先标记当前格，再访问四个邻居，否则相邻陆地会互相递归。

```java
public int numIslands(char[][] grid) {
    int m = grid.length;//行数
    int n = grid[0].length;//列数
    int count = 0;
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == '1') {
                count++;
                dfs(grid, i, j);
            }
        }
    }
    return count;
}

public void dfs(char[][] grid, int r, int c) {
    int m = grid.length;//行数
    int n = grid[0].length;//列数
    if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] != '1') {
        return;
    }
    grid[r][c] = '0';
    dfs(grid, r - 1, c);
    dfs(grid, r + 1, c);
    dfs(grid, r, c - 1);
    dfs(grid, r, c + 1);
}
```

沿用用户的递归 DFS。时间 O(mn)，递归栈最坏 O(mn)，例如陆地形成很长的一条通道。不能因为每次只有四个方向，就把递归空间写成 O(1)。此处的标记在整次遍历中一直保留，退出递归时不恢复。

## 换成队列，发现陆地时立即标记

BFS 与上面的 DFS 标记同一个连通块。先把起点改成水再入队；邻居也在入队前标记。若等到出队才标记，同一陆地可能被多个邻居重复加入队列。本题只关心连通性，不必按层计数。

```java
private static final int[][] DIRECTIONS = {
    {-1, 0}, {1, 0}, {0, -1}, {0, 1}
};

public int numIslands(char[][] grid) {
    int rows = grid.length;
    int cols = grid[0].length;
    int count = 0;

    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] == '1') {
                count++;
                bfs(grid, r, c);
            }
        }
    }
    return count;
}

private void bfs(char[][] grid, int startRow, int startCol) {
    int rows = grid.length;
    int cols = grid[0].length;
    Queue<int[]> queue = new ArrayDeque<>();
    grid[startRow][startCol] = '0';
    queue.offer(new int[]{startRow, startCol});

    while (!queue.isEmpty()) {
        int[] cell = queue.poll();
        for (int[] direction : DIRECTIONS) {
            int r = cell[0] + direction[0];
            int c = cell[1] + direction[1];
            if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != '1') {
                continue;
            }
            grid[r][c] = '0';
            queue.offer(new int[]{r, c});
        }
    }
}
```

这是原题中已补充的 BFS 参考实现。时间 O(mn)，队列最坏占 O(mn) 空间。两种实现都会把已访问陆地改为 '0'；若还要复用原网格，需使用副本或独立 visited 数组。

对应题目 · [200. 岛屿数量](../岛屿数量.md)

## 多个起点同时入队，一层对应一次扩散

所有初始坏橘子处在第 0 分钟，必须一起入队。每轮开始固定本层大小，新感染的橘子留在队尾，下一分钟才能继续扩散。fresh 只在新感染时减一，minutes 只在一整层处理完后加一。

```java
private static final int[][] DIRECTIONS = {
    {-1, 0}, {1, 0}, {0, -1}, {0, 1}
};

public int orangesRotting(int[][] grid) {
    int rows = grid.length;
    int cols = grid[0].length;
    int fresh = 0;
    Queue<int[]> queue = new ArrayDeque<>();

    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] == 1) {
                fresh++;
            } else if (grid[r][c] == 2) {
                queue.offer(new int[]{r, c});
            }
        }
    }

    int minutes = 0;
    while (fresh > 0 && !queue.isEmpty()) {
        // 本轮只处理开始时已经在队列里的橘子。
        int size = queue.size();
        for (int k = 0; k < size; k++) {
            int[] orange = queue.poll();
            for (int[] direction : DIRECTIONS) {
                int nextRow = orange[0] + direction[0];
                int nextCol = orange[1] + direction[1];
                if (nextRow < 0 || nextRow >= rows ||
                    nextCol < 0 || nextCol >= cols || grid[nextRow][nextCol] != 1) {
                    continue;
                }
                // 先标记，避免其他坏橘子重复感染这一格。
                grid[nextRow][nextCol] = 2;
                fresh--;
                queue.offer(new int[]{nextRow, nextCol});
            }
        }
        minutes++;
    }
    return fresh == 0 ? minutes : -1;
}
```

时间 O(mn)，队列最坏 O(mn)。初始没有新鲜橘子时返回 0；队列耗尽但 fresh 仍大于 0 时返回 -1。不能只用“队列空了”判断全部感染。

手推一行 `[2,1,1,1,2]`：第 1 分钟感染下标 1、3，第 2 分钟共同到达下标 2，答案是 2。分别从两个源完整搜索再把时间相加，无法表达同时扩散。

对应题目 · [994. 腐烂的橘子](../腐烂的橘子.md)

## 复习时先分清这三件事

| 要算什么 | 起点怎么选 | 标记与计数 |
| --- | --- | --- |
| 一块区域能到达哪里 | 给定的一个起点 | 发现时标记，每格只处理一次 |
| 有多少个连通块 | 外层扫描每个尚未标记的合法格 | 每启动一次搜索，连通块数加一 |
| 多个源同时扩散多久 | 所有初始源同批入队 | 发现时标记，每处理完一层才增加时间 |

多源 BFS 的最早到达含义依赖于每条边代价相同，这两道网格题每次都走一格。复习时用单格、单行、多个源会合、被空格隔开的区域检查边界。
