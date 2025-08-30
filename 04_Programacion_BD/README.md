# Lenguajes de Programación, Bases de Datos y Estructuras de Datos

## 📋 Contenido del Temario
- Algoritmos en pseudocódigo y análisis
- Programación modular
- Alcance estático y dinámico
- Paso de parámetros y comparación de métodos
- Variables globales y locales
- Arreglos y ordenamiento
- Análisis de llamadas a funciones
- Conceptos de POO (Programación Orientada a Objetos)
- Clases y objetos
- Sobrecarga y sobreescritura
- Encapsulamiento
- Herencia
- Java básico

---

## 1. Algoritmos en Pseudocódigo

### Estructura Básica del Pseudocódigo

```
ALGORITMO nombre_algoritmo
VARIABLES
    declaración de variables
INICIO
    secuencia de instrucciones
FIN
```

### Ejemplo: Búsqueda Lineal
```
ALGORITMO busqueda_lineal
VARIABLES
    arreglo: vector[1..n] de enteros
    elemento: entero
    i, posicion: entero
INICIO
    posicion ← -1
    PARA i ← 1 HASTA n HACER
        SI arreglo[i] = elemento ENTONCES
            posicion ← i
            ROMPER
        FIN SI
    FIN PARA
    RETORNAR posicion
FIN
```

### Estructuras de Control en Pseudocódigo

#### Condicionales
```
SI condicion ENTONCES
    instrucciones
SINO
    instrucciones
FIN SI

SEGUN variable HACER
    caso valor1: instrucciones
    caso valor2: instrucciones
    DEFECTO: instrucciones
FIN SEGUN
```

#### Iterativas
```
MIENTRAS condicion HACER
    instrucciones
FIN MIENTRAS

PARA variable ← valor_inicial HASTA valor_final HACER
    instrucciones
FIN PARA

REPETIR
    instrucciones
HASTA condicion
```

---

## 2. Programación Modular

### Conceptos Fundamentales

#### Ventajas de la Modularidad
- **Reutilización de código**
- **Facilidad de mantenimiento**
- **Desarrollo en equipo**
- **Depuración más sencilla**
- **Abstracción de complejidad**

#### Tipos de Módulos
1. **Funciones**: Retornan un valor
2. **Procedimientos**: Realizan acciones sin retornar valor
3. **Paquetes/Librerías**: Conjunto de funciones relacionadas

### Ejemplo en Python
```python
# modulo_matematicas.py
def factorial(n):
    """Calcula el factorial de n"""
    if n <= 1:
        return 1
    return n * factorial(n - 1)

def fibonacci(n):
    """Calcula el n-ésimo número de Fibonacci"""
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# Uso del módulo
import modulo_matematicas

resultado = modulo_matematicas.factorial(5)
```

---

## 3. Alcance de Variables

### Alcance Estático (Lexical Scoping)
- **Determinado en tiempo de compilación**
- **Basado en la estructura del código**
- **Usado en la mayoría de lenguajes modernos**

```python
x = 10  # Variable global

def funcion_externa():
    x = 20  # Variable local a funcion_externa
    
    def funcion_interna():
        print(x)  # Accede al x de funcion_externa (20)
    
    funcion_interna()

funcion_externa()  # Imprime: 20
```

### Alcance Dinámico
- **Determinado en tiempo de ejecución**
- **Basado en la secuencia de llamadas**
- **Usado en algunos lenguajes como Lisp (tradicionalmente)**

```python
# Simulación de alcance dinámico
x = 10

def funcion_a():
    x = 20
    funcion_b()

def funcion_b():
    print(x)  # En alcance dinámico sería 20, en estático es 10

funcion_a()
```

### Reglas de Alcance
1. **Local**: Variables definidas dentro de una función
2. **Enclosing**: Variables en funciones contenedoras
3. **Global**: Variables definidas a nivel de módulo
4. **Built-in**: Variables predefinidas del lenguaje

---

## 4. Paso de Parámetros

### Métodos de Paso de Parámetros

#### Paso por Valor
- **Se copia el valor** del argumento
- **Cambios en el parámetro no afectan** la variable original

```java
// Java - Tipos primitivos
public void incrementar(int numero) {
    numero++;  // Solo se modifica la copia
}

int x = 5;
incrementar(x);
System.out.println(x);  // Imprime: 5
```

#### Paso por Referencia
- **Se pasa la dirección** de la variable
- **Cambios en el parámetro afectan** la variable original

```cpp
// C++ - Referencias
void incrementar(int& numero) {
    numero++;  // Modifica la variable original
}

int x = 5;
incrementar(x);
cout << x;  // Imprime: 6
```

#### Paso por Objeto/Referencia de Objeto
- **Se pasa la referencia** al objeto
- **Útil para objetos grandes**

```python
# Python - Listas (mutables)
def modificar_lista(lista):
    lista.append(4)  # Modifica la lista original

mi_lista = [1, 2, 3]
modificar_lista(mi_lista)
print(mi_lista)  # Imprime: [1, 2, 3, 4]

# Python - Enteros (inmutables)
def incrementar(numero):
    numero += 1  # Crea un nuevo objeto

x = 5
incrementar(x)
print(x)  # Imprime: 5
```

---

## 5. Variables Globales y Locales

### Buenas Prácticas
1. **Minimizar el uso de variables globales**
2. **Usar constantes globales** cuando sea apropiado
3. **Preferir paso de parámetros** sobre variables globales

### Ejemplo en Python
```python
# Variable global
contador_global = 0

def incrementar_contador():
    global contador_global  # Necesario para modificar
    contador_global += 1

def mostrar_contador():
    print(f"Contador: {contador_global}")  # Solo lectura, no necesita global

# Mejor práctica: usar parámetros
def incrementar_contador_local(contador):
    return contador + 1

contador = 0
contador = incrementar_contador_local(contador)
```

---

## 6. Análisis de Llamadas a Funciones

### Stack de Llamadas (Call Stack)

#### Ejemplo de Recursión
```python
def factorial(n):
    print(f"Llamada: factorial({n})")
    if n <= 1:
        print(f"Caso base: retornando 1")
        return 1
    else:
        resultado = n * factorial(n - 1)
        print(f"Retornando: {n} * factorial({n-1}) = {resultado}")
        return resultado

factorial(3)
```

#### Análisis del Stack
```
Stack de llamadas para factorial(3):
1. factorial(3) entra al stack
2. factorial(2) entra al stack  
3. factorial(1) entra al stack
4. factorial(1) retorna 1, sale del stack
5. factorial(2) retorna 2*1=2, sale del stack
6. factorial(3) retorna 3*2=6, sale del stack
```

---

## 7. Programación Orientada a Objetos (POO)

### Conceptos Fundamentales

#### Clases y Objetos
```java
// Definición de clase
public class Animal {
    // Atributos (variables de instancia)
    private String nombre;
    private int edad;
    
    // Constructor
    public Animal(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
    }
    
    // Métodos
    public void hacerSonido() {
        System.out.println("El animal hace un sonido");
    }
    
    // Getters y Setters
    public String getNombre() {
        return nombre;
    }
    
    public void setNombre(String nombre) {
        this.nombre = nombre;
    }
}

// Creación de objetos
Animal perro = new Animal("Firulais", 3);
Animal gato = new Animal("Miau", 2);
```

### Encapsulamiento
- **Ocultar los detalles internos** de implementación
- **Controlar el acceso** a los datos
- **Usar modificadores de acceso**

```java
public class CuentaBancaria {
    private double saldo;  // Atributo privado
    
    public void depositar(double cantidad) {
        if (cantidad > 0) {
            saldo += cantidad;
        }
    }
    
    public boolean retirar(double cantidad) {
        if (cantidad > 0 && cantidad <= saldo) {
            saldo -= cantidad;
            return true;
        }
        return false;
    }
    
    public double getSaldo() {
        return saldo;  // Acceso controlado
    }
}
```

### Herencia
- **Crear nuevas clases** basadas en clases existentes
- **Reutilizar código** y establecer relaciones
- **Jerarquía de clases**

```java
// Clase padre (superclase)
public class Animal {
    protected String nombre;
    
    public Animal(String nombre) {
        this.nombre = nombre;
    }
    
    public void comer() {
        System.out.println(nombre + " está comiendo");
    }
}

// Clase hija (subclase)
public class Perro extends Animal {
    public Perro(String nombre) {
        super(nombre);  // Llamada al constructor padre
    }
    
    public void ladrar() {
        System.out.println(nombre + " está ladrando");
    }
    
    @Override
    public void comer() {
        System.out.println(nombre + " está comiendo croquetas");
    }
}
```

### Polimorfismo

#### Sobrecarga (Overloading)
- **Múltiples métodos** con el mismo nombre
- **Diferentes parámetros**

```java
public class Calculadora {
    public int sumar(int a, int b) {
        return a + b;
    }
    
    public double sumar(double a, double b) {
        return a + b;
    }
    
    public int sumar(int a, int b, int c) {
        return a + b + c;
    }
}
```

#### Sobreescritura (Overriding)
- **Redefinir métodos** heredados
- **Mismo nombre y parámetros**

```java
public class Vehiculo {
    public void acelerar() {
        System.out.println("El vehículo acelera");
    }
}

public class Coche extends Vehiculo {
    @Override
    public void acelerar() {
        System.out.println("El coche acelera pisando el pedal");
    }
}

public class Bicicleta extends Vehiculo {
    @Override
    public void acelerar() {
        System.out.println("La bicicleta acelera pedaleando");
    }
}
```

---

## 8. Java Básico

### Estructura Básica de un Programa Java
```java
public class HolaMundo {
    public static void main(String[] args) {
        System.out.println("¡Hola, Mundo!");
    }
}
```

### Tipos de Datos en Java

#### Tipos Primitivos
```java
// Enteros
byte edad = 25;        // 8 bits
short año = 2024;      // 16 bits
int poblacion = 1000000; // 32 bits
long distancia = 299792458L; // 64 bits

// Decimales
float precio = 19.99f;  // 32 bits
double precision = 3.141592653589793; // 64 bits

// Otros
boolean esVerdadero = true;
char letra = 'A';
```

#### Tipos de Referencia
```java
String nombre = "Juan";
int[] numeros = {1, 2, 3, 4, 5};
ArrayList<String> lista = new ArrayList<>();
```

### Estructuras de Control
```java
// Condicionales
if (edad >= 18) {
    System.out.println("Es mayor de edad");
} else if (edad >= 13) {
    System.out.println("Es adolescente");
} else {
    System.out.println("Es niño");
}

// Switch
switch (dia) {
    case "lunes":
        System.out.println("Inicio de semana");
        break;
    case "viernes":
        System.out.println("Fin de semana laboral");
        break;
    default:
        System.out.println("Día regular");
}

// Bucles
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}

while (condicion) {
    // código
}

do {
    // código
} while (condicion);
```

### Arrays en Java
```java
// Declaración e inicialización
int[] numeros = new int[5];
int[] valores = {1, 2, 3, 4, 5};

// Acceso y modificación
numeros[0] = 10;
int primero = numeros[0];

// Arrays multidimensionales
int[][] matriz = new int[3][3];
int[][] tabla = {{1, 2}, {3, 4}, {5, 6}};
```

### Manejo de Excepciones
```java
try {
    int resultado = dividir(10, 0);
    System.out.println(resultado);
} catch (ArithmeticException e) {
    System.out.println("Error: División por cero");
} finally {
    System.out.println("Operación completada");
}

public static int dividir(int a, int b) throws ArithmeticException {
    if (b == 0) {
        throw new ArithmeticException("División por cero no permitida");
    }
    return a / b;
}
```

---

## 9. Bases de Datos (Conceptos Básicos)

### Modelo Relacional
- **Tablas (relaciones)** con filas y columnas
- **Claves primarias** para identificar registros únicos
- **Claves foráneas** para establecer relaciones

### SQL Básico
```sql
-- Crear tabla
CREATE TABLE estudiantes (
    id INT PRIMARY KEY,
    nombre VARCHAR(50),
    edad INT,
    carrera VARCHAR(100)
);

-- Insertar datos
INSERT INTO estudiantes (id, nombre, edad, carrera) 
VALUES (1, 'Ana', 20, 'Computación');

-- Consultar datos
SELECT nombre, edad FROM estudiantes WHERE carrera = 'Computación';

-- Actualizar datos
UPDATE estudiantes SET edad = 21 WHERE id = 1;

-- Eliminar datos
DELETE FROM estudiantes WHERE id = 1;
```

---

## 📚 Recursos de Estudio

### Libros Recomendados
- **"Clean Code"** - Robert C. Martin
- **"Effective Java"** - Joshua Bloch
- **"Head First Object-Oriented Analysis and Design"**
- **"Introduction to Algorithms"** - CLRS

### Plataformas Online
- [Oracle Java Tutorials](https://docs.oracle.com/javase/tutorial/)
- [Codecademy](https://www.codecademy.com/)
- [HackerRank](https://www.hackerrank.com/)
- [LeetCode](https://leetcode.com/)

### IDEs Recomendados
- **IntelliJ IDEA** (Recomendado para Java)
- **Eclipse**
- **VS Code** con extensiones Java

---

## 🎯 Plan de Estudio (3-4 semanas)

### Semana 1: Fundamentos de Programación
- **Día 1-2**: Pseudocódigo y análisis de algoritmos
- **Día 3-4**: Programación modular y alcance de variables
- **Día 5-7**: Paso de parámetros y análisis de llamadas

### Semana 2: Introducción a POO
- **Día 1-2**: Conceptos básicos: clases y objetos
- **Día 3-4**: Encapsulamiento y métodos
- **Día 5-7**: Herencia básica

### Semana 3: POO Avanzada y Java
- **Día 1-2**: Polimorfismo: sobrecarga y sobreescritura
- **Día 3-4**: Sintaxis básica de Java
- **Día 5-7**: Estructuras de control en Java

### Semana 4: Java Intermedio y Repaso
- **Día 1-2**: Arrays y manejo de excepciones
- **Día 3-4**: Conceptos básicos de bases de datos
- **Día 5-7**: Proyectos prácticos y repaso integral

---

## 💡 Conexiones con tu Experiencia

### Para Biológos
1. **Programación modular**: Similar a organizar análisis en scripts separados en R
2. **POO**: Piensa en especies como clases y organismos individuales como objetos
3. **Herencia**: Jerarquías taxonómicas (Reino → Filo → Clase → Orden...)
4. **Bases de datos**: Similar a datasets de biodiversidad que ya manejas

### Ejercicios Específicos
1. **Crear clase "Organismo"** con herencia para diferentes especies
2. **Implementar algoritmos de búsqueda** en datasets biológicos
3. **Diseñar base de datos** para experimentos de laboratorio
