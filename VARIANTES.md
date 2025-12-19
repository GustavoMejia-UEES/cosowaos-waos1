# Variantes - Algoritmos Alternativos y Optimizaciones

## 1. Árbol Espejo - Variantes

### 1.1 Invertir árbol iterativamente (usando Stack)

```java
public TreeNode invertTreeIterative(TreeNode root) {
    if (root == null) {
        return null;
    }

    Stack<TreeNode> stack = new Stack<>();
    stack.push(root);

    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();

        // Intercambiar hijos
        TreeNode temp = node.left;
        node.left = node.right;
        node.right = temp;

        if (node.left != null) {
            stack.push(node.left);
        }
        if (node.right != null) {
            stack.push(node.right);
        }
    }

    return root;
}
```

**Variante**: En lugar de recursión, usa Stack explícito. Útil para árboles muy profundos.

---

### 1.2 Verificar espejo sin modifica el árbol (usando dos punteros simultáneamente)

```java
public boolean isMirrorEfficient(TreeNode t1, TreeNode t2) {
    // Usar dos pilas, una para cada árbol
    Stack<TreeNode> stack1 = new Stack<>();
    Stack<TreeNode> stack2 = new Stack<>();

    stack1.push(t1);
    stack2.push(t2);

    while (!stack1.isEmpty() && !stack2.isEmpty()) {
        TreeNode n1 = stack1.pop();
        TreeNode n2 = stack2.pop();

        if (n1 == null && n2 == null) continue;
        if (n1 == null || n2 == null || n1.val != n2.val) {
            return false;
        }

        stack1.push(n1.left);
        stack1.push(n1.right);

        stack2.push(n2.right);
        stack2.push(n2.left);
    }

    return stack1.isEmpty() && stack2.isEmpty();
}
```

**Variante**: Usa dos pilas para verificar simultáneamente sin modificar árboles.

---

### 1.3 BFS vs DFS con límite de memoria

```java
// BFS para árboles anchos (consuma mucho espacio en niveles profundos)
public List<Integer> levelOrderBFS(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        result.add(queue.poll().val);
        // ...
    }
    return result;
}

// DFS para árboles profundos (mejor para profundidad > amplitud)
public List<Integer> levelOrderDFS(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    dfsHelper(root, result);
    return result;
}

private void dfsHelper(TreeNode node, List<Integer> result) {
    if (node == null) return;
    result.add(node.val);
    dfsHelper(node.left, result);
    dfsHelper(node.right, result);
}
```

**Variante**: Elegir BFS o DFS según la estructura del árbol.

---

## 2. BST - Variantes

### 2.1 Validar BST con In-Order Traversal (más eficiente)

```java
public boolean isValidBSTInOrder(TreeNode root) {
    List<Integer> values = new ArrayList<>();
    inOrder(root, values);

    for (int i = 1; i < values.size(); i++) {
        if (values.get(i) <= values.get(i - 1)) {
            return false;
        }
    }
    return true;
}

private void inOrder(TreeNode root, List<Integer> values) {
    if (root == null) return;
    inOrder(root.left, values);
    values.add(root.val);
    inOrder(root.right, values);
}
```

**Variante**: In-Order traversal produce valores ordenados en un BST válido.

---

### 2.2 Buscar en BST balanceado (iterativo vs recursivo)

```java
// Iterativo - más eficiente en espacio
public int searchLevelIterative(TreeNode root, int target) {
    int level = 0;

    while (root != null) {
        if (root.val == target) {
            return level;
        }

        if (target < root.val) {
            root = root.left;
        } else {
            root = root.right;
        }
        level++;
    }

    return -1;
}

// Con altura vs nivel
public int searchWithHeight(TreeNode root, int target) {
    int height = getHeight(root);
    return searchWithHeightHelper(root, target, 0, height);
}

private int searchWithHeightHelper(TreeNode root, int target, int level, int totalHeight) {
    if (root == null) return -1;

    if (root.val == target) {
        return totalHeight - level; // Retornar altura desde el nodo
    }

    if (target < root.val) {
        return searchWithHeightHelper(root.left, target, level + 1, totalHeight);
    }
    return searchWithHeightHelper(root.right, target, level + 1, totalHeight);
}

private int getHeight(TreeNode root) {
    if (root == null) return 0;
    return 1 + Math.max(getHeight(root.left), getHeight(root.right));
}
```

**Variante**: Iterativo usa O(1) espacio; segunda usa altura en lugar de nivel.

---

## 3. Balanceado - Variantes

### 3.1 Usar factor de equilibrio AVL explícitamente

```java
class AVLNode {
    int val;
    AVLNode left, right;
    int height;

    AVLNode(int val) {
        this.val = val;
        this.height = 1;
    }
}

public int getBalanceFactor(AVLNode node) {
    if (node == null) return 0;
    int leftHeight = (node.left != null) ? node.left.height : 0;
    int rightHeight = (node.right != null) ? node.right.height : 0;
    return leftHeight - rightHeight;
}

public boolean isBalancedAVL(AVLNode root) {
    if (root == null) return true;

    int balanceFactor = getBalanceFactor(root);

    if (Math.abs(balanceFactor) > 1) {
        return false;
    }

    return isBalancedAVL(root.left) && isBalancedAVL(root.right);
}
```

**Variante**: Implementar como árbol AVL con balance factor explícito.

---

### 3.2 Rebalanceo automático con rotaciones

```java
public AVLNode rotateRight(AVLNode y) {
    AVLNode x = y.left;
    AVLNode T2 = x.right;

    x.right = y;
    y.left = T2;

    y.height = 1 + Math.max(getHeight(y.left), getHeight(y.right));
    x.height = 1 + Math.max(getHeight(x.left), getHeight(x.right));

    return x;
}

public AVLNode rotateLeft(AVLNode x) {
    AVLNode y = x.right;
    AVLNode T2 = y.left;

    y.left = x;
    x.right = T2;

    x.height = 1 + Math.max(getHeight(x.left), getHeight(x.right));
    y.height = 1 + Math.max(getHeight(y.left), getHeight(y.right));

    return y;
}

public AVLNode insert(AVLNode root, int val) {
    if (root == null) {
        return new AVLNode(val);
    }

    if (val < root.val) {
        root.left = insert(root.left, val);
    } else if (val > root.val) {
        root.right = insert(root.right, val);
    } else {
        return root; // Duplicado
    }

    root.height = 1 + Math.max(getHeight(root.left), getHeight(root.right));

    int balance = getBalanceFactor(root);

    // Left-Left case
    if (balance > 1 && val < root.left.val) {
        return rotateRight(root);
    }

    // Right-Right case
    if (balance < -1 && val > root.right.val) {
        return rotateLeft(root);
    }

    // Left-Right case
    if (balance > 1 && val > root.left.val) {
        root.left = rotateLeft(root.left);
        return rotateRight(root);
    }

    // Right-Left case
    if (balance < -1 && val < root.right.val) {
        root.right = rotateRight(root.right);
        return rotateLeft(root);
    }

    return root;
}
```

**Variante**: Árbol AVL auto-balanceado con rotaciones.

---

## 4. Fusionar Árboles - Variantes

### 4.1 Fusionar sin modificar árbol original

```java
public TreeNode mergeTreesNonDestructive(TreeNode t1, TreeNode t2) {
    if (t1 == null) {
        return t2;
    }
    if (t2 == null) {
        return t1;
    }

    // Crear nuevo nodo en lugar de modificar
    TreeNode merged = new TreeNode(t1.val + t2.val);
    merged.left = mergeTreesNonDestructive(t1.left, t2.left);
    merged.right = mergeTreesNonDestructive(t1.right, t2.right);

    return merged;
}
```

**Variante**: Crea un nuevo árbol sin modificar los originales.

---

### 4.2 Fusionar con ponderación

```java
public TreeNode mergeTreesWeighted(TreeNode t1, TreeNode t2, double weight1, double weight2) {
    if (t1 == null) {
        if (t2 == null) return null;
        return new TreeNode((int)(t2.val * weight2));
    }
    if (t2 == null) {
        return new TreeNode((int)(t1.val * weight1));
    }

    TreeNode merged = new TreeNode((int)(t1.val * weight1 + t2.val * weight2));
    merged.left = mergeTreesWeighted(t1.left, t2.left, weight1, weight2);
    merged.right = mergeTreesWeighted(t1.right, t2.right, weight1, weight2);

    return merged;
}
```

**Variante**: Permite pesar la contribución de cada árbol.

---

## 5. Huffman - Variantes

### 5.1 Construir árbol de Huffman desde frecuencias (versión completa)

```java
class HuffmanNode implements Comparable<HuffmanNode> {
    char ch;
    int freq;
    HuffmanNode left, right;

    HuffmanNode(char ch, int freq) {
        this.ch = ch;
        this.freq = freq;
    }

    @Override
    public int compareTo(HuffmanNode other) {
        return this.freq - other.freq;
    }
}

public HuffmanNode buildHuffmanTree(Map<Character, Integer> frequencies) {
    PriorityQueue<HuffmanNode> pq = new PriorityQueue<>();

    for (Map.Entry<Character, Integer> entry : frequencies.entrySet()) {
        pq.offer(new HuffmanNode(entry.getKey(), entry.getValue()));
    }

    while (pq.size() > 1) {
        HuffmanNode left = pq.poll();
        HuffmanNode right = pq.poll();

        HuffmanNode parent = new HuffmanNode('\0', left.freq + right.freq);
        parent.left = left;
        parent.right = right;

        pq.offer(parent);
    }

    return pq.poll();
}

public void generateCodes(HuffmanNode root, String code, Map<Character, String> codes) {
    if (root == null) return;

    if (root.ch != '\0') {
        codes.put(root.ch, code.isEmpty() ? "0" : code);
    }

    generateCodes(root.left, code + "0", codes);
    generateCodes(root.right, code + "1", codes);
}
```

**Variante**: Construye el árbol desde cero usando PriorityQueue.

---

### 5.2 Decodificar usando árbol Huffman

```java
public String decodeHuffman(HuffmanNode root, String encodedString) {
    StringBuilder decoded = new StringBuilder();
    HuffmanNode current = root;

    for (char bit : encodedString.toCharArray()) {
        current = (bit == '0') ? current.left : current.right;

        if (current.ch != '\0') {
            decoded.append(current.ch);
            current = root;
        }
    }

    return decoded.toString();
}
```

**Variante**: Decodificar string binario usando el árbol.

---

## 6. LCA - Variantes

### 6.1 LCA en BST (más eficiente)

```java
public TreeNode lowestCommonAncestorBST(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null) return null;

    // En BST, si ambos valores están en diferentes lados, root es LCA
    if (p.val < root.val && q.val < root.val) {
        return lowestCommonAncestorBST(root.left, p, q);
    }

    if (p.val > root.val && q.val > root.val) {
        return lowestCommonAncestorBST(root.right, p, q);
    }

    return root;
}
```

**Variante**: Aprovecha propiedades BST - O(log n) vs O(n).

---

### 6.2 LCA con path tracking

```java
public TreeNode lowestCommonAncestorWithPath(TreeNode root, TreeNode p, TreeNode q) {
    List<TreeNode> pathP = new ArrayList<>();
    List<TreeNode> pathQ = new ArrayList<>();

    findPath(root, p, pathP);
    findPath(root, q, pathQ);

    TreeNode lca = null;
    for (int i = 0; i < Math.min(pathP.size(), pathQ.size()); i++) {
        if (pathP.get(i) == pathQ.get(i)) {
            lca = pathP.get(i);
        } else {
            break;
        }
    }

    return lca;
}

private boolean findPath(TreeNode root, TreeNode target, List<TreeNode> path) {
    if (root == null) return false;

    path.add(root);

    if (root == target) return true;

    if (findPath(root.left, target, path) || findPath(root.right, target, path)) {
        return true;
    }

    path.remove(path.size() - 1);
    return false;
}
```

**Variante**: Encuentra caminos completos y compara.

---

## 7. Árbol Ordenado desde Array - Variantes

### 7.1 Construir con verificación de balance

```java
public TreeNode sortedArrayToBSTBalanced(int[] nums) {
    return buildBSTBalancedHelper(nums, 0, nums.length - 1);
}

private TreeNode buildBSTBalancedHelper(int[] nums, int left, int right) {
    if (left > right) return null;

    // Siempre usar punto medio para máximo balance
    int mid = left + (right - left) / 2;
    TreeNode root = new TreeNode(nums[mid]);

    root.left = buildBSTBalancedHelper(nums, left, mid - 1);
    root.right = buildBSTBalancedHelper(nums, mid + 1, right);

    return root;
}

// Verificar que está balanceado
public boolean verifyBalance(TreeNode root) {
    return getHeight(root) != -1;
}
```

**Variante**: Construye y verifica balance.

---

## 8. Trie - Variantes

### 8.1 Trie con soporte de números y símbolos

```java
class TrieNodeExtended {
    static final int CHARSET_SIZE = 256; // Soportar ASCII completo
    TrieNodeExtended[] children = new TrieNodeExtended[CHARSET_SIZE];
    boolean isEndOfWord = false;
    int frequency = 0; // Contar ocurrencias
}

public void insertExtended(TrieNodeExtended root, String word) {
    TrieNodeExtended node = root;

    for (char ch : word.toCharArray()) {
        int index = ch;
        if (node.children[index] == null) {
            node.children[index] = new TrieNodeExtended();
        }
        node = node.children[index];
    }

    node.isEndOfWord = true;
    node.frequency++;
}

public List<String> searchByPrefixWithFreq(TrieNodeExtended root, String prefix) {
    List<String> result = new ArrayList<>();
    TrieNodeExtended node = root;

    for (char ch : prefix.toCharArray()) {
        int index = ch;
        if (node.children[index] == null) {
            return result;
        }
        node = node.children[index];
    }

    dfsExtended(node, prefix, result, node.frequency);
    return result;
}

private void dfsExtended(TrieNodeExtended node, String currentWord, List<String> result, int parentFreq) {
    if (node.isEndOfWord) {
        result.add(currentWord + " (frecuencia: " + node.frequency + ")");
    }

    for (int i = 0; i < 256; i++) {
        if (node.children[i] != null) {
            dfsExtended(node.children[i], currentWord + (char)i, result, parentFreq);
        }
    }
}
```

**Variante**: Trie con frecuencias y soporte para ASCII completo.

---

### 8.2 Trie con auto-complete ordenado

```java
public List<String> autoComplete(TrieNodeExtended root, String prefix, int limit) {
    List<String> candidates = new ArrayList<>();
    TrieNodeExtended node = root;

    for (char ch : prefix.toCharArray()) {
        int index = ch;
        if (node.children[index] == null) {
            return candidates;
        }
        node = node.children[index];
    }

    dfsAutoComplete(node, prefix, candidates);

    // Ordenar por frecuencia descendente y limitar resultados
    candidates.sort((a, b) -> Integer.compare(b.length(), a.length()));
    return candidates.subList(0, Math.min(limit, candidates.size()));
}

private void dfsAutoComplete(TrieNodeExtended node, String currentWord, List<String> result) {
    if (node.isEndOfWord) {
        result.add(currentWord);
    }

    for (int i = 0; i < 256; i++) {
        if (node.children[i] != null) {
            dfsAutoComplete(node.children[i], currentWord + (char)i, result);
        }
    }
}
```

**Variante**: Auto-complete con límite de resultados.

---

## 9. Grafos - Variantes de Conversión

### 9.1 Convertir matriz a lista (inverso)

```java
public List<Integer>[] matrixToList(int[][] matrix) {
    int n = matrix.length;
    List<Integer>[] adjList = new ArrayList[n];

    for (int i = 0; i < n; i++) {
        adjList[i] = new ArrayList<>();
    }

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (matrix[i][j] != 0) {
                adjList[i].add(j);
            }
        }
    }

    return adjList;
}
```

**Variante**: Conversión inversa con soporte para pesos.

---

### 9.2 Convertir con pesos (grafo ponderado)

```java
class Edge {
    int to, weight;
    Edge(int to, int weight) {
        this.to = to;
        this.weight = weight;
    }
}

public int[][] listWithWeightsToMatrix(List<Edge>[] adjList) {
    int n = adjList.length;
    int[][] matrix = new int[n][n];

    // Inicializar con infinito (o -1 para no hay arista)
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            matrix[i][j] = Integer.MAX_VALUE;
        }
    }

    for (int i = 0; i < n; i++) {
        matrix[i][i] = 0;
        for (Edge edge : adjList[i]) {
            matrix[i][edge.to] = edge.weight;
        }
    }

    return matrix;
}
```

**Variante**: Con pesos para grafos ponderados.

---

## 10. Grafo Espejo - Variantes

### 10.1 Espejo sin crear nuevo grafo (In-place si es posible)

```java
public void mirrorGraphInPlace(List<Integer>[] graph) {
    Map<Integer, List<Integer>> newEdges = new HashMap<>();

    for (int i = 0; i < graph.length; i++) {
        newEdges.putIfAbsent(i, new ArrayList<>());
    }

    for (int i = 0; i < graph.length; i++) {
        for (int j : graph[i]) {
            newEdges.putIfAbsent(j, new ArrayList<>());
            newEdges.get(j).add(i);
        }
    }

    for (int i = 0; i < graph.length; i++) {
        graph[i].clear();
        graph[i].addAll(newEdges.getOrDefault(i, new ArrayList<>()));
    }
}
```

**Variante**: Modifica en lugar en lugar de crear nuevo grafo.

---

## 11. Fuertemente Conexo - Variantes

### 11.1 Kosaraju - Enfoque alternativo

```java
public boolean isStronglyConnectedKosaraju(List<Integer>[] graph) {
    int n = graph.length;

    // Paso 1: Llenar stack con orden de finalización
    boolean[] visited = new boolean[n];
    Stack<Integer> stack = new Stack<>();

    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            fillOrder(graph, i, visited, stack);
        }
    }

    // Paso 2: Crear grafo transpuesto
    List<Integer>[] transpose = createTranspose(graph);

    // Paso 3: DFS en grafo transpuesto
    Arrays.fill(visited, false);
    int components = 0;

    while (!stack.isEmpty()) {
        int node = stack.pop();
        if (!visited[node]) {
            dfs(transpose, node, visited);
            components++;
        }
    }

    return components == 1;
}

private void fillOrder(List<Integer>[] graph, int node, boolean[] visited, Stack<Integer> stack) {
    visited[node] = true;

    for (int neighbor : graph[node]) {
        if (!visited[neighbor]) {
            fillOrder(graph, neighbor, visited, stack);
        }
    }

    stack.push(node);
}

private List<Integer>[] createTranspose(List<Integer>[] graph) {
    int n = graph.length;
    List<Integer>[] transpose = new ArrayList[n];

    for (int i = 0; i < n; i++) {
        transpose[i] = new ArrayList<>();
    }

    for (int i = 0; i < n; i++) {
        for (int j : graph[i]) {
            transpose[j].add(i);
        }
    }

    return transpose;
}
```

**Variante**: Algoritmo de Kosaraju - más eficiente O(V+E).

---

## 12. Dijkstra - Variantes (Kruskal/MST)

### 12.1 Árbol de Expansión Mínima con Kruskal

```java
class EdgeKruskal implements Comparable<EdgeKruskal> {
    int u, v, weight;
    EdgeKruskal(int u, int v, int weight) {
        this.u = u;
        this.v = v;
        this.weight = weight;
    }

    @Override
    public int compareTo(EdgeKruskal other) {
        return this.weight - other.weight;
    }
}

public List<EdgeKruskal> kruskalMST(int n, List<EdgeKruskal> edges) {
    Collections.sort(edges);
    UnionFind uf = new UnionFind(n);
    List<EdgeKruskal> mst = new ArrayList<>();
    int totalCost = 0;

    for (EdgeKruskal edge : edges) {
        if (uf.find(edge.u) != uf.find(edge.v)) {
            uf.union(edge.u, edge.v);
            mst.add(edge);
            totalCost += edge.weight;

            if (mst.size() == n - 1) break;
        }
    }

    return mst;
}

class UnionFind {
    int[] parent, rank;

    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    void union(int x, int y) {
        int px = find(x);
        int py = find(y);

        if (rank[px] < rank[py]) {
            parent[px] = py;
        } else if (rank[px] > rank[py]) {
            parent[py] = px;
        } else {
            parent[py] = px;
            rank[px]++;
        }
    }
}
```

**Variante**: Algoritmo de Kruskal para Árbol de Expansión Mínima - alternativa a Dijkstra para MST.

---

### 12.2 Prim - MST alternativo

```java
public int primMST(int n, int[][] edges) {
    List<Integer>[] adj = new ArrayList[n];
    for (int i = 0; i < n; i++) {
        adj[i] = new ArrayList<>();
    }

    for (int[] edge : edges) {
        adj[edge[0]].add(edge[1]);
        adj[edge[1]].add(edge[0]);
    }

    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
    boolean[] visited = new boolean[n];
    int totalCost = 0;

    pq.offer(new int[]{0, 0});

    while (!pq.isEmpty()) {
        int[] curr = pq.poll();
        int cost = curr[0], node = curr[1];

        if (visited[node]) continue;
        visited[node] = true;
        totalCost += cost;

        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                pq.offer(new int[]{cost, neighbor});
            }
        }
    }

    return totalCost;
}
```

**Variante**: Algoritmo de Prim - similar a Dijkstra pero para MST.

---

## 13. Contar Caminos - Variantes

### 13.1 Contar caminos dinámicamente (con memoización)

```java
public int countPathsMemo(List<Integer>[] graph, int a, int b) {
    Map<Integer, Integer> memo = new HashMap<>();
    return countPathsDFSMemo(graph, a, b, new boolean[graph.length], memo);
}

private int countPathsDFSMemo(List<Integer>[] graph, int current, int target, boolean[] visited, Map<Integer, Integer> memo) {
    if (current == target) {
        return 1;
    }

    if (memo.containsKey(current)) {
        return memo.get(current);
    }

    visited[current] = true;
    int count = 0;

    for (int neighbor : graph[current]) {
        if (!visited[neighbor]) {
            count += countPathsDFSMemo(graph, neighbor, target, visited, memo);
        }
    }

    visited[current] = false;
    memo.put(current, count);

    return count;
}
```

**Variante**: Usa memoización para evitar recálculos.

---

### 13.2 BFS para contar caminos (iterativo)

```java
public int countPathsBFS(List<Integer>[] graph, int a, int b) {
    Queue<int[]> queue = new LinkedList<>();
    queue.offer(new int[]{a, 1}); // {nodo, cantidad_de_caminos}

    int totalPaths = 0;

    while (!queue.isEmpty()) {
        int[] curr = queue.poll();
        int node = curr[0];
        int pathCount = curr[1];

        if (node == b) {
            totalPaths += pathCount;
            continue;
        }

        for (int neighbor : graph[node]) {
            queue.offer(new int[]{neighbor, pathCount});
        }
    }

    return totalPaths;
}
```

**Variante**: BFS en lugar de DFS.

---

## 14. Grado Máximo - Variantes

### 14.1 Grado máximo con estadísticas adicionales

```java
public class DegreeStats {
    public int maxDegree;
    public int minDegree;
    public double averageDegree;
    public Map<Integer, Integer> degreeFrequency;

    DegreeStats(int max, int min, double avg, Map<Integer, Integer> freq) {
        this.maxDegree = max;
        this.minDegree = min;
        this.averageDegree = avg;
        this.degreeFrequency = freq;
    }
}

public DegreeStats calculateDegreeStats(List<Integer>[] graph) {
    Map<Integer, Integer> degreeFreq = new HashMap<>();
    int maxDegree = 0;
    int minDegree = Integer.MAX_VALUE;
    int totalDegree = 0;

    for (int i = 0; i < graph.length; i++) {
        int degree = graph[i].size();
        maxDegree = Math.max(maxDegree, degree);
        minDegree = Math.min(minDegree, degree);
        totalDegree += degree;

        degreeFreq.put(degree, degreeFreq.getOrDefault(degree, 0) + 1);
    }

    double avgDegree = (double) totalDegree / graph.length;

    return new DegreeStats(maxDegree, minDegree, avgDegree, degreeFreq);
}
```

**Variante**: Calcula estadísticas completas de grados.

---

### 14.2 Grado ponderado (para grafos con pesos)

```java
public Map<Integer, Integer> calculateWeightedDegree(List<Edge>[] graph) {
    Map<Integer, Integer> weightedDegrees = new HashMap<>();

    for (int i = 0; i < graph.length; i++) {
        int weightedDegree = 0;
        for (Edge edge : graph[i]) {
            weightedDegree += edge.weight;
        }
        weightedDegrees.put(i, weightedDegree);
    }

    return weightedDegrees;
}
```

**Variante**: Para grafos ponderados, suma pesos en lugar de contar aristas.

---

## Resumen de Variantes Clave

| Operación          | Variantes                          |
| ------------------ | ---------------------------------- |
| Recorrido          | Recursivo vs Iterativo, DFS vs BFS |
| BST                | Min/Max, In-Order, Con altura      |
| Balance            | AVL con rotaciones, Red-Black      |
| Huffman            | Construcción, Decodificación       |
| LCA                | Genérico vs BST, Con paths         |
| Trie               | Básico, Frecuencias, Auto-complete |
| Grafos             | Matriz vs Lista, Pesos             |
| MST                | Kruskal vs Prim                    |
| Fuertemente Conexo | Kosaraju, Tarjan                   |
| Caminos            | DFS, BFS, Memoización              |
