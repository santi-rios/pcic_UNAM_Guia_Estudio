# Ejercicios de Programación - Matemáticas

## 🎯 Objetivo
Practicar conceptos matemáticos mientras desarrollas habilidades de programación en Python, Java y ocasionalmente R (aprovechando tu experiencia).

---

## 1. 🔢 Álgebra Lineal - Ejercicios de Programación

### Ejercicio 1.1: Operaciones Básicas con Matrices (Python)

```python
import numpy as np

def ejercicio_matrices():
    """
    Implementa las operaciones básicas con matrices sin usar numpy
    para entender los conceptos fundamentales
    """
    
    # Datos de prueba
    A = [[2, 3, 1], [1, 4, 2], [3, 1, 5]]
    B = [[1, 2, 0], [2, 1, 3], [1, 0, 2]]
    
    # TODO: Implementar estas funciones
    resultado_suma = suma_matrices(A, B)
    resultado_mult = multiplicacion_matrices(A, B)
    det_A = determinante_3x3(A)
    inv_A = inversa_3x3(A)
    
    print(f"A + B = {resultado_suma}")
    print(f"A * B = {resultado_mult}")
    print(f"det(A) = {det_A}")
    print(f"A^(-1) = {inv_A}")

def suma_matrices(A, B):
    """
    Suma dos matrices 3x3
    Parámetros: A, B (listas de listas)
    Retorna: matriz resultado
    """
    # TU CÓDIGO AQUÍ
    pass

def multiplicacion_matrices(A, B):
    """
    Multiplica dos matrices 3x3
    Recuerda: (A*B)[i][j] = sum(A[i][k] * B[k][j] for k in range(3))
    """
    # TU CÓDIGO AQUÍ
    pass

def determinante_3x3(A):
    """
    Calcula el determinante de una matriz 3x3
    Fórmula: det = a11(a22*a33 - a23*a32) - a12(a21*a33 - a23*a31) + a13(a21*a32 - a22*a31)
    """
    # TU CÓDIGO AQUÍ
    pass

def inversa_3x3(A):
    """
    Calcula la inversa de una matriz 3x3
    Usar: A^(-1) = (1/det(A)) * adj(A)
    """
    # TU CÓDIGO AQUÍ
    pass

# Bonus: Comparar con numpy
def verificar_con_numpy():
    A = np.array([[2, 3, 1], [1, 4, 2], [3, 1, 5]])
    B = np.array([[1, 2, 0], [2, 1, 3], [1, 0, 2]])
    
    print("Verificación con NumPy:")
    print(f"A + B = \n{A + B}")
    print(f"A * B = \n{A @ B}")
    print(f"det(A) = {np.linalg.det(A)}")
    try:
        print(f"A^(-1) = \n{np.linalg.inv(A)}")
    except:
        print("A no es invertible")

if __name__ == "__main__":
    ejercicio_matrices()
    verificar_con_numpy()
```

### Ejercicio 1.2: Sistema de Ecuaciones - Método de Gauss-Jordan (Python)

```python
def gauss_jordan(A, b):
    """
    Resuelve el sistema Ax = b usando eliminación Gauss-Jordan
    
    Parámetros:
    A: matriz de coeficientes (lista de listas)
    b: vector de términos independientes (lista)
    
    Retorna:
    x: vector solución
    """
    n = len(A)
    
    # Crear matriz aumentada [A|b]
    # TU CÓDIGO AQUÍ
    
    # Eliminación hacia adelante
    for i in range(n):
        # Encontrar el pivote (elemento no cero más grande)
        # TU CÓDIGO AQUÍ
        
        # Intercambiar filas si es necesario
        # TU CÓDIGO AQUÍ
        
        # Hacer que el pivote sea 1
        # TU CÓDIGO AQUÍ
        
        # Eliminar elementos debajo del pivote
        # TU CÓDIGO AQUÍ
    
    # Eliminación hacia atrás
    for i in range(n-1, -1, -1):
        # TU CÓDIGO AQUÍ
        pass
    
    # Extraer la solución
    # TU CÓDIGO AQUÍ
    
    return x

# Prueba del sistema
def test_gauss_jordan():
    # Sistema: 2x + 3y + z = 1
    #          x + 4y + 2z = 2  
    #          3x + y + 5z = 3
    A = [[2, 3, 1], [1, 4, 2], [3, 1, 5]]
    b = [1, 2, 3]
    
    solucion = gauss_jordan(A, b)
    print(f"Solución: x = {solucion}")
    
    # Verificar la solución
    verificar_solucion(A, b, solucion)

def verificar_solucion(A, b, x):
    """Verifica que Ax = b"""
    # TU CÓDIGO AQUÍ
    pass
```

### Ejercicio 1.3: PCA desde Cero (Python + Conexión Biológica)

```python
import numpy as np
import matplotlib.pyplot as plt

def pca_desde_cero(datos):
    """
    Implementa PCA paso a paso para entender eigenvalores y eigenvectores
    
    Parámetros:
    datos: matriz donde cada fila es una observación (ej: organismos)
           cada columna es una variable (ej: medidas morfológicas)
    """
    
    # Paso 1: Centrar los datos (restar la media)
    # TU CÓDIGO AQUÍ
    
    # Paso 2: Calcular matriz de covarianza
    # TU CÓDIGO AQUÍ
    
    # Paso 3: Calcular eigenvalores y eigenvectores
    # TU CÓDIGO AQUÍ
    
    # Paso 4: Ordenar por eigenvalores (mayor a menor)
    # TU CÓDIGO AQUÍ
    
    # Paso 5: Proyectar datos originales en nuevos ejes
    # TU CÓDIGO AQUÍ
    
    return datos_transformados, eigenvalores, eigenvectores

def generar_datos_biologicos():
    """
    Genera datos sintéticos que simulan medidas de organismos
    """
    np.random.seed(42)
    n_organismos = 100
    
    # Simular medidas correlacionadas (longitud y peso de organismos)
    longitud = np.random.normal(10, 2, n_organismos)
    peso = 0.8 * longitud + np.random.normal(0, 1, n_organismos)
    ancho = 0.5 * longitud + np.random.normal(0, 0.5, n_organismos)
    
    datos = np.column_stack([longitud, peso, ancho])
    return datos

def visualizar_pca():
    """Visualiza el resultado del PCA"""
    datos = generar_datos_biologicos()
    
    # Aplicar PCA
    datos_pca, eigenvals, eigenvecs = pca_desde_cero(datos)
    
    # Graficar datos originales vs transformados
    fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))
    
    # Datos originales
    ax1.scatter(datos[:, 0], datos[:, 1])
    ax1.set_title('Datos Originales')
    ax1.set_xlabel('Longitud')
    ax1.set_ylabel('Peso')
    
    # Datos transformados (PCA)
    ax2.scatter(datos_pca[:, 0], datos_pca[:, 1])
    ax2.set_title('Datos después de PCA')
    ax2.set_xlabel('Componente Principal 1')
    ax2.set_ylabel('Componente Principal 2')
    
    plt.tight_layout()
    plt.show()
    
    # Mostrar porcentaje de varianza explicada
    varianza_total = np.sum(eigenvals)
    for i, val in enumerate(eigenvals):
        porcentaje = (val / varianza_total) * 100
        print(f"Componente {i+1}: {porcentaje:.2f}% de varianza")
```

---

## 2. 📈 Cálculo Diferencial - Ejercicios de Programación

### Ejercicio 2.1: Calculadora de Derivadas Numéricas (Python)

```python
import numpy as np
import matplotlib.pyplot as plt

def derivada_numerica(f, x, h=1e-5):
    """
    Calcula la derivada numérica usando diferencias centrales
    f'(x) ≈ [f(x+h) - f(x-h)] / (2h)
    """
    # TU CÓDIGO AQUÍ
    pass

def segunda_derivada(f, x, h=1e-5):
    """
    Calcula la segunda derivada numérica
    f''(x) ≈ [f(x+h) - 2f(x) + f(x-h)] / h²
    """
    # TU CÓDIGO AQUÍ
    pass

def encontrar_extremos(f, a, b, num_puntos=1000):
    """
    Encuentra máximos y mínimos locales en el intervalo [a, b]
    Usa la condición f'(x) = 0 y f''(x) para clasificar
    """
    x_values = np.linspace(a, b, num_puntos)
    extremos = []
    
    for x in x_values:
        derivada_1 = derivada_numerica(f, x)
        if abs(derivada_1) < 1e-3:  # f'(x) ≈ 0
            derivada_2 = segunda_derivada(f, x)
            if derivada_2 > 0:
                tipo = "mínimo"
            elif derivada_2 < 0:
                tipo = "máximo"
            else:
                tipo = "punto de inflexión"
            
            extremos.append((x, f(x), tipo))
    
    return extremos

# Funciones de prueba
def funcion_crecimiento_poblacional(t):
    """Modelo logístico: P(t) = K / (1 + e^(-r*t))"""
    K, r = 1000, 0.1
    return K / (1 + np.exp(-r * t))

def funcion_metabolismo(x):
    """Modelo metabólico: M(x) = ax^(3/4)"""
    a = 2.5
    return a * (x ** 0.75)

def test_derivadas():
    """Prueba las funciones de derivadas con modelos biológicos"""
    
    # Test 1: Crecimiento poblacional
    t = 50
    tasa_crecimiento = derivada_numerica(funcion_crecimiento_poblacional, t)
    print(f"Tasa de crecimiento en t={t}: {tasa_crecimiento:.4f} individuos/tiempo")
    
    # Test 2: Extremos de función metabólica
    extremos = encontrar_extremos(lambda x: -funcion_metabolismo(x) + 0.1*x**2, 1, 100)
    print("Extremos encontrados:")
    for x, y, tipo in extremos:
        print(f"  {tipo} en x={x:.2f}, y={y:.2f}")

def graficar_funcion_y_derivada(f, a, b, titulo="Función y su derivada"):
    """Grafica una función y su derivada"""
    x = np.linspace(a, b, 1000)
    y = [f(xi) for xi in x]
    y_prima = [derivada_numerica(f, xi) for xi in x]
    
    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(10, 8))
    
    ax1.plot(x, y, 'b-', label='f(x)')
    ax1.set_title(f'{titulo} - Función original')
    ax1.grid(True)
    ax1.legend()
    
    ax2.plot(x, y_prima, 'r-', label="f'(x)")
    ax2.axhline(y=0, color='k', linestyle='--', alpha=0.3)
    ax2.set_title('Derivada')
    ax2.grid(True)
    ax2.legend()
    
    plt.tight_layout()
    plt.show()
```

### Ejercicio 2.2: Optimización de Parámetros Biológicos (Python)

```python
def gradiente_descendente(f, grad_f, x0, learning_rate=0.01, max_iter=1000, tol=1e-6):
    """
    Implementa gradiente descendente para optimización
    
    Parámetros:
    f: función objetivo
    grad_f: gradiente de f (puede ser numérico)
    x0: punto inicial
    learning_rate: tasa de aprendizaje
    max_iter: máximo número de iteraciones
    tol: tolerancia para convergencia
    """
    x = x0
    historia = [x]
    
    for i in range(max_iter):
        # Calcular gradiente
        grad = grad_f(x)
        
        # Actualizar x
        x_nuevo = x - learning_rate * grad
        
        # Verificar convergencia
        if abs(x_nuevo - x) < tol:
            print(f"Convergencia alcanzada en {i} iteraciones")
            break
            
        x = x_nuevo
        historia.append(x)
    
    return x, historia

def modelo_farmacologico(dosis, a=1.0, b=0.5, c=0.1):
    """
    Modelo de respuesta farmacológica: respuesta = a*dosis / (b + dosis) - c*dosis²
    Encuentra la dosis óptima que maximiza la respuesta
    """
    return a * dosis / (b + dosis) - c * dosis**2

def gradiente_modelo_farmacologico(dosis, a=1.0, b=0.5, c=0.1):
    """Gradiente del modelo farmacológico"""
    # TU CÓDIGO AQUÍ: Calcula la derivada analítica
    pass

def optimizar_dosis():
    """Encuentra la dosis óptima usando gradiente descendente"""
    
    # Función objetivo (negativa para maximizar)
    def objetivo(dosis):
        return -modelo_farmacologico(dosis)
    
    def grad_objetivo(dosis):
        return -gradiente_modelo_farmacologico(dosis)
    
    # Optimizar
    dosis_inicial = 1.0
    dosis_optima, historia = gradiente_descendente(objetivo, grad_objetivo, dosis_inicial)
    
    print(f"Dosis óptima: {dosis_optima:.4f}")
    print(f"Respuesta máxima: {modelo_farmacologico(dosis_optima):.4f}")
    
    # Graficar convergencia
    plt.figure(figsize=(12, 4))
    
    plt.subplot(1, 2, 1)
    plt.plot(historia)
    plt.title('Convergencia de la optimización')
    plt.xlabel('Iteración')
    plt.ylabel('Dosis')
    
    plt.subplot(1, 2, 2)
    dosis_range = np.linspace(0, 10, 1000)
    respuesta = [modelo_farmacologico(d) for d in dosis_range]
    plt.plot(dosis_range, respuesta, 'b-', label='Respuesta')
    plt.axvline(dosis_optima, color='r', linestyle='--', label=f'Óptimo: {dosis_optima:.2f}')
    plt.xlabel('Dosis')
    plt.ylabel('Respuesta')
    plt.legend()
    plt.title('Modelo Farmacológico')
    
    plt.tight_layout()
    plt.show()
```

---

## 3. 🧮 Cálculo Integral - Ejercicios de Programación

### Ejercicio 3.1: Métodos de Integración Numérica (Python)

```python
def metodo_trapecio(f, a, b, n):
    """
    Integración numérica usando el método del trapecio
    ∫[a,b] f(x)dx ≈ (b-a)/n * [f(a)/2 + f(a+h) + f(a+2h) + ... + f(b-h) + f(b)/2]
    """
    # TU CÓDIGO AQUÍ
    pass

def metodo_simpson(f, a, b, n):
    """
    Integración usando la regla de Simpson (n debe ser par)
    ∫[a,b] f(x)dx ≈ (b-a)/(3n) * [f(a) + 4f(a+h) + 2f(a+2h) + 4f(a+3h) + ... + f(b)]
    """
    # TU CÓDIGO AQUÍ
    pass

def metodo_monte_carlo(f, a, b, n):
    """
    Integración Monte Carlo
    ∫[a,b] f(x)dx ≈ (b-a) * promedio(f(x_i)) donde x_i son puntos aleatorios
    """
    import random
    # TU CÓDIGO AQUÍ
    pass

def comparar_metodos():
    """Compara los diferentes métodos de integración"""
    
    def funcion_gaussiana(x):
        return np.exp(-x**2)
    
    def funcion_crecimiento(x):
        """Función de crecimiento exponencial"""
        return 2 * np.exp(0.5 * x)
    
    a, b = 0, 2
    n = 1000
    
    # Integral analítica conocida para comparar
    integral_exacta = 2 * (np.exp(1) - 1)  # Para 2*e^(0.5x) de 0 a 2
    
    print("Comparación de métodos de integración:")
    print(f"Integral exacta: {integral_exacta:.6f}")
    
    trapecio = metodo_trapecio(funcion_crecimiento, a, b, n)
    simpson = metodo_simpson(funcion_crecimiento, a, b, n)
    monte_carlo = metodo_monte_carlo(funcion_crecimiento, a, b, n)
    
    print(f"Método del trapecio: {trapecio:.6f} (error: {abs(trapecio - integral_exacta):.6f})")
    print(f"Método de Simpson: {simpson:.6f} (error: {abs(simpson - integral_exacta):.6f})")
    print(f"Método Monte Carlo: {monte_carlo:.6f} (error: {abs(monte_carlo - integral_exacta):.6f})")

def calcular_biomasa_acumulada():
    """
    Calcula biomasa acumulada usando integración
    Modelo: dB/dt = r * B * (1 - B/K) - h
    donde B = biomasa, r = tasa de crecimiento, K = capacidad de carga, h = cosecha
    """
    
    def tasa_crecimiento_biomasa(t, r=0.1, K=1000, h=50):
        """Simula la tasa de crecimiento de biomasa en el tiempo"""
        B_t = K / (1 + 9 * np.exp(-r * t))  # Solución logística simplificada
        return r * B_t * (1 - B_t/K) - h
    
    # Calcular biomasa acumulada en 50 días
    tiempo_final = 50
    biomasa_acumulada = metodo_simpson(tasa_crecimiento_biomasa, 0, tiempo_final, 1000)
    
    print(f"Biomasa acumulada en {tiempo_final} días: {biomasa_acumulada:.2f} unidades")
    
    # Graficar la función y el área bajo la curva
    t = np.linspace(0, tiempo_final, 1000)
    y = [tasa_crecimiento_biomasa(ti) for ti in t]
    
    plt.figure(figsize=(10, 6))
    plt.plot(t, y, 'b-', linewidth=2, label='Tasa de crecimiento')
    plt.fill_between(t, 0, y, alpha=0.3, color='skyblue', label='Biomasa acumulada')
    plt.axhline(y=0, color='k', linestyle='-', alpha=0.3)
    plt.xlabel('Tiempo (días)')
    plt.ylabel('Tasa de crecimiento de biomasa')
    plt.title('Cálculo de Biomasa Acumulada usando Integración')
    plt.legend()
    plt.grid(True, alpha=0.3)
    plt.show()
```

### Ejercicio 3.2: Área entre Curvas - Modelos de Competencia (Python)

```python
def area_entre_curvas(f1, f2, a, b, n=1000):
    """
    Calcula el área entre dos curvas f1 y f2 en el intervalo [a, b]
    Área = ∫[a,b] |f1(x) - f2(x)| dx
    """
    # TU CÓDIGO AQUÍ
    pass

def modelo_competencia_especies():
    """
    Modela la competencia entre dos especies usando ecuaciones logísticas
    """
    
    def poblacion_especie1(t):
        """Población de la especie 1: más competitiva inicialmente"""
        return 1000 / (1 + 9 * np.exp(-0.2 * t))
    
    def poblacion_especie2(t):
        """Población de la especie 2: crecimiento más lento pero mayor capacidad"""
        return 1500 / (1 + 14 * np.exp(-0.15 * t))
    
    # Encontrar puntos de intersección
    def diferencia(t):
        return poblacion_especie1(t) - poblacion_especie2(t)
    
    # Buscar intersección numéricamente
    tiempo_interseccion = None
    for t in np.linspace(0, 100, 10000):
        if abs(diferencia(t)) < 1:
            tiempo_interseccion = t
            break
    
    print(f"Las poblaciones se igualan en t = {tiempo_interseccion:.1f}")
    
    # Calcular área de diferencia antes y después de la intersección
    if tiempo_interseccion:
        area_antes = area_entre_curvas(poblacion_especie1, poblacion_especie2, 0, tiempo_interseccion)
        area_despues = area_entre_curvas(poblacion_especie1, poblacion_especie2, tiempo_interseccion, 50)
        
        print(f"Área de ventaja especie 1 (antes): {area_antes:.2f}")
        print(f"Área de ventaja especie 2 (después): {area_despues:.2f}")
    
    # Graficar
    t = np.linspace(0, 50, 1000)
    y1 = [poblacion_especie1(ti) for ti in t]
    y2 = [poblacion_especie2(ti) for ti in t]
    
    plt.figure(figsize=(12, 8))
    plt.plot(t, y1, 'b-', linewidth=2, label='Especie 1 (competitiva)')
    plt.plot(t, y2, 'r-', linewidth=2, label='Especie 2 (capacidad mayor)')
    
    if tiempo_interseccion:
        plt.axvline(tiempo_interseccion, color='g', linestyle='--', 
                   label=f'Intersección t={tiempo_interseccion:.1f}')
        
        # Sombrear áreas de ventaja
        t_antes = t[t <= tiempo_interseccion]
        y1_antes = [poblacion_especie1(ti) for ti in t_antes]
        y2_antes = [poblacion_especie2(ti) for ti in t_antes]
        plt.fill_between(t_antes, y1_antes, y2_antes, alpha=0.3, color='blue', 
                        label='Ventaja Especie 1')
        
        t_despues = t[t >= tiempo_interseccion]
        y1_despues = [poblacion_especie1(ti) for ti in t_despues]
        y2_despues = [poblacion_especie2(ti) for ti in t_despues]
        plt.fill_between(t_despues, y1_despues, y2_despues, alpha=0.3, color='red',
                        label='Ventaja Especie 2')
    
    plt.xlabel('Tiempo')
    plt.ylabel('Población')
    plt.title('Competencia entre Especies - Análisis de Áreas')
    plt.legend()
    plt.grid(True, alpha=0.3)
    plt.show()
```

---

## 4. 🔄 Ecuaciones Diferenciales - Ejercicios de Programación

### Ejercicio 4.1: Método de Euler para EDOs (Python)

```python
def metodo_euler(f, y0, t0, tf, h):
    """
    Resuelve y' = f(t, y) con y(t0) = y0 usando el método de Euler
    
    Parámetros:
    f: función que define la EDO (f(t, y))
    y0: condición inicial
    t0: tiempo inicial
    tf: tiempo final
    h: tamaño del paso
    """
    # TU CÓDIGO AQUÍ
    pass

def metodo_runge_kutta_4(f, y0, t0, tf, h):
    """
    Método de Runge-Kutta de 4to orden (más preciso que Euler)
    """
    # TU CÓDIGO AQUÍ
    pass

def modelo_sir_epidemiologico():
    """
    Resuelve el modelo SIR: Susceptibles-Infectados-Recuperados
    dS/dt = -β*S*I/N
    dI/dt = β*S*I/N - γ*I
    dR/dt = γ*I
    """
    
    def sistema_sir(t, y):
        """
        y = [S, I, R] donde S+I+R = N (constante)
        """
        S, I, R = y
        N = 1000  # Población total
        beta = 0.5  # Tasa de transmisión
        gamma = 0.1  # Tasa de recuperación
        
        dS_dt = -beta * S * I / N
        dI_dt = beta * S * I / N - gamma * I
        dR_dt = gamma * I
        
        return [dS_dt, dI_dt, dR_dt]
    
    # Condiciones iniciales
    S0, I0, R0 = 990, 10, 0  # 990 susceptibles, 10 infectados, 0 recuperados
    y0 = [S0, I0, R0]
    
    # Resolver usando Runge-Kutta
    t0, tf, h = 0, 100, 0.1
    t_values, y_values = metodo_runge_kutta_4(sistema_sir, y0, t0, tf, h)
    
    # Extraer soluciones
    S = [y[0] for y in y_values]
    I = [y[1] for y in y_values]
    R = [y[2] for y in y_values]
    
    # Graficar
    plt.figure(figsize=(12, 8))
    plt.plot(t_values, S, 'b-', label='Susceptibles', linewidth=2)
    plt.plot(t_values, I, 'r-', label='Infectados', linewidth=2)
    plt.plot(t_values, R, 'g-', label='Recuperados', linewidth=2)
    
    plt.xlabel('Tiempo (días)')
    plt.ylabel('Número de individuos')
    plt.title('Modelo SIR - Dinámica de Epidemia')
    plt.legend()
    plt.grid(True, alpha=0.3)
    plt.show()
    
    # Encontrar el pico de infectados
    max_infectados = max(I)
    tiempo_pico = t_values[I.index(max_infectados)]
    print(f"Pico de infectados: {max_infectados:.0f} en el día {tiempo_pico:.1f}")

def modelo_lotka_volterra():
    """
    Modelo depredador-presa de Lotka-Volterra
    dx/dt = ax - bxy (presas)
    dy/dt = -cy + dxy (depredadores)
    """
    
    def sistema_lv(t, y):
        x, y_dep = y  # x = presas, y_dep = depredadores
        a, b, c, d = 1.0, 0.1, 1.5, 0.075  # Parámetros del modelo
        
        dx_dt = a * x - b * x * y_dep
        dy_dt = -c * y_dep + d * x * y_dep
        
        return [dx_dt, dy_dt]
    
    # Condiciones iniciales
    x0, y0 = 10, 5  # 10 presas, 5 depredadores
    y_inicial = [x0, y0]
    
    # Resolver
    t0, tf, h = 0, 15, 0.01
    t_values, y_values = metodo_runge_kutta_4(sistema_lv, y_inicial, t0, tf, h)
    
    # Extraer soluciones
    presas = [y[0] for y in y_values]
    depredadores = [y[1] for y in y_values]
    
    # Graficar serie temporal
    plt.figure(figsize=(15, 5))
    
    plt.subplot(1, 3, 1)
    plt.plot(t_values, presas, 'b-', label='Presas', linewidth=2)
    plt.plot(t_values, depredadores, 'r-', label='Depredadores', linewidth=2)
    plt.xlabel('Tiempo')
    plt.ylabel('Población')
    plt.title('Dinámicas Temporales')
    plt.legend()
    plt.grid(True, alpha=0.3)
    
    # Graficar retrato de fase
    plt.subplot(1, 3, 2)
    plt.plot(presas, depredadores, 'purple', linewidth=2)
    plt.plot(presas[0], depredadores[0], 'go', markersize=8, label='Inicio')
    plt.plot(presas[-1], depredadores[-1], 'ro', markersize=8, label='Final')
    plt.xlabel('Presas')
    plt.ylabel('Depredadores')
    plt.title('Retrato de Fase')
    plt.legend()
    plt.grid(True, alpha=0.3)
    
    # Verificar conservación de energía (primera integral)
    plt.subplot(1, 3, 3)
    a, b, c, d = 1.0, 0.1, 1.5, 0.075
    H = [d*x - c*np.log(x) + b*y - a*np.log(y) for x, y in zip(presas, depredadores)]
    plt.plot(t_values, H, 'g-', linewidth=2)
    plt.xlabel('Tiempo')
    plt.ylabel('Hamiltoniano H(x,y)')
    plt.title('Conservación de Energía')
    plt.grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.show()
```

---

## 🎯 Ejercicios Integrados y Desafíos

### Desafío 1: Análisis Completo de Datos Biológicos (Python)

```python
def analisis_completo_poblacional():
    """
    Ejercicio integrado que combina todos los conceptos matemáticos
    para analizar datos de una población biológica
    """
    
    # Generar datos sintéticos de población
    np.random.seed(42)
    tiempo = np.linspace(0, 100, 101)
    
    # Modelo con ruido
    def poblacion_teorica(t):
        return 1000 / (1 + 9 * np.exp(-0.05 * t))
    
    poblacion_observada = [poblacion_teorica(t) + np.random.normal(0, 20) for t in tiempo]
    
    print("=== ANÁLISIS COMPLETO DE POBLACIÓN BIOLÓGICA ===\n")
    
    # 1. ÁLGEBRA LINEAL: Ajuste por mínimos cuadrados
    print("1. AJUSTE LINEAL (Álgebra Lineal)")
    
    # Crear matriz de diseño para modelo polinomial de grado 2
    X = np.column_stack([np.ones(len(tiempo)), tiempo, tiempo**2])
    y = np.array(poblacion_observada)
    
    # Resolver X^T * X * β = X^T * y
    XTX = X.T @ X
    XTy = X.T @ y
    beta = np.linalg.solve(XTX, XTy)
    
    print(f"Coeficientes del ajuste cuadrático: {beta}")
    
    # 2. CÁLCULO DIFERENCIAL: Análisis de crecimiento
    print("\n2. ANÁLISIS DE CRECIMIENTO (Cálculo Diferencial)")
    
    def modelo_ajustado(t):
        return beta[0] + beta[1]*t + beta[2]*t**2
    
    def derivada_modelo(t):
        return beta[1] + 2*beta[2]*t
    
    # Encontrar punto de máximo crecimiento
    t_max_crecimiento = -beta[1] / (2 * beta[2])
    if 0 <= t_max_crecimiento <= 100:
        print(f"Máximo crecimiento en t = {t_max_crecimiento:.2f}")
        print(f"Tasa máxima de crecimiento: {derivada_modelo(t_max_crecimiento):.2f} individuos/tiempo")
    
    # 3. CÁLCULO INTEGRAL: Población acumulada
    print("\n3. POBLACIÓN ACUMULADA (Cálculo Integral)")
    
    poblacion_total = metodo_simpson(modelo_ajustado, 0, 100, 1000)
    print(f"Población acumulada en 100 períodos: {poblacion_total:.2f}")
    
    # 4. EDO: Modelo de crecimiento logístico
    print("\n4. MODELO LOGÍSTICO (Ecuaciones Diferenciales)")
    
    def edo_logistica(t, P):
        r = 0.05  # Tasa de crecimiento estimada
        K = 1000  # Capacidad de carga estimada
        return r * P * (1 - P/K)
    
    # Resolver EDO
    t_edo, P_edo = metodo_runge_kutta_4(edo_logistica, [poblacion_observada[0]], 0, 100, 0.1)
    P_teorica = [P[0] for P in P_edo]
    
    # 5. ESTADÍSTICA: Análisis de bondad de ajuste
    print("\n5. BONDAD DE AJUSTE (Estadística)")
    
    # R² para el ajuste polinomial
    y_pred_poly = [modelo_ajustado(t) for t in tiempo]
    ss_res_poly = sum((obs - pred)**2 for obs, pred in zip(poblacion_observada, y_pred_poly))
    ss_tot = sum((obs - np.mean(poblacion_observada))**2 for obs in poblacion_observada)
    r2_poly = 1 - (ss_res_poly / ss_tot)
    
    # R² para el modelo logístico
    y_pred_logistic = [P_teorica[i] for i in range(0, len(P_teorica), len(P_teorica)//len(tiempo))][:len(tiempo)]
    ss_res_log = sum((obs - pred)**2 for obs, pred in zip(poblacion_observada, y_pred_logistic))
    r2_log = 1 - (ss_res_log / ss_tot)
    
    print(f"R² ajuste polinomial: {r2_poly:.4f}")
    print(f"R² modelo logístico: {r2_log:.4f}")
    
    # Visualización completa
    plt.figure(figsize=(15, 10))
    
    # Datos y ajustes
    plt.subplot(2, 2, 1)
    plt.scatter(tiempo, poblacion_observada, alpha=0.6, label='Datos observados')
    plt.plot(tiempo, y_pred_poly, 'r-', linewidth=2, label='Ajuste polinomial')
    plt.plot(tiempo, y_pred_logistic, 'g-', linewidth=2, label='Modelo logístico')
    plt.xlabel('Tiempo')
    plt.ylabel('Población')
    plt.title('Comparación de Modelos')
    plt.legend()
    plt.grid(True, alpha=0.3)
    
    # Derivada (tasa de crecimiento)
    plt.subplot(2, 2, 2)
    tasas_crecimiento = [derivada_modelo(t) for t in tiempo]
    plt.plot(tiempo, tasas_crecimiento, 'b-', linewidth=2)
    plt.axhline(y=0, color='k', linestyle='--', alpha=0.5)
    plt.xlabel('Tiempo')
    plt.ylabel('Tasa de crecimiento')
    plt.title('Análisis de Derivadas')
    plt.grid(True, alpha=0.3)
    
    # Residuos
    plt.subplot(2, 2, 3)
    residuos_poly = [obs - pred for obs, pred in zip(poblacion_observada, y_pred_poly)]
    residuos_log = [obs - pred for obs, pred in zip(poblacion_observada, y_pred_logistic)]
    plt.scatter(tiempo, residuos_poly, alpha=0.6, label='Residuos polinomial')
    plt.scatter(tiempo, residuos_log, alpha=0.6, label='Residuos logístico')
    plt.axhline(y=0, color='k', linestyle='-', alpha=0.5)
    plt.xlabel('Tiempo')
    plt.ylabel('Residuos')
    plt.title('Análisis de Residuos')
    plt.legend()
    plt.grid(True, alpha=0.3)
    
    # Histograma de residuos
    plt.subplot(2, 2, 4)
    plt.hist(residuos_poly, alpha=0.6, bins=15, label='Residuos polinomial')
    plt.hist(residuos_log, alpha=0.6, bins=15, label='Residuos logístico')
    plt.xlabel('Valor del residuo')
    plt.ylabel('Frecuencia')
    plt.title('Distribución de Residuos')
    plt.legend()
    plt.grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.show()

# Funciones auxiliares que debes implementar
# (Las funciones metodo_simpson, metodo_runge_kutta_4, etc. van aquí)
```

---

## 📝 Instrucciones de Entrega

### Para cada ejercicio:
1. **Implementa todas las funciones marcadas con "TU CÓDIGO AQUÍ"**
2. **Prueba tu código** con los casos de test proporcionados
3. **Documenta tu código** con comentarios explicativos
4. **Analiza los resultados** desde una perspectiva biológica

### Herramientas necesarias:
```bash
pip install numpy matplotlib scipy
```

### Orden recomendado de implementación:
1. Álgebra Lineal (Ejercicios 1.1 - 1.3)
2. Cálculo Diferencial (Ejercicios 2.1 - 2.2)
3. Cálculo Integral (Ejercicios 3.1 - 3.2)
4. Ecuaciones Diferenciales (Ejercicio 4.1)
5. Desafío Integrado

### Criterios de evaluación:
- **Correctitud matemática** (40%)
- **Calidad del código** (30%)
- **Interpretación biológica** (20%)
- **Documentación y presentación** (10%)

¡Estos ejercicios te ayudarán a dominar tanto los conceptos matemáticos como las habilidades de programación necesarias para el PCIC! 🚀
