# Ejercicios Prácticos y Simulacros de Examen

## 🎯 Estructura de Exámenes Típicos PCIC

### Formato Común
- **Duración**: 3-4 horas
- **Tipo**: Opción múltiple y problemas de desarrollo
- **Temas**: Todos los contenidos del temario
- **Ponderación**: Matemáticas (30%), Algoritmos (25%), Arquitectura (20%), Programación (15%), Autómatas (10%)

---

## 📊 MATEMÁTICAS - Ejercicios de Práctica

### Álgebra Lineal

#### Ejercicio 1: Operaciones con Matrices
```
Dadas las matrices:
A = [2  1]    B = [1  3]
    [3  4]        [2  1]

Calcula:
a) A + B
b) A × B  
c) det(A)
d) A⁻¹
```

#### Ejercicio 2: Sistemas de Ecuaciones
```
Resuelve el sistema usando eliminación gaussiana:
2x + 3y - z = 1
x - y + 2z = 3
3x + y + z = 5
```

#### Ejercicio 3: Eigenvalores y Eigenvectores
```
Para la matriz A = [3  1]
                   [1  3]
Encuentra:
a) Los eigenvalores
b) Los eigenvectores correspondientes
```

### Cálculo Diferencial

#### Ejercicio 4: Límites
```
Calcula los siguientes límites:
a) lim(x→0) (sin(x)/x)
b) lim(x→∞) (3x² + 2x - 1)/(x² - 4)
c) lim(x→2) (x² - 4)/(x - 2)
```

#### Ejercicio 5: Derivadas
```
Encuentra la derivada de:
a) f(x) = x³ - 2x² + 5x - 3
b) g(x) = e^(x²) · cos(x)
c) h(x) = ln(x² + 1)
```

#### Ejercicio 6: Optimización
```
Una caja rectangular sin tapa debe tener un volumen de 32 m³.
Si el material para la base cuesta $2/m² y para los lados $1/m²,
encuentra las dimensiones que minimizan el costo.
```

### Cálculo Integral

#### Ejercicio 7: Integrales Definidas
```
Calcula:
a) ∫₀² (x² + 3x) dx
b) ∫₁⁴ (√x + 1/x) dx
c) ∫₀^(π/2) sin(x)cos(x) dx
```

#### Ejercicio 8: Técnicas de Integración
```
Resuelve:
a) ∫ x·e^x dx (por partes)
b) ∫ 1/(x² + 4) dx (sustitución trigonométrica)
c) ∫ (x + 1)/(x² + 2x + 5) dx (fracciones parciales)
```

### Ecuaciones Diferenciales

#### Ejercicio 9: EDO de Primer Orden
```
Resuelve las siguientes ecuaciones:
a) dy/dx = 3y (separación de variables)
b) dy/dx + 2y = e^(-x) (factor integrante)
c) dy/dx = (x + y)/(x - y) (homogénea)
```

#### Ejercicio 10: Modelado Biológico
```
Una población de bacterias crece según dP/dt = kP(1 - P/L),
donde P(t) es la población en el tiempo t, k es la tasa de crecimiento
y L es la capacidad límite del medio.

Si P(0) = 100, k = 0.1, L = 1000:
a) Resuelve la ecuación diferencial
b) ¿Cuándo la población alcanza 500?
c) ¿Cuál es la población límite?
```

### Probabilidad y Estadística

#### Ejercicio 11: Distribuciones
```
En un laboratorio, el 5% de las muestras están contaminadas.
Si se toman 20 muestras al azar:
a) ¿Cuál es la probabilidad de que exactamente 2 estén contaminadas?
b) ¿Cuál es la probabilidad de que al menos 1 esté contaminada?
c) ¿Cuál es el número esperado de muestras contaminadas?
```

#### Ejercicio 12: Teorema de Bayes
```
Un test médico detecta una enfermedad con 95% de precisión.
La enfermedad afecta al 2% de la población.
Si una persona da positivo, ¿cuál es la probabilidad de que
realmente tenga la enfermedad?
```

---

## 💻 ALGORITMOS - Ejercicios de Práctica

### Análisis de Complejidad

#### Ejercicio 13: Notación Big-O
```python
# Analiza la complejidad temporal de estos algoritmos:

def algoritmo_a(n):
    suma = 0
    for i in range(n):
        for j in range(n):
            suma += i * j
    return suma

def algoritmo_b(n):
    if n <= 1:
        return 1
    return algoritmo_b(n-1) + algoritmo_b(n-2)

def algoritmo_c(arr):
    n = len(arr)
    for i in range(n):
        for j in range(i+1, n):
            if arr[i] > arr[j]:
                arr[i], arr[j] = arr[j], arr[i]
    return arr
```

#### Ejercicio 14: Comparación de Algoritmos
```
Ordena los siguientes algoritmos de menor a mayor complejidad:
a) Búsqueda binaria en arreglo ordenado
b) Multiplicación de matrices n×n (algoritmo estándar)
c) Ordenamiento burbuja
d) Búsqueda lineal en arreglo
e) Ordenamiento merge sort
```

### Estructuras de Datos

#### Ejercicio 15: Implementación de Pila
```python
# Implementa una pila que soporte las siguientes operaciones:
# - push(elemento): agregar elemento al tope
# - pop(): remover y retornar elemento del tope
# - peek(): ver elemento del tope sin removerlo
# - is_empty(): verificar si está vacía
# - size(): retornar número de elementos

class Pila:
    def __init__(self):
        # Tu implementación aquí
        pass
    
    def push(self, elemento):
        # Tu implementación aquí
        pass
    
    def pop(self):
        # Tu implementación aquí
        pass
```

#### Ejercicio 16: Árbol Binario de Búsqueda
```python
# Implementa las operaciones básicas de un BST:
# - insertar(valor)
# - buscar(valor)
# - eliminar(valor)
# - recorrido_inorden()

class NodoArbol:
    def __init__(self, valor):
        self.valor = valor
        self.izquierdo = None
        self.derecho = None

class ArbolBinarioBusqueda:
    def __init__(self):
        self.raiz = None
    
    def insertar(self, valor):
        # Tu implementación aquí
        pass
    
    def buscar(self, valor):
        # Tu implementación aquí
        pass
```

### Algoritmos de Ordenamiento

#### Ejercicio 17: Análisis Comparativo
```
Para cada algoritmo de ordenamiento, completa la tabla:

| Algoritmo    | Mejor Caso | Caso Promedio | Peor Caso | Estable | In-place |
|--------------|------------|---------------|-----------|---------|----------|
| Bubble Sort  |            |               |           |         |          |
| Quick Sort   |            |               |           |         |          |
| Merge Sort   |            |               |           |         |          |
| Heap Sort    |            |               |           |         |          |
| Insertion Sort|           |               |           |         |          |
```

#### Ejercicio 18: Implementación de Quick Sort
```python
def quick_sort(arr, low, high):
    """
    Implementa Quick Sort usando partición de Lomuto
    """
    # Tu implementación aquí
    pass

def partition(arr, low, high):
    """
    Función de partición para Quick Sort
    """
    # Tu implementación aquí
    pass

# Prueba con: [64, 34, 25, 12, 22, 11, 90]
```

### Grafos

#### Ejercicio 19: Representación de Grafos
```python
# Implementa un grafo usando lista de adyacencia
# que soporte grafos dirigidos y no dirigidos

class Grafo:
    def __init__(self, dirigido=False):
        self.vertices = {}
        self.dirigido = dirigido
    
    def agregar_vertice(self, vertice):
        # Tu implementación aquí
        pass
    
    def agregar_arista(self, origen, destino, peso=1):
        # Tu implementación aquí
        pass
    
    def obtener_vecinos(self, vertice):
        # Tu implementación aquí
        pass
```

#### Ejercicio 20: BFS y DFS
```python
# Implementa BFS y DFS para el grafo anterior

def bfs(grafo, inicio):
    """Búsqueda en anchura"""
    # Tu implementación aquí
    pass

def dfs(grafo, inicio):
    """Búsqueda en profundidad"""
    # Tu implementación aquí
    pass

# Prueba con el grafo:
# A conectado con B y C
# B conectado con A, D y E
# C conectado con A y F
# D conectado con B
# E conectado con B y F
# F conectado con C y E
```

---

## 🔧 ARQUITECTURA DE COMPUTADORAS - Ejercicios

### Sistemas de Numeración

#### Ejercicio 21: Conversiones
```
Convierte los siguientes números:
a) 157₁₀ a binario, octal y hexadecimal
b) 1011101₂ a decimal, octal y hexadecimal
c) 2F7₁₆ a decimal, binario y octal
d) 567₈ a decimal, binario y hexadecimal
```

#### Ejercicio 22: Complemento a Dos
```
Representa en complemento a dos (8 bits):
a) +45
b) -37
c) +127
d) -128

Calcula:
e) 01001101 + 11010011 (en complemento a dos)
f) 01110010 - 00101001 (usando complemento a dos)
```

### Operaciones Aritméticas

#### Ejercicio 23: Aritmética Binaria
```
Realiza las siguientes operaciones en binario:
a) 1101 + 1011
b) 10110 - 01101
c) 1011 × 101
d) 110110 ÷ 110
```

#### Ejercicio 24: Punto Flotante IEEE 754
```
Convierte a formato IEEE 754 (32 bits):
a) 12.75
b) -0.125
c) 256.0

Convierte a decimal:
d) 01000001010010000000000000000000
e) 11000000001000000000000000000000
```

### Álgebra Booleana

#### Ejercicio 25: Simplificación
```
Simplifica las siguientes expresiones usando álgebra booleana:
a) AB + AC + BC (¿Se puede simplificar?)
b) (A + B)(A + C)(B + C)
c) ABC + ABC' + AB'C + A'BC
d) (A + B + C)(A + B + C')(A + B' + C)(A' + B + C)
```

#### Ejercicio 26: Mapas de Karnaugh
```
Simplifica usando mapas de Karnaugh:
F(A,B,C,D) = Σ(0,1,2,5,8,9,10)

Dibuja el mapa de 4 variables y encuentra la expresión mínima.
```

### Circuitos Secuenciales

#### Ejercicio 27: Flip-Flops
```
Para un contador de 3 bits usando JK flip-flops:
a) Diseña la tabla de estados
b) Encuentra las ecuaciones para J y K de cada flip-flop
c) Dibuja el diagrama del circuito
```

#### Ejercicio 28: Análisis de Circuito
```
Dado el siguiente circuito secuencial:
- 2 D flip-flops (Q₁, Q₀)
- D₁ = Q₁ ⊕ Q₀
- D₀ = Q₁'

a) Construye la tabla de estados
b) Dibuja el diagrama de estados
c) ¿Qué secuencia genera este circuito?
```

---

## 🎓 PROGRAMACIÓN Y POO - Ejercicios

### Conceptos de Programación

#### Ejercicio 29: Análisis de Código
```python
x = 10

def funcion_a():
    x = 20
    print(f"En funcion_a: x = {x}")
    funcion_b()

def funcion_b():
    global x
    x = 30
    print(f"En funcion_b: x = {x}")

def funcion_c():
    print(f"En funcion_c: x = {x}")

funcion_a()
funcion_c()
print(f"En main: x = {x}")

# ¿Cuál es la salida de este programa?
```

#### Ejercicio 30: Recursión
```python
def misterio(n):
    if n <= 1:
        return 1
    else:
        return n + misterio(n-2)

# ¿Qué hace esta función?
# ¿Cuál es el resultado de misterio(6)?
# ¿Cuál es la complejidad temporal?
```

### Programación Orientada a Objetos

#### Ejercicio 31: Diseño de Clases
```java
// Diseña un sistema de clases para una biblioteca
// Considera: Libro, Autor, Usuario, Préstamo

public class Libro {
    // Atributos y métodos necesarios
}

public class Autor {
    // Atributos y métodos necesarios
}

public class Usuario {
    // Atributos y métodos necesarios
}

public class Prestamo {
    // Atributos y métodos necesarios
}

// ¿Qué relaciones existen entre estas clases?
// ¿Qué métodos necesita cada clase?
```

#### Ejercicio 32: Herencia y Polimorfismo
```java
// Implementa una jerarquía de clases para figuras geométricas

abstract class Figura {
    protected String color;
    
    public Figura(String color) {
        this.color = color;
    }
    
    // Métodos abstractos que deben implementar las subclases
    public abstract double calcularArea();
    public abstract double calcularPerimetro();
}

class Circulo extends Figura {
    // Tu implementación aquí
}

class Rectangulo extends Figura {
    // Tu implementación aquí
}

class Triangulo extends Figura {
    // Tu implementación aquí
}
```

#### Ejercicio 33: Encapsulamiento
```java
// Diseña una clase CuentaBancaria que:
// - Mantenga privados el saldo y número de cuenta
// - Permita depósitos solo de cantidades positivas
// - Permita retiros solo si hay saldo suficiente
// - Lleve un registro de transacciones

public class CuentaBancaria {
    // Tu implementación aquí
}
```

### Java Específico

#### Ejercicio 34: Arrays y Métodos
```java
public class EjerciciosArrays {
    // Implementa los siguientes métodos:
    
    // 1. Encuentra el elemento máximo en un array
    public static int encontrarMaximo(int[] arr) {
        // Tu implementación aquí
    }
    
    // 2. Invierte un array in-place
    public static void invertirArray(int[] arr) {
        // Tu implementación aquí
    }
    
    // 3. Busca un elemento usando búsqueda binaria
    public static int busquedaBinaria(int[] arr, int objetivo) {
        // Tu implementación aquí
    }
    
    // 4. Fusiona dos arrays ordenados
    public static int[] fusionarArrays(int[] arr1, int[] arr2) {
        // Tu implementación aquí
    }
}
```

#### Ejercicio 35: Manejo de Excepciones
```java
// Crea un programa que:
// 1. Lea números desde teclado
// 2. Calcule su promedio
// 3. Maneje todas las excepciones posibles

import java.util.Scanner;
import java.util.ArrayList;

public class CalculadoraPromedio {
    public static void main(String[] args) {
        // Tu implementación aquí
        // Considera: InputMismatchException, NumberFormatException,
        // ArrayIndexOutOfBoundsException, etc.
    }
}
```

---

## 🤖 AUTÓMATAS Y LENGUAJES - Ejercicios

### Autómatas Finitos

#### Ejercicio 36: Diseño de AFD
```
Diseña un AFD que acepte el lenguaje:
L = {w ∈ {0,1}* | w contiene un número par de 0s y un número impar de 1s}

a) Define formalmente el AFD (Q, Σ, δ, q₀, F)
b) Dibuja el diagrama de estados
c) Traza la ejecución para las cadenas: "0110", "101", "0011"
```

#### Ejercicio 37: AFN a AFD
```
Convierte el siguiente AFN a AFD equivalente:

Estados: {q₀, q₁, q₂}
Alfabeto: {a, b}
Transiciones:
δ(q₀, a) = {q₀, q₁}
δ(q₀, b) = {q₀}
δ(q₁, a) = {q₂}
δ(q₁, b) = {q₂}
δ(q₂, a) = ∅
δ(q₂, b) = ∅
Estados finales: {q₂}
```

### Expresiones Regulares

#### Ejercicio 38: Construcción de Regex
```
Escribe expresiones regulares para:
a) Direcciones de email válidas (simplificado)
b) Números de teléfono formato (XXX) XXX-XXXX
c) Identificadores de variables en C (letra seguida de letras/dígitos)
d) Comentarios de línea en Java (// hasta final de línea)
e) Números decimales (pueden ser negativos, con punto decimal opcional)
```

#### Ejercicio 39: Regex a AFD
```
Construye un AFD para la expresión regular: (a|b)*abb
a) Usa el algoritmo de construcción estándar
b) Minimiza el AFD resultante
```

### Gramáticas Libres de Contexto

#### Ejercicio 40: Diseño de Gramática
```
Diseña gramáticas libres de contexto para:
a) L = {aⁿbⁿcⁿ | n ≥ 0} - ¿Es posible? ¿Por qué?
b) Expresiones aritméticas con +, *, (), variables
c) Declaraciones de variables en un lenguaje tipo C
d) Estructuras anidadas como {[()]}
```

#### Ejercicio 41: Análisis Sintáctico
```
Dada la gramática:
S → AB | CD
A → aA | a
B → bB | b
C → cC | c
D → dD | d

a) ¿Qué lenguaje genera?
b) Deriva la cadena "aaabbb"
c) Construye el árbol de derivación
d) ¿Es ambigua la gramática?
```

### Autómatas de Pila

#### Ejercicio 42: Diseño de AP
```
Diseña un autómata de pila para:
L = {ww^R | w ∈ {a,b}*}
donde w^R es w invertida

a) Define formalmente el AP
b) Describe el algoritmo de reconocimiento
c) Traza la ejecución para "abccba"
```

### Máquinas de Turing

#### Ejercicio 43: Diseño de MT
```
Diseña una máquina de Turing que:
a) Copie una cadena: abc#abc (donde # es separador)
b) Sume dos números unarios: 111+11=11111
c) Determine si una cadena es palíndromo

Para cada una, especifica:
- Estados y transiciones
- Descripción del algoritmo
- Análisis de complejidad temporal
```

---

## 🏆 SIMULACROS DE EXAMEN COMPLETO

### Simulacro 1 (Tiempo: 3 horas)

#### Sección A: Matemáticas (45 min)
1. **[10 pts] Álgebra Lineal**: Encuentra eigenvalores de la matriz [[3,1],[1,3]]
2. **[10 pts] Cálculo**: Deriva f(x) = xe^(x²)cos(x)
3. **[10 pts] Ecuaciones Diferenciales**: Resuelve dy/dx = y(1-y) con y(0)=0.1
4. **[15 pts] Probabilidad**: Una variable aleatoria sigue distribución normal μ=100, σ=15. Calcula P(85 < X < 115)

#### Sección B: Algoritmos (40 min)
5. **[15 pts] Complejidad**: Analiza la complejidad de este código:
```python
def algoritmo(n):
    suma = 0
    i = 1
    while i < n:
        j = 1
        while j < i:
            suma += 1
            j *= 2
        i += 1
    return suma
```
6. **[15 pts] Estructuras**: Implementa inserción en BST
7. **[10 pts] Grafos**: Aplica DFS al grafo A-B-C-D con aristas AB, AC, BD, CD

#### Sección C: Arquitectura (35 min)
8. **[10 pts] Conversión**: Convierte 156₁₀ a binario y hexadecimal
9. **[10 pts] Complemento a dos**: Representa -89 en 8 bits
10. **[15 pts] Simplificación**: Simplifica F(A,B,C) = AB'C + ABC + AB'C' usando Karnaugh

#### Sección D: Programación (30 min)
11. **[15 pts] Java**: Diseña clase Estudiante con herencia de Persona
12. **[15 pts] Análisis**: ¿Qué imprime este código Java?
```java
public class Test {
    static int x = 5;
    public static void main(String[] args) {
        Test t = new Test();
        t.metodo(x);
        System.out.println(x);
    }
    void metodo(int x) {
        x = 10;
        this.x = 15;
    }
}
```

#### Sección E: Autómatas (20 min)
13. **[10 pts] AFD**: Diseña AFD para cadenas que terminan en "01"
14. **[10 pts] Regex**: Escribe expresión regular para números enteros con signo opcional

### Simulacro 2 (Tiempo: 3 horas)

#### Problemas Integrados
1. **[25 pts] Problema de Optimización**: Una empresa de biotecnología quiere optimizar la producción de una proteína. El costo está dado por C(x) = x³ - 12x² + 45x + 100, donde x es la cantidad producida. Encuentra la cantidad que minimiza el costo y implementa un algoritmo en Java que calcule esto numéricamente.

2. **[25 pts] Análisis de Datos**: Dado un dataset de secuencias de ADN, diseña:
   - Estructura de datos para almacenar secuencias
   - Algoritmo de búsqueda de patrones (usando autómatas)
   - Análisis de complejidad
   - Implementación en Java

3. **[25 pts] Sistema de Información**: Diseña un sistema para un laboratorio:
   - Modelo de base de datos (tablas y relaciones)
   - Clases en Java con herencia
   - Algoritmos de búsqueda y ordenamiento
   - Manejo de excepciones

4. **[25 pts] Procesamiento de Señales**: Una señal biológica se digitaliza y almacena como array de enteros. Diseña:
   - Algoritmo de filtrado (promedio móvil)
   - Representación en punto flotante IEEE 754
   - Implementación con análisis de precisión
   - Pruebas con datos sintéticos

---

## 📈 CRITERIOS DE EVALUACIÓN

### Rúbrica General
- **Excelente (90-100%)**: Solución completa, eficiente, bien explicada
- **Bueno (80-89%)**: Solución correcta con errores menores
- **Satisfactorio (70-79%)**: Solución parcial, concepto correcto
- **Necesita Mejora (60-69%)**: Intento válido, errores significativos
- **Insatisfactorio (<60%)**: Solución incorrecta o incompleta

### Consejos para el Examen
1. **Lee todo el examen** antes de empezar
2. **Gestiona el tiempo**: no te atasques en un problema
3. **Muestra tu trabajo**: los pasos parciales suman puntos
4. **Verifica las respuestas** si te sobra tiempo
5. **Usa terminología correcta** y notación apropiada

### Preparación Final
- **Practica estos ejercicios** bajo condiciones de examen
- **Cronométrate** para cada sección
- **Identifica tus debilidades** y refuérzalas
- **Repasa fórmulas** y conceptos clave
- **Descansa bien** la noche anterior

¡Éxito en tu examen! 🎓
