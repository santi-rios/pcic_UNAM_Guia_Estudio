# Arquitectura de Computadoras

## 📋 Contenido del Temario
- Representación de números (binario, octal, hexadecimal, complemento a dos)
- Notación de punto fijo y punto flotante
- Operaciones lógicas básicas
- Operaciones aritméticas con números binarios
- Reducción de ecuaciones booleanas
- Circuitos digitales secuenciales usando Flip-Flops
- Manejo de memorias: RAM, ROM
- Componentes de arquitectura CISC y RISC

---

## 1. Sistemas de Numeración

### Conversiones Básicas

#### Decimal a Binario
```
125₁₀ = ?₂
125 ÷ 2 = 62 resto 1
62 ÷ 2 = 31 resto 0
31 ÷ 2 = 15 resto 1
15 ÷ 2 = 7 resto 1
7 ÷ 2 = 3 resto 1
3 ÷ 2 = 1 resto 1
1 ÷ 2 = 0 resto 1

Resultado: 1111101₂
```

#### Conversiones Rápidas
- **Binario a Octal**: Agrupa de 3 bits (derecha a izquierda)
- **Binario a Hexadecimal**: Agrupa de 4 bits (derecha a izquierda)

```
Ejemplo: 1111101₂
Para Octal: 001|111|101 = 175₈
Para Hex: 0111|1101 = 7D₁₆
```

### Tabla de Conversión Rápida
| Decimal | Binario | Octal | Hexadecimal |
|---------|---------|-------|-------------|
| 0       | 0000    | 0     | 0           |
| 1       | 0001    | 1     | 1           |
| 8       | 1000    | 10    | 8           |
| 15      | 1111    | 17    | F           |
| 16      | 10000   | 20    | 10          |

---

## 2. Representación de Números Enteros

### Complemento a Dos (Two's Complement)

#### ¿Por qué es importante?
- Permite representar números negativos
- Simplifica las operaciones aritméticas
- Es el estándar en la mayoría de computadoras

#### Cálculo del Complemento a Dos
1. **Complemento a Uno**: Invertir todos los bits
2. **Sumar 1** al resultado

```
Ejemplo: -5 en 8 bits
5₁₀ = 00000101₂
Complemento a 1: 11111010₂
Sumar 1: 11111011₂
Por tanto: -5₁₀ = 11111011₂
```

#### Rango de Representación
Para n bits:
- **Sin signo**: 0 a (2ⁿ - 1)
- **Con signo (complemento a dos)**: -2ⁿ⁻¹ a (2ⁿ⁻¹ - 1)

Ejemplo con 8 bits:
- Sin signo: 0 a 255
- Con signo: -128 a 127

---

## 3. Punto Fijo y Punto Flotante

### Punto Fijo
- **Posición decimal fija** predeterminada
- **Ejemplo**: Q15.16 (15 bits enteros, 16 bits fraccionarios)

```
Ejemplo: 12.75 en Q4.4
12₁₀ = 1100₂
0.75₁₀ = 0.1100₂ (0.5 + 0.25)
Resultado: 11001100₂
```

### Punto Flotante (IEEE 754)

#### Formato de 32 bits (Single Precision)
```
Bit:  31   30-23   22-0
     [S] [Exponente] [Mantisa]
```

- **S**: Bit de signo (1 bit)
- **Exponente**: Sesgado por 127 (8 bits)
- **Mantisa**: Fracción normalizada (23 bits)

#### Ejemplo: 12.75
```
12.75₁₀ = 1100.11₂ = 1.10011 × 2³

S = 0 (positivo)
Exponente = 3 + 127 = 130 = 10000010₂
Mantisa = 10011000000000000000000₂

IEEE 754: 01000001010011000000000000000000₂
```

---

## 4. Operaciones Lógicas Básicas

### Tablas de Verdad Fundamentales

#### AND
```
A | B | A∧B
--|---|----
0 | 0 | 0
0 | 1 | 0
1 | 0 | 0
1 | 1 | 1
```

#### OR
```
A | B | A∨B
--|---|----
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
1 | 1 | 1
```

#### XOR (Exclusive OR)
```
A | B | A⊕B
--|---|----
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
1 | 1 | 0
```

#### NAND (NOT AND)
```
A | B | A↑B
--|---|----
0 | 0 | 1
0 | 1 | 1
1 | 0 | 1
1 | 1 | 0
```

#### NOR (NOT OR)
```
A | B | A↓B
--|---|----
0 | 0 | 1
0 | 1 | 0
1 | 0 | 0
1 | 1 | 0
```

### Propiedades Importantes
- **NAND y NOR** son funcionalmente completas
- Cualquier función lógica puede implementarse solo con NAND o solo con NOR

---

## 5. Operaciones Aritméticas Binarias

### Suma Binaria
```
Reglas básicas:
0 + 0 = 0
0 + 1 = 1
1 + 0 = 1
1 + 1 = 10₂ (0 con acarreo 1)

Ejemplo: 1011₂ + 1101₂
   1011
 + 1101
   ----
  11000
```

### Resta Binaria (usando complemento a dos)
```
Para calcular A - B:
1. Calcular complemento a dos de B
2. Sumar A + (-B)

Ejemplo: 1011₂ - 0101₂
B = 0101₂
-B = 1011₂ (complemento a dos)
1011₂ + 1011₂ = 10110₂
Descartar bit más significativo: 0110₂
```

### Multiplicación Binaria
```
Ejemplo: 1011₂ × 101₂
      1011
    ×  101
    ------
      1011  (1011 × 1)
     0000   (1011 × 0, desplazado)
    1011    (1011 × 1, desplazado)
    ------
    110111
```

---

## 6. Álgebra Booleana y Simplificación

### Leyes Fundamentales
1. **Identidad**: A + 0 = A, A · 1 = A
2. **Nulo**: A + 1 = 1, A · 0 = 0
3. **Idempotencia**: A + A = A, A · A = A
4. **Complemento**: A + A' = 1, A · A' = 0
5. **Involución**: (A')' = A
6. **Conmutativa**: A + B = B + A, A · B = B · A
7. **Asociativa**: (A + B) + C = A + (B + C)
8. **Distributiva**: A · (B + C) = A · B + A · C

### Teoremas de De Morgan
- **(A + B)' = A' · B'**
- **(A · B)' = A' + B'**

### Métodos de Simplificación

#### Mapas de Karnaugh (K-Maps)
Para 3 variables (A, B, C):
```
      BC
A     00  01  11  10
0     0   1   3   2
1     4   5   7   6
```

#### Ejemplo: F(A,B,C) = Σ(1,3,5,7)
```
      BC
A     00  01  11  10
0     0   1   1   0
1     0   1   1   0

Agrupaciones:
- Columna BC=01: B'C
- Columna BC=11: BC
Resultado: F = C(B' + B) = C
```

---

## 7. Circuitos Secuenciales y Flip-Flops

### Tipos de Flip-Flops

#### SR Flip-Flop
```
Tabla de verdad:
S | R | Q(t+1) | Descripción
--|---|--------|------------
0 | 0 | Q(t)   | Sin cambio
0 | 1 | 0      | Reset
1 | 0 | 1      | Set
1 | 1 | X      | Prohibido
```

#### JK Flip-Flop
```
Tabla de verdad:
J | K | Q(t+1) | Descripción
--|---|--------|------------
0 | 0 | Q(t)   | Sin cambio
0 | 1 | 0      | Reset
1 | 0 | 1      | Set
1 | 1 | Q'(t)  | Toggle
```

#### D Flip-Flop
```
Tabla de verdad:
D | Q(t+1) | Descripción
--|--------|------------
0 | 0      | Almacena 0
1 | 1      | Almacena 1
```

#### T Flip-Flop
```
Tabla de verdad:
T | Q(t+1) | Descripción
--|--------|------------
0 | Q(t)   | Sin cambio
1 | Q'(t)  | Toggle
```

### Aplicaciones
- **Contadores**: Usando T o JK flip-flops
- **Registros**: Usando D flip-flops
- **Divisores de frecuencia**: Cadenas de flip-flops

---

## 8. Memorias

### RAM (Random Access Memory)

#### SRAM (Static RAM)
- **Características**: Rápida, volátil, costosa
- **Uso**: Cache L1, L2, L3
- **Tecnología**: Flip-flops

#### DRAM (Dynamic RAM)
- **Características**: Más lenta que SRAM, más densa, requiere refresh
- **Uso**: Memoria principal
- **Tecnología**: Capacitores

### ROM (Read-Only Memory)

#### Tipos de ROM
1. **ROM**: Programada en fábrica
2. **PROM**: Programable una vez
3. **EPROM**: Borrable con luz UV
4. **EEPROM**: Borrable eléctricamente
5. **Flash**: Tipo especial de EEPROM

### Jerarquía de Memoria
```
CPU Registers (más rápido, menor capacidad)
↓
Cache L1
↓
Cache L2
↓
Cache L3
↓
Memoria Principal (RAM)
↓
Almacenamiento Secundario (más lento, mayor capacidad)
```

---

## 9. Arquitecturas CISC vs RISC

### CISC (Complex Instruction Set Computer)

#### Características
- **Instrucciones complejas** que pueden realizar múltiples operaciones
- **Conjunto de instrucciones grande**
- **Modos de direccionamiento variados**
- **Microcódigo** para implementar instrucciones

#### Ventajas
- Menos instrucciones para el mismo programa
- Compiladores más simples
- Compatibilidad con código heredado

#### Desventajas
- Instrucciones de duración variable
- Decodificación compleja
- Optimización de pipeline más difícil

#### Ejemplo: Intel x86

### RISC (Reduced Instruction Set Computer)

#### Características
- **Instrucciones simples** y uniformes
- **Conjunto de instrucciones reducido**
- **Ejecución en un ciclo** (idealmente)
- **Pipeline eficiente**

#### Ventajas
- Diseño más simple
- Pipeline más eficiente
- Mejor rendimiento por costo
- Menor consumo de energía

#### Desventajas
- Más instrucciones para el mismo programa
- Compiladores más complejos

#### Ejemplo: ARM, MIPS, RISC-V

### Comparación
| Aspecto | CISC | RISC |
|---------|------|------|
| Complejidad de instrucciones | Alta | Baja |
| Número de instrucciones | Muchas | Pocas |
| Pipeline | Complejo | Simple |
| Consumo de energía | Alto | Bajo |
| Uso típico | PCs, servidores | Móviles, embedded |

---

## 📚 Recursos de Estudio

### Libros Recomendados
- **"Computer Organization and Design"** - Patterson & Hennessy
- **"Digital Design and Computer Architecture"** - Harris & Harris
- **"Computer Systems: A Programmer's Perspective"** - Bryant & O'Hallaron

### Herramientas Online
- [Logisim](http://www.cburch.com/logisim/) - Simulador de circuitos digitales
- [Digital Circuit Simulator](https://www.falstad.com/circuit/) - Simulador web
- [IEEE 754 Converter](https://www.h-schmidt.net/FloatConverter/IEEE754.html)

### Videos
- [Ben Eater - Digital Electronics](https://www.youtube.com/c/BenEater)
- [Neso Academy - Digital Electronics](https://www.youtube.com/playlist?list=PLBlnK6fEyqRjMH3mWf6kwqiTbT798eAOm)

---

## 🎯 Plan de Estudio (3-4 semanas)

### Semana 1: Fundamentos Numéricos
- **Día 1-2**: Sistemas de numeración y conversiones
- **Día 3-4**: Complemento a dos y aritmética binaria
- **Día 5-7**: Punto fijo y punto flotante

### Semana 2: Lógica Digital
- **Día 1-2**: Operaciones lógicas básicas
- **Día 3-4**: Álgebra booleana y simplificación
- **Día 5-7**: Mapas de Karnaugh y ejercicios

### Semana 3: Circuitos Secuenciales
- **Día 1-3**: Flip-flops y sus tipos
- **Día 4-5**: Contadores y registros
- **Día 6-7**: Diseño de circuitos secuenciales

### Semana 4: Arquitectura y Memorias
- **Día 1-3**: Tipos de memoria y jerarquía
- **Día 4-5**: Arquitecturas CISC vs RISC
- **Día 6-7**: Repaso y problemas integrados

---

## 💡 Consejos Específicos para tu Perfil

1. **Conecta con datos**: Piensa en los sistemas numéricos como codificación de datos biológicos
2. **Usa simuladores**: Visualiza los circuitos para mejor comprensión
3. **Practica conversiones**: Dedica tiempo extra a las conversiones numéricas
4. **Enfoque en aplicaciones**: Relaciona conceptos con el hardware que usas para análisis de datos
