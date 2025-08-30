# Soluciones y Ejemplos - Ejercicios de Matemáticas

## 🔍 Ejemplos de Implementación

Aquí tienes algunas soluciones de ejemplo para verificar tu progreso y entender los conceptos.

---

## 1. Álgebra Lineal - Soluciones Ejemplo

### Solución 1.1: Operaciones Básicas con Matrices

```python
import numpy as np

def suma_matrices(A, B):
    """Suma dos matrices 3x3"""
    if len(A) != len(B) or len(A[0]) != len(B[0]):
        raise ValueError("Las matrices deben tener las mismas dimensiones")
    
    resultado = []
    for i in range(len(A)):
        fila = []
        for j in range(len(A[0])):
            fila.append(A[i][j] + B[i][j])
        resultado.append(fila)
    
    return resultado

def multiplicacion_matrices(A, B):
    """Multiplica dos matrices 3x3"""
    n = len(A)
    resultado = [[0 for _ in range(n)] for _ in range(n)]
    
    for i in range(n):
        for j in range(n):
            for k in range(n):
                resultado[i][j] += A[i][k] * B[k][j]
    
    return resultado

def determinante_3x3(A):
    """Calcula el determinante de una matriz 3x3"""
    a11, a12, a13 = A[0]
    a21, a22, a23 = A[1]
    a31, a32, a33 = A[2]
    
    det = (a11 * (a22*a33 - a23*a32) - 
           a12 * (a21*a33 - a23*a31) + 
           a13 * (a21*a32 - a22*a31))
    
    return det

def matriz_cofactores(A):
    """Calcula la matriz de cofactores para una matriz 3x3"""
    def menor_2x2(matriz, fila_omitir, col_omitir):
        """Calcula el determinante del menor 2x2"""
        menor = []
        for i in range(3):
            if i != fila_omitir:
                fila_menor = []
                for j in range(3):
                    if j != col_omitir:
                        fila_menor.append(matriz[i][j])
                menor.append(fila_menor)
        return menor[0][0] * menor[1][1] - menor[0][1] * menor[1][0]
    
    cofactores = []
    for i in range(3):
        fila_cofactores = []
        for j in range(3):
            menor_det = menor_2x2(A, i, j)
            cofactor = ((-1) ** (i + j)) * menor_det
            fila_cofactores.append(cofactor)
        cofactores.append(fila_cofactores)
    
    return cofactores

def transponer_matriz(A):
    """Transpone una matriz"""
    return [[A[j][i] for j in range(len(A))] for i in range(len(A[0]))]

def multiplicar_escalar(A, escalar):
    """Multiplica una matriz por un escalar"""
    return [[A[i][j] * escalar for j in range(len(A[0]))] for i in range(len(A))]

def inversa_3x3(A):
    """Calcula la inversa de una matriz 3x3"""
    det = determinante_3x3(A)
    
    if abs(det) < 1e-10:
        raise ValueError("La matriz no es invertible (determinante ≈ 0)")
    
    # Matriz de cofactores
    cofactores = matriz_cofactores(A)
    
    # Matriz adjunta (transpuesta de cofactores)
    adjunta = transponer_matriz(cofactores)
    
    # Inversa = (1/det) * adjunta
    inversa = multiplicar_escalar(adjunta, 1/det)
    
    return inversa

# Ejemplo de uso y verificación
def ejemplo_matrices():
    A = [[2, 3, 1], [1, 4, 2], [3, 1, 5]]
    B = [[1, 2, 0], [2, 1, 3], [1, 0, 2]]
    
    print("Matriz A:")
    for fila in A:
        print(fila)
    
    print("\nMatriz B:")
    for fila in B:
        print(fila)
    
    # Suma
    suma = suma_matrices(A, B)
    print(f"\nA + B:")
    for fila in suma:
        print(fila)
    
    # Multiplicación
    producto = multiplicacion_matrices(A, B)
    print(f"\nA * B:")
    for fila in producto:
        print(fila)
    
    # Determinante
    det_A = determinante_3x3(A)
    print(f"\ndet(A) = {det_A}")
    
    # Inversa
    try:
        inv_A = inversa_3x3(A)
        print(f"\nA^(-1):")
        for fila in inv_A:
            print([round(x, 4) for x in fila])
        
        # Verificación: A * A^(-1) debe ser la matriz identidad
        verificacion = multiplicacion_matrices(A, inv_A)
        print(f"\nVerificación A * A^(-1):")
        for fila in verificacion:
            print([round(x, 4) for x in fila])
            
    except ValueError as e:
        print(f"\nError: {e}")

if __name__ == "__main__":
    ejemplo_matrices()
```

### Solución 1.2: Sistema de Ecuaciones - Gauss-Jordan

```python
def gauss_jordan(A, b):
    """
    Resuelve el sistema Ax = b usando eliminación Gauss-Jordan
    """
    n = len(A)
    
    # Crear matriz aumentada [A|b]
    matriz_aumentada = []
    for i in range(n):
        fila = A[i][:] + [b[i]]  # Copia la fila de A y agrega b[i]
        matriz_aumentada.append(fila)
    
    # Eliminación hacia adelante
    for i in range(n):
        # Encontrar el pivote (elemento no cero más grande en la columna)
        max_fila = i
        for k in range(i + 1, n):
            if abs(matriz_aumentada[k][i]) > abs(matriz_aumentada[max_fila][i]):
                max_fila = k
        
        # Intercambiar filas si es necesario
        if max_fila != i:
            matriz_aumentada[i], matriz_aumentada[max_fila] = matriz_aumentada[max_fila], matriz_aumentada[i]
        
        # Verificar que el pivote no sea cero
        if abs(matriz_aumentada[i][i]) < 1e-10:
            raise ValueError("El sistema no tiene solución única")
        
        # Hacer que el pivote sea 1
        pivote = matriz_aumentada[i][i]
        for j in range(n + 1):
            matriz_aumentada[i][j] /= pivote
        
        # Eliminar elementos debajo del pivote
        for k in range(i + 1, n):
            factor = matriz_aumentada[k][i]
            for j in range(n + 1):
                matriz_aumentada[k][j] -= factor * matriz_aumentada[i][j]
    
    # Eliminación hacia atrás
    for i in range(n - 1, -1, -1):
        for k in range(i):
            factor = matriz_aumentada[k][i]
            for j in range(n + 1):
                matriz_aumentada[k][j] -= factor * matriz_aumentada[i][j]
    
    # Extraer la solución
    x = [matriz_aumentada[i][n] for i in range(n)]
    
    return x

def verificar_solucion(A, b, x):
    """Verifica que Ax = b"""
    n = len(A)
    resultado = []
    
    for i in range(n):
        suma = sum(A[i][j] * x[j] for j in range(n))
        resultado.append(suma)
    
    print("Verificación Ax = b:")
    for i in range(n):
        print(f"Ecuación {i+1}: {resultado[i]:.6f} ≈ {b[i]} (diferencia: {abs(resultado[i] - b[i]):.2e})")

# Ejemplo de uso
def ejemplo_gauss_jordan():
    # Sistema: 2x + 3y + z = 1
    #          x + 4y + 2z = 2  
    #          3x + y + 5z = 3
    A = [[2, 3, 1], [1, 4, 2], [3, 1, 5]]
    b = [1, 2, 3]
    
    print("Sistema de ecuaciones:")
    ecuaciones = ["2x + 3y + z = 1", "x + 4y + 2z = 2", "3x + y + 5z = 3"]
    for eq in ecuaciones:
        print(eq)
    
    solucion = gauss_jordan(A, b)
    print(f"\nSolución: x = {[round(val, 6) for val in solucion]}")
    
    verificar_solucion(A, b, solucion)

if __name__ == "__main__":
    ejemplo_gauss_jordan()
```

---

## 2. Cálculo Diferencial - Soluciones Ejemplo

### Solución 2.1: Derivadas Numéricas

```python
import numpy as np
import matplotlib.pyplot as plt

def derivada_numerica(f, x, h=1e-5):
    """
    Calcula la derivada numérica usando diferencias centrales
    f'(x) ≈ [f(x+h) - f(x-h)] / (2h)
    """
    return (f(x + h) - f(x - h)) / (2 * h)

def segunda_derivada(f, x, h=1e-5):
    """
    Calcula la segunda derivada numérica
    f''(x) ≈ [f(x+h) - 2f(x) + f(x-h)] / h²
    """
    return (f(x + h) - 2*f(x) + f(x - h)) / (h**2)

def encontrar_extremos(f, a, b, num_puntos=1000, tolerancia=1e-3):
    """
    Encuentra máximos y mínimos locales en el intervalo [a, b]
    """
    x_values = np.linspace(a, b, num_puntos)
    extremos = []
    
    for i, x in enumerate(x_values):
        # Evitar los extremos del intervalo
        if i == 0 or i == len(x_values) - 1:
            continue
            
        derivada_1 = derivada_numerica(f, x)
        
        if abs(derivada_1) < tolerancia:  # f'(x) ≈ 0
            derivada_2 = segunda_derivada(f, x)
            
            if derivada_2 > 0.01:
                tipo = "mínimo local"
            elif derivada_2 < -0.01:
                tipo = "máximo local"
            else:
                tipo = "punto de inflexión"
            
            extremos.append((x, f(x), tipo, derivada_1, derivada_2))
    
    return extremos

def ejemplo_extremos():
    """Ejemplo con función biológica: crecimiento con limitaciones"""
    
    def funcion_biologica(t):
        """
        Función que modela crecimiento con múltiples factores limitantes
        Puede representar biomasa en función del tiempo con competencia
        """
        return 100 * t * np.exp(-0.1 * t) * (1 + 0.5 * np.sin(0.3 * t))
    
    # Encontrar extremos
    extremos = encontrar_extremos(funcion_biologica, 0, 50, 5000)
    
    print("Análisis de extremos para función biológica:")
    print("f(t) = 100 * t * exp(-0.1 * t) * (1 + 0.5 * sin(0.3 * t))")
    print("\nExtremos encontrados:")
    
    for x, y, tipo, der1, der2 in extremos:
        print(f"{tipo:20} en t = {x:6.2f}, f(t) = {y:8.2f}")
        print(f"                     f'(t) = {der1:8.2e}, f''(t) = {der2:8.2f}")
    
    # Graficar función y extremos
    t = np.linspace(0, 50, 1000)
    y = [funcion_biologica(ti) for ti in t]
    
    plt.figure(figsize=(12, 8))
    
    # Función principal
    plt.subplot(2, 1, 1)
    plt.plot(t, y, 'b-', linewidth=2, label='Función biológica')
    
    # Marcar extremos
    for x, y_val, tipo, _, _ in extremos:
        if "máximo" in tipo:
            plt.plot(x, y_val, 'ro', markersize=8, label='Máximo' if 'Máximo' not in plt.gca().get_legend_handles_labels()[1] else "")
        elif "mínimo" in tipo:
            plt.plot(x, y_val, 'go', markersize=8, label='Mínimo' if 'Mínimo' not in plt.gca().get_legend_handles_labels()[1] else "")
    
    plt.xlabel('Tiempo (t)')
    plt.ylabel('Biomasa f(t)')
    plt.title('Función Biológica y sus Extremos')
    plt.legend()
    plt.grid(True, alpha=0.3)
    
    # Derivada
    plt.subplot(2, 1, 2)
    y_prima = [derivada_numerica(funcion_biologica, ti) for ti in t]
    plt.plot(t, y_prima, 'r-', linewidth=2, label="f'(t)")
    plt.axhline(y=0, color='k', linestyle='--', alpha=0.5)
    
    # Marcar donde f'(t) = 0
    for x, _, tipo, _, _ in extremos:
        plt.axvline(x, color='gray', linestyle=':', alpha=0.7)
    
    plt.xlabel('Tiempo (t)')
    plt.ylabel("Tasa de cambio f'(t)")
    plt.title('Primera Derivada')
    plt.legend()
    plt.grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.show()

if __name__ == "__main__":
    ejemplo_extremos()
```

---

## 3. Cálculo Integral - Soluciones Ejemplo

### Solución 3.1: Métodos de Integración Numérica

```python
import numpy as np
import random

def metodo_trapecio(f, a, b, n):
    """
    Integración numérica usando el método del trapecio
    """
    h = (b - a) / n
    x = a
    suma = f(a) / 2  # Primer término
    
    # Términos intermedios
    for i in range(1, n):
        x += h
        suma += f(x)
    
    suma += f(b) / 2  # Último término
    
    return h * suma

def metodo_simpson(f, a, b, n):
    """
    Integración usando la regla de Simpson
    n debe ser par
    """
    if n % 2 != 0:
        n += 1  # Asegurar que n sea par
    
    h = (b - a) / n
    x = a
    suma = f(a)  # Primer término
    
    # Términos con coeficientes alternos 4 y 2
    for i in range(1, n):
        x += h
        if i % 2 == 1:  # Índices impares: coeficiente 4
            suma += 4 * f(x)
        else:  # Índices pares: coeficiente 2
            suma += 2 * f(x)
    
    suma += f(b)  # Último término
    
    return (h / 3) * suma

def metodo_monte_carlo(f, a, b, n):
    """
    Integración Monte Carlo
    """
    random.seed(42)  # Para resultados reproducibles
    suma = 0
    
    for _ in range(n):
        x = random.uniform(a, b)
        suma += f(x)
    
    return (b - a) * suma / n

def comparar_precision():
    """Compara la precisión de los métodos con diferentes valores de n"""
    
    def funcion_test(x):
        """Función de prueba: f(x) = x² + sin(x)"""
        return x**2 + np.sin(x)
    
    def integral_exacta_test(a, b):
        """Integral exacta de x² + sin(x)"""
        def antiderivada(x):
            return (x**3)/3 - np.cos(x)
        return antiderivada(b) - antiderivada(a)
    
    a, b = 0, np.pi
    exacta = integral_exacta_test(a, b)
    
    print(f"Integral exacta de x² + sin(x) desde {a} hasta {b:.4f}: {exacta:.8f}")
    print("\nComparación de métodos:")
    print(f"{'n':>6} {'Trapecio':>12} {'Simpson':>12} {'Monte Carlo':>12}")
    print(f"{'':>6} {'Error':>12} {'Error':>12} {'Error':>12}")
    print("-" * 54)
    
    for n in [10, 50, 100, 500, 1000]:
        trap = metodo_trapecio(funcion_test, a, b, n)
        simp = metodo_simpson(funcion_test, a, b, n)
        mc = metodo_monte_carlo(funcion_test, a, b, n)
        
        error_trap = abs(trap - exacta)
        error_simp = abs(simp - exacta)
        error_mc = abs(mc - exacta)
        
        print(f"{n:>6} {error_trap:>12.2e} {error_simp:>12.2e} {error_mc:>12.2e}")

def ejemplo_biomasa_acumulada():
    """
    Ejemplo biológico: cálculo de biomasa acumulada
    """
    
    def tasa_crecimiento_realista(t):
        """
        Modelo más realista de crecimiento de biomasa
        Incluye factores estacionales y limitaciones de recursos
        """
        # Componente logístico base
        logistico = 50 * t * np.exp(-0.05 * t)
        
        # Variación estacional
        estacional = 1 + 0.3 * np.sin(2 * np.pi * t / 365)  # Ciclo anual
        
        # Perturbaciones aleatorias (simplificadas)
        perturbacion = 1 + 0.1 * np.sin(7 * t)  # Variaciones semanales
        
        return logistico * estacional * perturbacion
    
    # Calcular biomasa acumulada en diferentes períodos
    periodos = [30, 90, 180, 365]  # días
    
    print("Cálculo de biomasa acumulada:")
    print("Modelo: crecimiento logístico con variaciones estacionales")
    print(f"{'Período (días)':>15} {'Trapecio':>12} {'Simpson':>12} {'Monte Carlo':>12}")
    print("-" * 63)
    
    for dias in periodos:
        trap = metodo_trapecio(tasa_crecimiento_realista, 0, dias, 1000)
        simp = metodo_simpson(tasa_crecimiento_realista, 0, dias, 1000)
        mc = metodo_monte_carlo(tasa_crecimiento_realista, 0, dias, 10000)
        
        print(f"{dias:>15} {trap:>12.2f} {simp:>12.2f} {mc:>12.2f}")
    
    # Visualización
    t = np.linspace(0, 365, 1000)
    tasa = [tasa_crecimiento_realista(ti) for ti in t]
    
    plt.figure(figsize=(12, 8))
    
    # Tasa de crecimiento
    plt.subplot(2, 1, 1)
    plt.plot(t, tasa, 'b-', linewidth=2)
    plt.xlabel('Tiempo (días)')
    plt.ylabel('Tasa de crecimiento')
    plt.title('Tasa de Crecimiento de Biomasa (con variaciones estacionales)')
    plt.grid(True, alpha=0.3)
    
    # Biomasa acumulada
    plt.subplot(2, 1, 2)
    biomasa_acum = []
    acumulado = 0
    
    for i in range(1, len(t)):
        # Aproximación usando trapecio para cada pequeño intervalo
        dt = t[i] - t[i-1]
        acumulado += 0.5 * (tasa[i] + tasa[i-1]) * dt
        biomasa_acum.append(acumulado)
    
    plt.plot(t[1:], biomasa_acum, 'r-', linewidth=2)
    plt.xlabel('Tiempo (días)')
    plt.ylabel('Biomasa acumulada')
    plt.title('Biomasa Acumulada (Integral de la tasa de crecimiento)')
    plt.grid(True, alpha=0.3)
    
    # Marcar los períodos calculados
    for dias in periodos:
        if dias <= 365:
            idx = int(dias * len(biomasa_acum) / 365)
            if idx < len(biomasa_acum):
                plt.axvline(dias, color='gray', linestyle='--', alpha=0.7)
                plt.text(dias, biomasa_acum[idx], f'{dias}d', 
                        rotation=90, verticalalignment='bottom')
    
    plt.tight_layout()
    plt.show()

if __name__ == "__main__":
    comparar_precision()
    print("\n" + "="*60 + "\n")
    ejemplo_biomasa_acumulada()
```

---

## 4. Consejos para Implementar tus Soluciones

### Debugging y Verificación

```python
def verificar_implementacion():
    """
    Función de ayuda para verificar tus implementaciones
    """
    
    print("=== VERIFICACIÓN DE IMPLEMENTACIONES ===\n")
    
    # Test 1: Matriz identidad
    print("Test 1: Multiplicación por matriz identidad")
    A = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
    I = [[1, 0, 0], [0, 1, 0], [0, 0, 1]]
    
    # Tu función aquí
    resultado = multiplicacion_matrices(A, I)  # Debería ser igual a A
    print(f"A * I = {resultado}")
    print(f"¿Es igual a A? {resultado == A}")
    
    # Test 2: Derivada de x²
    print("\nTest 2: Derivada de f(x) = x²")
    def f_cuadratica(x):
        return x**2
    
    x_test = 3
    derivada_numerica_result = derivada_numerica(f_cuadratica, x_test)
    derivada_analitica = 2 * x_test  # f'(x) = 2x
    
    print(f"f'({x_test}) numérica: {derivada_numerica_result:.6f}")
    print(f"f'({x_test}) analítica: {derivada_analitica}")
    print(f"Error: {abs(derivada_numerica_result - derivada_analitica):.2e}")
    
    # Test 3: Integral de x
    print("\nTest 3: Integral de f(x) = x desde 0 hasta 2")
    def f_lineal(x):
        return x
    
    integral_numerica = metodo_simpson(f_lineal, 0, 2, 100)
    integral_analitica = 2  # ∫x dx = x²/2, evaluada de 0 a 2 = 2
    
    print(f"∫x dx (numérica): {integral_numerica:.6f}")
    print(f"∫x dx (analítica): {integral_analitica}")
    print(f"Error: {abs(integral_numerica - integral_analitica):.2e}")

def consejos_implementacion():
    """
    Consejos prácticos para implementar los ejercicios
    """
    print("\n=== CONSEJOS PARA IMPLEMENTACIÓN ===\n")
    
    print("1. Álgebra Lineal:")
    print("   - Verifica dimensiones antes de operar")
    print("   - Usa matrices pequeñas para debugging")
    print("   - Compara con NumPy para verificar")
    
    print("\n2. Cálculo Diferencial:")
    print("   - Usa h pequeño pero no demasiado (1e-5 a 1e-8)")
    print("   - Diferencias centrales son más precisas")
    print("   - Prueba con funciones de derivada conocida")
    
    print("\n3. Cálculo Integral:")
    print("   - Simpson es generalmente más preciso que trapecio")
    print("   - n par para Simpson, impar para trapecio compuesto")
    print("   - Monte Carlo converge lentamente, usa n grande")
    
    print("\n4. Ecuaciones Diferenciales:")
    print("   - Paso pequeño (h) para estabilidad")
    print("   - RK4 es más preciso que Euler")
    print("   - Verifica conservación de energía cuando aplique")
    
    print("\n5. General:")
    print("   - Documenta tu código con docstrings")
    print("   - Maneja casos especiales (división por cero, etc.)")
    print("   - Grafica resultados para verificar visualmente")

if __name__ == "__main__":
    # Ejecutar verificaciones básicas
    verificar_implementacion()
    consejos_implementacion()
```

---

## 📊 Métricas de Progreso

### Lista de Verificación

```markdown
### Álgebra Lineal
- [ ] suma_matrices() implementada y probada
- [ ] multiplicacion_matrices() implementada y probada  
- [ ] determinante_3x3() implementada y probada
- [ ] inversa_3x3() implementada y probada
- [ ] gauss_jordan() implementada y probada
- [ ] PCA desde cero implementado

### Cálculo Diferencial  
- [ ] derivada_numerica() implementada y probada
- [ ] segunda_derivada() implementada y probada
- [ ] encontrar_extremos() implementada y probada
- [ ] gradiente_descendente() implementado

### Cálculo Integral
- [ ] metodo_trapecio() implementado y probado
- [ ] metodo_simpson() implementado y probado
- [ ] metodo_monte_carlo() implementado y probado
- [ ] area_entre_curvas() implementada

### Ecuaciones Diferenciales
- [ ] metodo_euler() implementado y probado
- [ ] metodo_runge_kutta_4() implementado y probado
- [ ] modelo_sir_epidemiologico() implementado
- [ ] modelo_lotka_volterra() implementado

### Ejercicio Integrado
- [ ] analisis_completo_poblacional() implementado
- [ ] Interpretación biológica de resultados
- [ ] Comparación entre métodos
- [ ] Visualizaciones completas
```

¡Con estas soluciones de ejemplo puedes verificar tu progreso y entender mejor los conceptos! Recuerda que el objetivo es tanto dominar las matemáticas como mejorar tus habilidades de programación. 🚀
