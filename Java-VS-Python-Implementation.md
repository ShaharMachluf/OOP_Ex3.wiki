Tested On: macOS Monterey | M1 | 16GB RAM

| Java Results - ms         | Load | Save | Is Connected | Center   | Shortest Path | TSP  |
|---------------------------|------|------|--------------|----------|---------------|------|
| 1000 Nodes                | 613  | 356  | 61           | 14       | 74            | 48   |
| 10000 Nodes               | 1376 | 907  | OVERFLOW     | OVERFLOW | 78            | 180  |
| LargeConnected/1000Nodes  | 649  | 457  | 74           | 19       | 73            | 47   |
| LargeConnected/10000Nodes | 1146 | 858  | OVERFLOW     | OVERFLOW | 96            | 100  |
| LargeConnected/100000     | 6880 | 8947 | OVERFLOW     | OVERFLOW | 976           | 3141 |

| Python Results - ms       | Load    | Save     | Is Connected | Center | Shortest Path | TSP      |
|---------------------------|---------|----------|--------------|--------|---------------|----------|
| 1000 Nodes                | 18.28   | 57.73    | 0.1          | 0.06   | 121.19        | 228.04   |
| 10000 Nodes               | 198.65  | 579.68   | 0.73         | 0.54   | 11714.09      | TIMEOUT  |
| LargeConnected/1000Nodes  | 17.46   | 57.6     | 0.09         | 0.07   | 126.44        | 227.54   |
| LargeConnected/10000Nodes | 200.5   | 592.44   | 0.82         | 0.54   | 11783.29      | 32948.77 |
| LargeConnected/100000     | 5253.69 | 12677.53 | 7            | 6.45   | TIMEOUT       | TIMEOUT  |


# ![Java vs Python Load Time](https://github.com/ShaharMachluf/OOP_Ex3/blob/89f41f6b706ca9bd556680457f8705fb7287697d/Media/Java%20vs%20Python/Graph/Load%20Time.png)
![](https://github.com/ShaharMachluf/OOP_Ex3/blob/26539d26fcadb2053390d0836f393aff494bf5c5/Media/Java%20vs%20Python/Graph/Center.png)![](https://github.com/ShaharMachluf/OOP_Ex3/blob/26539d26fcadb2053390d0836f393aff494bf5c5/Media/Java%20vs%20Python/Graph/Is%20Connected.png)
![](https://github.com/ShaharMachluf/OOP_Ex3/blob/26539d26fcadb2053390d0836f393aff494bf5c5/Media/Java%20vs%20Python/Graph/Save%20Time.png)
![](https://github.com/ShaharMachluf/OOP_Ex3/blob/26539d26fcadb2053390d0836f393aff494bf5c5/Media/Java%20vs%20Python/Graph/TSP.png)


