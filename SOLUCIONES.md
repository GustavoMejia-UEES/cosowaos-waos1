# Soluciones - Estructura de Datos (Árboles, Tries y Grafos)

## 1. Árbol Espejo

### 1.1 Devolver el árbol espejo

**Concepto**: Crear un árbol donde el hijo izquierdo y derecho de cada nodo están intercambiados.

```java
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;

    TreeNode(int val) {
        this.val = val;
    }
}

public TreeNode invertTree(TreeNode root) {
    if (root == null) {
        return null;
    }

    // Intercambiar hijo izquierdo y derecho
    TreeNode temp = root.left;
    root.left = root.right;
    root.right = temp;

    // Recursivamente invertir los subárboles
    invertTree(root.left);
    invertTree(root.right);

    return root;
}
```

**Explicación**: Se intercambian recursivamente los hijos de cada nodo. Caso base: si el nodo es nulo, retornar null.

---

### 1.2 Verificar si B es espejo de A

```java
public boolean isMirror(TreeNode a, TreeNode b) {
    if (a == null && b == null) {
        return true;
    }
    if (a == null || b == null) {
        return false;
    }

    return (a.val == b.val) &&
           isMirror(a.left, b.right) &&
           isMirror(a.right, b.left);
}
```

**Explicación**: Comparar si los valores son iguales y verificar que el subarboil izquierdo de A sea espejo del derecho de B.

---

### 1.3 Recorrido en Anchura (BFS)

**Concepto**: Usar una cola (Queue) para recorrer nivel por nivel.

```java
import java.util.*;

public List<Integer> levelOrder(TreeNode root) {
    List<Integer> result = new ArrayList<>();

    if (root == null) {
        return result;
    }

    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        TreeNode node = queue.poll();
        result.add(node.val);

        if (node.left != null) {
            queue.offer(node.left);
        }
        if (node.right != null) {
            queue.offer(node.right);
        }
    }

    return result;
}
```

**Explicación**: Se usa una Queue. Se añade la raíz, luego se procesa nodo por nodo, añadiendo sus hijos al final de la cola.

---

## 2. Árbol de Búsqueda Binario (BST)

### 2.1 Verificar si es un BST

**Concepto**: Un BST es válido si todos los nodos en el subárbol izquierdo son menores y en el derecho son mayores.

```java
public boolean isValidBST(TreeNode root) {
    return isValidBSTHelper(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean isValidBSTHelper(TreeNode root, long min, long max) {
    if (root == null) {
        return true;
    }

    if (root.val <= min || root.val >= max) {
        return false;
    }

    return isValidBSTHelper(root.left, min, root.val) &&
           isValidBSTHelper(root.right, root.val, max);
}
```

**Explicación**: Se mantienen límites (min, max) para cada nodo. El valor debe estar entre esos límites.

---

### 2.2 Buscar valor y retornar su nivel

```java
public int searchLevel(TreeNode root, int target) {
    return searchLevelHelper(root, target, 0);
}

private int searchLevelHelper(TreeNode root, int target, int level) {
    if (root == null) {
        return -1; // No encontrado
    }

    if (root.val == target) {
        return level;
    }

    if (target < root.val) {
        return searchLevelHelper(root.left, target, level + 1);
    } else {
        return searchLevelHelper(root.right, target, level + 1);
    }
}
```

**Explicación**: Se recorre el BST (izquierda si menor, derecha si mayor) contando niveles.

---

## 3. Árbol Balanceado

### 3.1 Verificar si un árbol está balanceado

**Concepto**: Un árbol es balanceado si para cada nodo, el factor de equilibrio está en [-1, 0, 1] y todos sus subárboles también están balanceados.

```java
public boolean isBalanced(TreeNode root) {
    return getHeight(root) != -1;
}

private int getHeight(TreeNode root) {
    if (root == null) {
        return 0;
    }

    int leftHeight = getHeight(root.left);
    int rightHeight = getHeight(root.right);

    // Si algún subárbol no está balanceado, retornar -1
    if (leftHeight == -1 || rightHeight == -1) {
        return -1;
    }

    // Si el factor de equilibrio está fuera de [-1, 1], no está balanceado
    if (Math.abs(leftHeight - rightHeight) > 1) {
        return -1;
    }

    return Math.max(leftHeight, rightHeight) + 1;
}
```

**Explicación**: Se calcula recursivamente la altura. Si en algún punto el factor |izq - der| > 1, se retorna -1 (indicador de desbalance).

---

## 4. Fusionar dos Árboles

### 4.1 Fusionar dos árboles binarios

**Concepto**: Sumar nodos que se superponen, copiar nodos que no.

```java
public TreeNode mergeTrees(TreeNode t1, TreeNode t2) {
    if (t1 == null) {
        return t2;
    }
    if (t2 == null) {
        return t1;
    }

    // Sumar valores de nodos superpuestos
    t1.val += t2.val;

    // Recursivamente fusionar subárboles
    t1.left = mergeTrees(t1.left, t2.left);
    t1.right = mergeTrees(t1.right, t2.right);

    return t1;
}
```

**Explicación**: Si ambos tienen nodo, sumar valores y fusionar recursivamente. Si solo uno tiene nodo, devolver ese subárbol.

---

## 5. Árbol de Huffman

### 5.1 Reconstruir árbol de Huffman desde códigos

**Concepto**: Dado un mapa de char → código Huffman, reconstruir el árbol.

```java
class HuffmanNode {
    char ch;
    HuffmanNode left;
    HuffmanNode right;
}

public HuffmanNode reconstructHuffmanTree(Map<Character, String> huffmanCodes) {
    HuffmanNode root = new HuffmanNode();

    for (Map.Entry<Character, String> entry : huffmanCodes.entrySet()) {
        char ch = entry.getKey();
        String code = entry.getValue();

        HuffmanNode current = root;

        // Recorrer el árbol según el código
        for (int i = 0; i < code.length(); i++) {
            char bit = code.charAt(i);

            if (bit == '0') {
                if (current.left == null) {
                    current.left = new HuffmanNode();
                }
                current = current.left;
            } else {
                if (current.right == null) {
                    current.right = new HuffmanNode();
                }
                current = current.right;
            }
        }

        // Marcar el carácter en la hoja
        current.ch = ch;
    }

    return root;
}
```

**Explicación**: Para cada carácter y su código, se navega por el árbol (0 = izquierda, 1 = derecha) creando nodos según sea necesario.

---

## 6. Ancestro Común Más Bajo (LCA)

### 6.1 Encontrar LCA

**Concepto**: Encontrar el nodo más profundo que es ancestro de ambos nodos.

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null) {
        return null;
    }

    // Si encontramos p o q, retornar ese nodo
    if (root == p || root == q) {
        return root;
    }

    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);

    // Si ambos lados tienen resultados, root es el LCA
    if (left != null && right != null) {
        return root;
    }

    // Si solo uno tiene resultado, ese es el LCA
    return left != null ? left : right;
}
```

**Explicación**: Se busca recursivamente en izquierda y derecha. Si ambas ramas retornan un nodo no nulo, la raíz actual es el LCA.

---

## 7. BST Balanceado desde Array Ordenado

### 7.1 Construir BST equilibrado desde array ordenado

**Concepto**: Usar el elemento del medio como raíz para mantener equilibrio.

```java
public TreeNode sortedArrayToBST(int[] nums) {
    return buildBSTHelper(nums, 0, nums.length - 1);
}

private TreeNode buildBSTHelper(int[] nums, int left, int right) {
    if (left > right) {
        return null;
    }

    int mid = left + (right - left) / 2;
    TreeNode root = new TreeNode(nums[mid]);

    root.left = buildBSTHelper(nums, left, mid - 1);
    root.right = buildBSTHelper(nums, mid + 1, right);

    return root;
}
```

**Explicación**: Se selecciona el elemento del medio como raíz, garantizando equilibrio. Recursivamente construir subárboles izquierdo y derecho.

---

## 8. Trie (Árbol de Prefijos)

### 8.1 Estructura Trie

```java
class TrieNode {
    Map<Character, TrieNode> children = new HashMap<>();
    boolean isEndOfWord = false;
}

class Trie {
    private TrieNode root;

    public Trie() {
        root = new TrieNode();
    }

    // Insertar palabra
    public void insert(String word) {
        TrieNode node = root;

        for (char ch : word.toCharArray()) {
            if (!node.children.containsKey(ch)) {
                node.children.put(ch, new TrieNode());
            }
            node = node.children.get(ch);
        }

        node.isEndOfWord = true;
    }

    // Buscar prefijo y retornar todas las palabras
    public List<String> searchByPrefix(String prefix) {
        List<String> result = new ArrayList<>();
        TrieNode node = root;

        // Navegar hasta el final del prefijo
        for (char ch : prefix.toCharArray()) {
            if (!node.children.containsKey(ch)) {
                return result; // Prefijo no existe
            }
            node = node.children.get(ch);
        }

        // DFS para encontrar todas las palabras desde este nodo
        dfs(node, prefix, result);
        return result;
    }

    private void dfs(TrieNode node, String currentWord, List<String> result) {
        if (node.isEndOfWord) {
            result.add(currentWord);
        }

        for (char ch : node.children.keySet()) {
            dfs(node.children.get(ch), currentWord + ch, result);
        }
    }
}
```

**Explicación**: Cada nodo tiene un mapa de caracteres a nodos hijos. `isEndOfWord` marca fin de palabra. Buscar prefijo navega hasta ese punto y luego usa DFS para obtener todas las palabras.

---

## 9. Grafos - Conversión de Estructuras

### 9.1 Convertir lista de adyacencia a matriz de adyacencia

```java
public int[][] listToMatrix(List<Integer>[] adjList) {
    int n = adjList.length;
    int[][] matrix = new int[n][n];

    for (int i = 0; i < n; i++) {
        for (int j : adjList[i]) {
            matrix[i][j] = 1;
        }
    }

    return matrix;
}
```

**Explicación**: Para cada vértice i, marcar con 1 en matrix[i][j] si hay arista hacia j.

---

## 10. Grafo Espejo

### 10.1 Invertir direcciones de arcos

```java
public List<Integer>[] mirrorGraph(List<Integer>[] graph) {
    int n = graph.length;
    List<Integer>[] mirror = new ArrayList[n];

    for (int i = 0; i < n; i++) {
        mirror[i] = new ArrayList<>();
    }

    // Invertir todas las aristas
    for (int i = 0; i < n; i++) {
        for (int j : graph[i]) {
            mirror[j].add(i);
        }
    }

    return mirror;
}
```

**Explicación**: Para cada arista i → j, crear una arista j → i en el grafo espejo.

---

## 11. Grafo Fuertemente Conexo

### 11.1 Verificar si es fuertemente conexo

**Concepto**: Un grafo es fuertemente conexo si existe camino de cualquier vértice a cualquier otro.

```java
public boolean isStronglyConnected(List<Integer>[] graph) {
    int n = graph.length;

    // Verificar si todos los vértices son alcanzables desde el vértice 0
    if (!canReachAll(graph, 0, n)) {
        return false;
    }

    // Crear grafo inverso
    List<Integer>[] reverseGraph = createReverseGraph(graph, n);

    // Verificar si todos los vértices son alcanzables desde el vértice 0 en grafo inverso
    return canReachAll(reverseGraph, 0, n);
}

private boolean canReachAll(List<Integer>[] graph, int start, int n) {
    boolean[] visited = new boolean[n];
    dfs(graph, start, visited);

    for (boolean v : visited) {
        if (!v) return false;
    }
    return true;
}

private void dfs(List<Integer>[] graph, int node, boolean[] visited) {
    visited[node] = true;

    for (int neighbor : graph[node]) {
        if (!visited[neighbor]) {
            dfs(graph, neighbor, visited);
        }
    }
}

private List<Integer>[] createReverseGraph(List<Integer>[] graph, int n) {
    List<Integer>[] reverse = new ArrayList[n];
    for (int i = 0; i < n; i++) {
        reverse[i] = new ArrayList<>();
    }

    for (int i = 0; i < n; i++) {
        for (int j : graph[i]) {
            reverse[j].add(i);
        }
    }

    return reverse;
}
```

**Explicación**: Un grafo es fuertemente conexo si todos los vértices son alcanzables desde cualquier vértice. Se verifica haciendo DFS desde un vértice en el grafo normal e inverso.

---

## 12. Camino Más Corto (Post-Dijkstra)

### 12.1 Reconstruir camino más corto

**Concepto**: Usar los predecesores para reconstruir el camino.

```java
class DijkstraNode {
    int target;
    int predecessor;
    int minDistance;
}

public List<Integer> shortestPath(int source, int target, PriorityQueue<DijkstraNode> dijkstraResult) {
    List<Integer> path = new ArrayList<>();

    // Crear mapa de target → nodo Dijkstra para acceso rápido
    Map<Integer, DijkstraNode> resultMap = new HashMap<>();
    while (!dijkstraResult.isEmpty()) {
        DijkstraNode node = dijkstraResult.poll();
        resultMap.put(node.target, node);
    }

    // Reconstruir camino desde target hasta source
    int current = target;
    while (current != -1) {
        path.add(0, current);
        if (current == source) break;

        DijkstraNode node = resultMap.get(current);
        current = node.predecessor;
    }

    return path;
}
```

**Explicación**: Se usa el campo `predecessor` para rastrear hacia atrás desde el target hasta el source.

---

## 13. Contar Caminos en un Grafo

### 13.1 Contar caminos de A a B

```java
public int countPaths(List<Integer>[] graph, int a, int b) {
    return countPathsDFS(graph, a, b, new boolean[graph.length]);
}

private int countPathsDFS(List<Integer>[] graph, int current, int target, boolean[] visited) {
    if (current == target) {
        return 1;
    }

    visited[current] = true;
    int count = 0;

    for (int neighbor : graph[current]) {
        if (!visited[neighbor]) {
            count += countPathsDFS(graph, neighbor, target, visited);
        }
    }

    visited[current] = false; // Backtrack

    return count;
}
```

**Explicación**: DFS con backtracking. Al desmarcar `visited[current]` al retornar, permitimos que otros caminos pasen por ese nodo.

---

## 14. Grado Máximo del Grafo

### 14.1 Encontrar grado máximo

```java
public int maxDegree(List<Integer>[] graph) {
    int maxDegree = 0;

    for (int i = 0; i < graph.length; i++) {
        maxDegree = Math.max(maxDegree, graph[i].size());
    }

    return maxDegree;
}
```

**Explicación**: El grado de un vértice es el número de aristas incidentes. En lista de adyacencia, es el tamaño de la lista.

---

## Resumen de Complejidades

| Operación             | Tiempo   | Espacio |
| --------------------- | -------- | ------- |
| Invertir árbol        | O(n)     | O(h)    |
| BST - Buscar          | O(log n) | O(h)    |
| Verificar balanceado  | O(n)     | O(h)    |
| Trie - Insertar       | O(L)     | O(L)    |
| Trie - Buscar prefijo | O(L + M) | O(M)    |
| DFS en grafo          | O(V + E) | O(V)    |
| Contar caminos        | O(V + E) | O(V)    |
