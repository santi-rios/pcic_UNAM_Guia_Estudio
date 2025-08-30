# Algoritmos y Estructuras de Datos

## 📋 Contenido del Temario
- Notación asintótica: O, omega, Theta
- Estructuras de datos: arreglos, listas, pilas, colas, árboles
- Complejidad asintótica de funciones
- Algoritmos de ordenamiento
- Árboles de búsqueda
- Gráficas/Grafos y árboles

---

## 1. Notación Asintótica

### Conceptos Fundamentales

#### Big O (Límite Superior)
- **Definición**: f(n) = O(g(n)) si existen constantes c > 0 y n₀ tal que f(n) ≤ c·g(n) para todo n ≥ n₀
- **Significado**: Peor caso del algoritmo

#### Omega Ω (Límite Inferior)
- **Definición**: f(n) = Ω(g(n)) si existen constantes c > 0 y n₀ tal que f(n) ≥ c·g(n) para todo n ≥ n₀
- **Significado**: Mejor caso del algoritmo

#### Theta Θ (Límite Ajustado)
- **Definición**: f(n) = Θ(g(n)) si f(n) = O(g(n)) y f(n) = Ω(g(n))
- **Significado**: Comportamiento exacto del algoritmo

### Órdenes Comunes de Complejidad
1. **O(1)** - Constante
2. **O(log n)** - Logarítmica
3. **O(n)** - Lineal
4. **O(n log n)** - Lineal logarítmica
5. **O(n²)** - Cuadrática
6. **O(2ⁿ)** - Exponencial

### Conexión con tu Experiencia
En R, cuando analizas grandes datasets:
- `lapply()` vs loops anidados
- Operaciones vectorizadas vs iterativas
- Búsqueda en data.frames vs data.tables

### Ejercicios
```python
# Ejemplo: Análisis de complejidad
def buscar_elemento(lista, elemento):
    for i in range(len(lista)):  # O(n)
        if lista[i] == elemento:
            return i
    return -1

# ¿Cuál es la complejidad de este algoritmo?
# Mejor caso: O(1) - elemento en primera posición
# Peor caso: O(n) - elemento al final o no existe
# Caso promedio: O(n/2) = O(n)
```

---

## 2. Estructuras de Datos

### Arreglos (Arrays)
- **Acceso**: O(1)
- **Búsqueda**: O(n)
- **Inserción/Eliminación**: O(n)

```python
# Implementación básica
class Array:
    def __init__(self, capacidad):
        self.datos = [None] * capacidad
        self.tamaño = 0
    
    def get(self, indice):  # O(1)
        return self.datos[indice]
    
    def set(self, indice, valor):  # O(1)
        self.datos[indice] = valor
```

### Listas Enlazadas
- **Acceso**: O(n)
- **Búsqueda**: O(n)
- **Inserción al inicio**: O(1)
- **Eliminación**: O(1) si tienes la referencia

```python
class Nodo:
    def __init__(self, dato):
        self.dato = dato
        self.siguiente = None

class ListaEnlazada:
    def __init__(self):
        self.cabeza = None
    
    def insertar_inicio(self, dato):  # O(1)
        nuevo_nodo = Nodo(dato)
        nuevo_nodo.siguiente = self.cabeza
        self.cabeza = nuevo_nodo
```

### Pilas (Stack) - LIFO
- **Push**: O(1)
- **Pop**: O(1)
- **Top**: O(1)

```python
class Pila:
    def __init__(self):
        self.elementos = []
    
    def push(self, elemento):  # O(1)
        self.elementos.append(elemento)
    
    def pop(self):  # O(1)
        if not self.esta_vacia():
            return self.elementos.pop()
        return None
    
    def top(self):  # O(1)
        if not self.esta_vacia():
            return self.elementos[-1]
        return None
```

### Colas (Queue) - FIFO
- **Enqueue**: O(1)
- **Dequeue**: O(1)

```python
from collections import deque

class Cola:
    def __init__(self):
        self.elementos = deque()
    
    def enqueue(self, elemento):  # O(1)
        self.elementos.append(elemento)
    
    def dequeue(self):  # O(1)
        if not self.esta_vacia():
            return self.elementos.popleft()
        return None
```

### Árboles Binarios
- **Búsqueda**: O(log n) promedio, O(n) peor caso
- **Inserción**: O(log n) promedio
- **Eliminación**: O(log n) promedio

```python
class NodoArbol:
    def __init__(self, valor):
        self.valor = valor
        self.izquierdo = None
        self.derecho = None

class ArbolBinarioBusqueda:
    def __init__(self):
        self.raiz = None
    
    def insertar(self, valor):
        if self.raiz is None:
            self.raiz = NodoArbol(valor)
        else:
            self._insertar_recursivo(self.raiz, valor)
    
    def _insertar_recursivo(self, nodo, valor):
        if valor < nodo.valor:
            if nodo.izquierdo is None:
                nodo.izquierdo = NodoArbol(valor)
            else:
                self._insertar_recursivo(nodo.izquierdo, valor)
        else:
            if nodo.derecho is None:
                nodo.derecho = NodoArbol(valor)
            else:
                self._insertar_recursivo(nodo.derecho, valor)
```

---

## 3. Algoritmos de Ordenamiento

### Bubble Sort
- **Complejidad**: O(n²)
- **Estable**: Sí
- **In-place**: Sí

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n-i-1):
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
    return arr
```

### Merge Sort
- **Complejidad**: O(n log n)
- **Estable**: Sí
- **In-place**: No

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    
    medio = len(arr) // 2
    izquierda = merge_sort(arr[:medio])
    derecha = merge_sort(arr[medio:])
    
    return merge(izquierda, derecha)

def merge(izq, der):
    resultado = []
    i = j = 0
    
    while i < len(izq) and j < len(der):
        if izq[i] <= der[j]:
            resultado.append(izq[i])
            i += 1
        else:
            resultado.append(der[j])
            j += 1
    
    resultado.extend(izq[i:])
    resultado.extend(der[j:])
    return resultado
```

### Quick Sort
- **Complejidad**: O(n log n) promedio, O(n²) peor caso
- **Estable**: No
- **In-place**: Sí

```python
def quick_sort(arr, low=0, high=None):
    if high is None:
        high = len(arr) - 1
    
    if low < high:
        pi = partition(arr, low, high)
        quick_sort(arr, low, pi - 1)
        quick_sort(arr, pi + 1, high)
    
    return arr

def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```

---

## 4. Grafos y Árboles

### Representaciones de Grafos

#### Lista de Adyacencia
```python
class Grafo:
    def __init__(self):
        self.vertices = {}
    
    def agregar_vertice(self, vertice):
        if vertice not in self.vertices:
            self.vertices[vertice] = []
    
    def agregar_arista(self, origen, destino):
        if origen in self.vertices and destino in self.vertices:
            self.vertices[origen].append(destino)
```

#### Matriz de Adyacencia
```python
class GrafoMatriz:
    def __init__(self, num_vertices):
        self.num_vertices = num_vertices
        self.matriz = [[0] * num_vertices for _ in range(num_vertices)]
    
    def agregar_arista(self, origen, destino):
        self.matriz[origen][destino] = 1
```

### Algoritmos de Recorrido

#### BFS (Breadth-First Search)
```python
from collections import deque

def bfs(grafo, inicio):
    visitados = set()
    cola = deque([inicio])
    visitados.add(inicio)
    resultado = []
    
    while cola:
        vertice = cola.popleft()
        resultado.append(vertice)
        
        for vecino in grafo[vertice]:
            if vecino not in visitados:
                visitados.add(vecino)
                cola.append(vecino)
    
    return resultado
```

#### DFS (Depth-First Search)
```python
def dfs(grafo, inicio, visitados=None):
    if visitados is None:
        visitados = set()
    
    visitados.add(inicio)
    resultado = [inicio]
    
    for vecino in grafo[inicio]:
        if vecino not in visitados:
            resultado.extend(dfs(grafo, vecino, visitados))
    
    return resultado
```

---

## 🎯 Ejercicios Prácticos de Programación

### 💻 [Ejercicios de Programación](./ejercicios_programacion.md)

Ejercicios completos que combinan algoritmos y estructuras de datos con programación práctica:

- **Análisis de Complejidad**: Implementación y comparación de algoritmos de búsqueda (lineal, binaria, hash)
- **Estructuras de Datos**: Pilas, colas y listas enlazadas aplicadas a laboratorios biológicos
- **Árboles Binarios**: Sistema de clasificación taxonómica con BST
- **Algoritmos de Ordenamiento**: Bubble, Selection, Merge y Quick Sort para análisis de expresión génica
- **Grafos y Redes**: Redes de interacción proteína-proteína con BFS, DFS y análisis de rutas
- **Sistema Integrado**: Análisis bioinformático completo combinando todas las estructuras

### 📋 [Soluciones y Ejemplos](./soluciones_ejemplo.md)

Soluciones de referencia y herramientas de verificación:

- Implementaciones completas para comparar con tus soluciones
- Suite de tests automatizados para verificar corrección
- Funciones de benchmark para medir rendimiento
- Herramientas de debugging y optimización
- Checklist de progreso y métricas de evaluación

### Beneficios de estos ejercicios

- **Implementación desde cero** de todas las estructuras de datos fundamentales
- **Análisis empírico** de complejidad temporal y espacial
- **Aplicaciones biológicas** relevantes (genómica, taxonomía, redes de proteínas)
- **Comparación de rendimiento** entre diferentes algoritmos
- **Herramientas de verificación** para validar implementaciones
- **Preparación completa** para el examen PCIC y entrevistas técnicas

---

## 📚 Recursos de Estudio

### Libros Recomendados

- **"Introduction to Algorithms"** - Cormen, Leiserson, Rivest, Stein (CLRS)
- **"Data Structures and Algorithms in Python"** - Goodrich, Tamassia, Goldwasser
- **"Algorithms"** - Robert Sedgewick

### Plataformas Online

- [LeetCode](https://leetcode.com/) - Práctica de algoritmos
- [HackerRank](https://www.hackerrank.com/) - Problemas de programación
- [Visualgo](https://visualgo.net/) - Visualización de algoritmos
- [Big-O Cheat Sheet](https://www.bigocheatsheet.com/)

### Videos

- [CS50's Introduction to Computer Science](https://cs50.harvard.edu/x/)
- [MIT 6.006 Introduction to Algorithms](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-006-introduction-to-algorithms-fall-2011/)

---

## 🎯 Plan de Estudio (4-5 semanas)

### Semana 1: Fundamentos

- **Día 1-2**: Notación asintótica y análisis de complejidad
- **Día 3-4**: Arreglos y listas enlazadas
- **Día 5-7**: Pilas y colas, ejercicios prácticos

### Semana 2: Algoritmos de Ordenamiento

- **Día 1-2**: Bubble sort, insertion sort, selection sort
- **Día 3-4**: Merge sort y quick sort
- **Día 5-7**: Análisis comparativo y ejercicios

### Semana 3: Árboles

- **Día 1-3**: Árboles binarios y BST
- **Día 4-5**: Recorridos de árboles (inorder, preorder, postorder)
- **Día 6-7**: Operaciones en BST

### Semana 4: Grafos

- **Día 1-2**: Representaciones de grafos
- **Día 3-4**: BFS y DFS
- **Día 5-7**: Aplicaciones y problemas

### Semana 5: Repaso y Práctica Intensiva

- **Día 1-3**: Problemas integrados
- **Día 4-5**: Simulacros de examen
- **Día 6-7**: Refuerzo de temas débiles

---

## 💡 Consejos para tu Perfil

1. **Conecta con R**: Piensa en `data.frame` operations como algoritmos de búsqueda
2. **Usa Python**: Implementa estructuras para reforzar conceptos
3. **Visualiza**: Dibuja las estructuras de datos mientras las estudias
4. **Practica**: Resuelve al menos 2-3 problemas diarios en plataformas online
