# Autómatas y Lenguajes Formales

## 📋 Contenido del Temario
- Autómatas finitos
- Lenguajes regulares
- Gramáticas libres de contexto
- Autómatas de pila
- Máquinas de Turing

---

## 1. Autómatas Finitos

### Definición Formal
Un autómata finito determinista (AFD) es una 5-tupla (Q, Σ, δ, q₀, F) donde:
- **Q**: Conjunto finito de estados
- **Σ**: Alfabeto de entrada
- **δ**: Función de transición δ: Q × Σ → Q
- **q₀**: Estado inicial (q₀ ∈ Q)
- **F**: Conjunto de estados finales (F ⊆ Q)

### Ejemplo: AFD que acepta cadenas que terminan en "01"

```
Estados: Q = {q₀, q₁, q₂}
Alfabeto: Σ = {0, 1}
Estado inicial: q₀
Estados finales: F = {q₂}

Función de transición δ:
δ(q₀, 0) = q₁
δ(q₀, 1) = q₀
δ(q₁, 0) = q₁
δ(q₁, 1) = q₂
δ(q₂, 0) = q₁
δ(q₂, 1) = q₀
```

### Diagrama de Estados
```
    1     0     1
q₀ ←→ q₀ → q₁ → q₂
      ↑    ↓     ↓
      0    0     1
           ↓     ↓
          q₁ ←---q₀
```

### Autómatas Finitos No Deterministas (AFN)
- **Múltiples transiciones posibles** desde un estado con el mismo símbolo
- **Transiciones epsilon (ε)** sin consumir entrada
- **Equivalente en poder** a los AFD

#### Ejemplo: AFN que acepta cadenas con "00" o "11"
```
Estados: Q = {q₀, q₁, q₂, q₃, q₄}
Transiciones:
δ(q₀, 0) = {q₀, q₁}
δ(q₀, 1) = {q₀, q₃}
δ(q₁, 0) = {q₂}
δ(q₃, 1) = {q₄}
Estados finales: F = {q₂, q₄}
```

---

## 2. Lenguajes Regulares

### Definición
Un lenguaje es **regular** si puede ser reconocido por un autómata finito.

### Expresiones Regulares
Notación compacta para describir lenguajes regulares.

#### Operadores Básicos
- **Concatenación**: ab (a seguido de b)
- **Unión**: a|b (a o b)
- **Clausura de Kleene**: a* (cero o más a's)
- **Clausura positiva**: a+ (una o más a's)
- **Opcional**: a? (cero o una a)

#### Ejemplos de Expresiones Regulares
```
1. (0|1)*: Todas las cadenas sobre {0, 1}
2. (0|1)*01: Cadenas que terminan en "01"
3. 0*10*: Un "1" rodeado de ceros
4. (00|11)*: Cadenas de longitud par con bloques de dos símbolos iguales
5. [0-9]+: Uno o más dígitos
6. [a-zA-Z][a-zA-Z0-9]*: Identificadores válidos
```

### Propiedades de Clausura
Los lenguajes regulares son cerrados bajo:
- **Unión**: L₁ ∪ L₂
- **Concatenación**: L₁L₂
- **Clausura de Kleene**: L*
- **Complemento**: Σ* - L
- **Intersección**: L₁ ∩ L₂

### Teorema de Myhill-Nerode
Un lenguaje L es regular si y solo si tiene un número finito de clases de equivalencia bajo la relación de equivalencia de Myhill-Nerode.

---

## 3. Gramáticas Libres de Contexto

### Definición Formal
Una gramática libre de contexto (GLC) es una 4-tupla (V, T, P, S) donde:
- **V**: Conjunto de variables (no terminales)
- **T**: Conjunto de terminales
- **P**: Conjunto de producciones
- **S**: Símbolo inicial

### Ejemplo: Gramática para expresiones aritméticas
```
Variables: V = {E, T, F}
Terminales: T = {+, *, (, ), id}
Símbolo inicial: S = E

Producciones:
E → E + T | T
T → T * F | F
F → (E) | id
```

### Derivaciones
#### Derivación leftmost de "id + id * id":
```
E ⇒ E + T ⇒ T + T ⇒ F + T ⇒ id + T ⇒ id + T * F ⇒ id + F * F ⇒ id + id * F ⇒ id + id * id
```

### Forma Normal de Chomsky (CNF)
Toda producción tiene la forma:
- **A → BC** (donde B, C son no terminales)
- **A → a** (donde a es terminal)

#### Conversión a CNF
```
Original: S → AB | a
Ya está en CNF

Original: S → ABC
Conversión:
S → AX
X → BC
```

### Forma Normal de Greibach (GNF)
Toda producción tiene la forma A → aα donde:
- **a** es un terminal
- **α** es una cadena de no terminales (puede ser vacía)

---

## 4. Autómatas de Pila

### Definición Formal
Un autómata de pila (AP) es una 7-tupla (Q, Σ, Γ, δ, q₀, Z₀, F) donde:
- **Q**: Conjunto de estados
- **Σ**: Alfabeto de entrada
- **Γ**: Alfabeto de la pila
- **δ**: Función de transición
- **q₀**: Estado inicial
- **Z₀**: Símbolo inicial de la pila
- **F**: Estados finales

### Función de Transición
δ(q, a, X) donde:
- **q**: Estado actual
- **a**: Símbolo de entrada (o ε)
- **X**: Símbolo en el tope de la pila

Resultado: Conjunto de pares (p, γ) donde:
- **p**: Nuevo estado
- **γ**: Cadena que reemplaza X en la pila

### Ejemplo: AP para L = {aⁿbⁿ | n ≥ 0}
```
Estados: Q = {q₀, q₁, q₂}
Alfabeto entrada: Σ = {a, b}
Alfabeto pila: Γ = {A, Z₀}

Transiciones:
δ(q₀, a, Z₀) = {(q₀, AZ₀)}
δ(q₀, a, A) = {(q₀, AA)}
δ(q₀, b, A) = {(q₁, ε)}
δ(q₁, b, A) = {(q₁, ε)}
δ(q₁, ε, Z₀) = {(q₂, Z₀)}

Estados finales: F = {q₂}
```

### Estrategias de Aceptación
1. **Por estado final**: El autómata acepta si termina en un estado final
2. **Por pila vacía**: El autómata acepta si la pila queda vacía

---

## 5. Máquinas de Turing

### Definición Formal
Una máquina de Turing (MT) es una 7-tupla (Q, Σ, Γ, δ, q₀, qₐ, qᵣ) donde:
- **Q**: Conjunto de estados
- **Σ**: Alfabeto de entrada
- **Γ**: Alfabeto de la cinta (Σ ⊆ Γ)
- **δ**: Función de transición δ: Q × Γ → Q × Γ × {L, R}
- **q₀**: Estado inicial
- **qₐ**: Estado de aceptación
- **qᵣ**: Estado de rechazo

### Función de Transición
δ(q, X) = (p, Y, D) significa:
- En estado **q**, leyendo símbolo **X**
- Cambiar a estado **p**
- Escribir símbolo **Y**
- Mover cabeza en dirección **D** (L=izquierda, R=derecha)

### Ejemplo: MT que acepta L = {aⁿbⁿ | n ≥ 1}

#### Algoritmo:
1. Marcar la primera 'a' con 'X'
2. Buscar la primera 'b' y marcarla con 'Y'
3. Regresar al inicio
4. Repetir hasta que no haya más 'a's o 'b's
5. Verificar que solo queden marcas

#### Transiciones:
```
δ(q₀, a) = (q₁, X, R)     // Marcar primera 'a'
δ(q₁, a) = (q₁, a, R)     // Buscar 'b'
δ(q₁, Y) = (q₁, Y, R)     // Saltar 'Y's
δ(q₁, b) = (q₂, Y, L)     // Marcar primera 'b'
δ(q₂, a) = (q₂, a, L)     // Regresar
δ(q₂, Y) = (q₂, Y, L)     // Regresar
δ(q₂, X) = (q₀, X, R)     // Buscar siguiente 'a'
δ(q₀, Y) = (q₃, Y, R)     // No más 'a's, verificar
δ(q₃, Y) = (q₃, Y, R)     // Solo 'Y's
δ(q₃, ⊔) = (qₐ, ⊔, R)     // Aceptar si solo 'Y's
```

### Variantes de Máquinas de Turing
1. **MT Multicitinta**: Múltiples cintas de trabajo
2. **MT No Determinista**: Múltiples transiciones posibles
3. **MT Universal**: Puede simular cualquier otra MT

### Problemas Decidibles e Indecidibles
#### Decidibles:
- Pertenencia a lenguajes regulares
- Pertenencia a lenguajes libres de contexto
- Equivalencia de AFDs

#### Indecidibles:
- **Problema de la parada**: ¿Para toda MT M y entrada w, se detiene M(w)?
- Equivalencia de gramáticas libres de contexto
- Problema de correspondencia de Post

---

## 6. Jerarquía de Chomsky

### Clasificación de Gramáticas y Lenguajes

| Tipo | Nombre | Restricciones | Autómata | Ejemplo |
|------|--------|---------------|----------|---------|
| 0 | Irrestrictas | Ninguna | Máquina de Turing | Cualquier lenguaje recursivamente enumerable |
| 1 | Sensibles al contexto | |α| ≤ |β| | Autómata linealmente acotado | aⁿbⁿcⁿ |
| 2 | Libres de contexto | A → α | Autómata de pila | aⁿbⁿ |
| 3 | Regulares | A → aB o A → a | Autómata finito | (a|b)* |

### Relaciones de Inclusión
```
Regulares ⊂ Libres de contexto ⊂ Sensibles al contexto ⊂ Recursivamente enumerables
```

---

## 📚 Recursos de Estudio

### Libros Recomendados
- **"Introduction to Automata Theory, Languages, and Computation"** - Hopcroft, Motwani, Ullman
- **"Introduction to the Theory of Computation"** - Michael Sipser
- **"Elements of the Theory of Computation"** - Lewis & Papadimitriou

### Herramientas Online
- [JFLAP](http://www.jflap.org/) - Simulador de autómatas
- [RegExr](https://regexr.com/) - Probador de expresiones regulares
- [Regex101](https://regex101.com/) - Analizador de expresiones regulares

### Videos
- [Theory of Computation - Neso Academy](https://www.youtube.com/playlist?list=PLBlnK6fEyqRgp46KUv4ZY69yXmpwKOIev)
- [CS4102 - University of Virginia](https://www.youtube.com/playlist?list=PLHxtyCq_WDLV2_K8j_QqrNj3YG5VLOLg8)

---

## 🎯 Plan de Estudio (2-3 semanas)

### Semana 1: Autómatas y Lenguajes Regulares
- **Día 1-2**: Autómatas finitos deterministas
- **Día 3-4**: Autómatas finitos no deterministas
- **Día 5-6**: Expresiones regulares y equivalencias
- **Día 7**: Propiedades de clausura y ejercicios

### Semana 2: Gramáticas y Autómatas de Pila
- **Día 1-2**: Gramáticas libres de contexto
- **Día 3-4**: Formas normales (CNF, GNF)
- **Día 5-6**: Autómatas de pila
- **Día 7**: Equivalencia GLC-AP

### Semana 3: Máquinas de Turing y Jerarquía
- **Día 1-3**: Máquinas de Turing básicas
- **Día 4-5**: Variantes de MT y decidibilidad
- **Día 6-7**: Jerarquía de Chomsky y repaso

---

## 💡 Conexiones con tu Experiencia

### Para Biológos
1. **Autómatas finitos**: Modelos de ciclos de vida con estados (larva → pupa → adulto)
2. **Gramáticas**: Estructuras de secuencias de ADN/ARN
3. **Expresiones regulares**: Búsqueda de patrones en secuencias biológicas
4. **Máquinas de Turing**: Modelos teóricos de procesos biológicos complejos

### Aplicaciones Prácticas
- **Bioinformática**: Análisis de secuencias genéticas
- **Procesamiento de lenguaje natural**: Análisis de textos científicos
- **Compiladores**: Análisis de sintaxis en lenguajes de programación

### Ejercicios Específicos
1. Diseñar autómata para validar códigos de especies
2. Crear gramática para estructura de experimentos
3. Usar regex para buscar patrones en datos biológicos
