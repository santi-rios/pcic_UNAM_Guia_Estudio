# 📋 Soluciones de Ejemplo - Algoritmos y Estructuras de Datos

## 🎯 Propósito de este archivo

Este archivo contiene **soluciones parciales** y **ejemplos de implementación** para ayudarte a verificar tu progreso en los ejercicios de algoritmos. Incluye:

- ✅ **Implementaciones de referencia** para comparar con tus soluciones
- 🔧 **Funciones de testing y verificación**
- 📊 **Métricas de rendimiento y debugging**
- 💡 **Consejos de optimización**

---

## 🔍 **SOLUCIÓN EJERCICIO 1: Análisis de Complejidad Temporal**

### Implementación de Búsqueda Lineal

```python
def busqueda_lineal(secuencias, objetivo):
    """
    Implementación de referencia para búsqueda lineal
    Complejidad: O(n)
    """
    for i, secuencia in enumerate(secuencias):
        if secuencia == objetivo:
            return i
    return -1

# Función de testing
def test_busqueda_lineal():
    secuencias = ["ATCG", "GCTA", "TTAA", "CGCG"]
    assert busqueda_lineal(secuencias, "GCTA") == 1
    assert busqueda_lineal(secuencias, "XXXX") == -1
    print("✅ Búsqueda lineal: CORRECTO")
```

### Implementación de Búsqueda Binaria

```python
def busqueda_binaria(secuencias_ordenadas, objetivo):
    """
    Implementación de referencia para búsqueda binaria
    Complejidad: O(log n)
    """
    izquierda, derecha = 0, len(secuencias_ordenadas) - 1
    
    while izquierda <= derecha:
        medio = (izquierda + derecha) // 2
        if secuencias_ordenadas[medio] == objetivo:
            return medio
        elif secuencias_ordenadas[medio] < objetivo:
            izquierda = medio + 1
        else:
            derecha = medio - 1
    
    return -1

# Función de testing
def test_busqueda_binaria():
    secuencias = ["ATCG", "CGCG", "GCTA", "TTAA"]  # Ya ordenadas
    assert busqueda_binaria(secuencias, "GCTA") == 2
    assert busqueda_binaria(secuencias, "XXXX") == -1
    print("✅ Búsqueda binaria: CORRECTO")
```

### Implementación de Hash Table

```python
class HashTableSecuencias:
    def __init__(self, tamaño=1000):
        self.tamaño = tamaño
        self.tabla = [[] for _ in range(tamaño)]
        self.num_elementos = 0
    
    def hash_function(self, secuencia):
        """Función hash usando suma de valores ASCII"""
        hash_value = 0
        for char in secuencia:
            hash_value += ord(char)
        return hash_value % self.tamaño
    
    def insertar(self, secuencia):
        indice = self.hash_function(secuencia)
        bucket = self.tabla[indice]
        
        # Evitar duplicados
        if secuencia not in bucket:
            bucket.append(secuencia)
            self.num_elementos += 1
    
    def buscar(self, secuencia):
        indice = self.hash_function(secuencia)
        bucket = self.tabla[indice]
        return secuencia in bucket

# Función de testing
def test_hash_table():
    ht = HashTableSecuencias(100)
    secuencias = ["ATCG", "GCTA", "TTAA"]
    
    for seq in secuencias:
        ht.insertar(seq)
    
    assert ht.buscar("GCTA") == True
    assert ht.buscar("XXXX") == False
    print("✅ Hash Table: CORRECTO")
```

### Función de Medición de Rendimiento

```python
import time
import matplotlib.pyplot as plt

def medir_tiempo_busqueda(metodo_busqueda, datos, objetivo, nombre_metodo):
    """Mide el tiempo de ejecución de un método de búsqueda"""
    inicio = time.time()
    
    if nombre_metodo == "hash":
        # Para hash table, primero insertar datos
        ht = HashTableSecuencias(len(datos) * 2)
        for seq in datos:
            ht.insertar(seq)
        resultado = ht.buscar(objetivo)
    else:
        resultado = metodo_busqueda(datos, objetivo)
    
    fin = time.time()
    return fin - inicio, resultado

# Ejemplo de uso para comparación
def ejemplo_comparacion_busqueda():
    tamaños = [100, 500, 1000, 2000]
    
    for n in tamaños:
        secuencias = [f"SEQ_{i:04d}" for i in range(n)]
        objetivo = secuencias[n//2]  # Elemento en el medio
        
        # Medir búsqueda lineal
        tiempo_lineal, _ = medir_tiempo_busqueda(busqueda_lineal, secuencias, objetivo, "lineal")
        
        # Medir búsqueda binaria (datos ya ordenados)
        tiempo_binaria, _ = medir_tiempo_busqueda(busqueda_binaria, secuencias, objetivo, "binaria")
        
        print(f"n={n}: Lineal={tiempo_lineal:.6f}s, Binaria={tiempo_binaria:.6f}s")
```

---

## 🏗️ **SOLUCIÓN EJERCICIO 2: Estructuras de Datos**

### Implementación de Pila

```python
class PilaMuestras:
    def __init__(self):
        self.elementos = []
    
    def agregar_muestra(self, muestra_id, tipo_muestra, prioridad):
        muestra = {
            'id': muestra_id,
            'tipo': tipo_muestra,
            'prioridad': prioridad,
            'timestamp': time.time()
        }
        self.elementos.append(muestra)
    
    def procesar_muestra(self):
        if not self.esta_vacia():
            return self.elementos.pop()
        return None
    
    def ver_siguiente(self):
        if not self.esta_vacia():
            return self.elementos[-1]
        return None
    
    def esta_vacia(self):
        return len(self.elementos) == 0
    
    def tamaño(self):
        return len(self.elementos)

# Función de testing
def test_pila_muestras():
    pila = PilaMuestras()
    
    pila.agregar_muestra("M001", "sangre", 1)
    pila.agregar_muestra("M002", "orina", 2)
    
    assert pila.tamaño() == 2
    siguiente = pila.ver_siguiente()
    assert siguiente['id'] == "M002"  # LIFO
    
    procesada = pila.procesar_muestra()
    assert procesada['id'] == "M002"
    assert pila.tamaño() == 1
    
    print("✅ Pila de muestras: CORRECTO")
```

### Implementación de Cola

```python
from collections import deque
import time

class ColaAnalisis:
    def __init__(self):
        self.elementos = deque()
    
    def agregar_para_analisis(self, muestra_id, tiempo_llegada):
        muestra = {
            'id': muestra_id,
            'tiempo_llegada': tiempo_llegada,
            'tiempo_agregado': time.time()
        }
        self.elementos.append(muestra)
    
    def analizar_siguiente(self):
        if self.elementos:
            return self.elementos.popleft()
        return None
    
    def tiempo_espera_promedio(self):
        if not self.elementos:
            return 0
        
        tiempo_actual = time.time()
        tiempos_espera = []
        
        for muestra in self.elementos:
            espera = tiempo_actual - muestra['tiempo_agregado']
            tiempos_espera.append(espera)
        
        return sum(tiempos_espera) / len(tiempos_espera)

# Función de testing
def test_cola_analisis():
    cola = ColaAnalisis()
    
    cola.agregar_para_analisis("M001", time.time())
    time.sleep(0.1)  # Simular espera
    cola.agregar_para_analisis("M002", time.time())
    
    # Primera en entrar, primera en salir (FIFO)
    primera = cola.analizar_siguiente()
    assert primera['id'] == "M001"
    
    print("✅ Cola de análisis: CORRECTO")
```

### Implementación de Lista Enlazada

```python
class NodoPaciente:
    def __init__(self, paciente_id, datos_clinicos):
        self.paciente_id = paciente_id
        self.datos_clinicos = datos_clinicos
        self.siguiente = None

class HistorialPacientes:
    def __init__(self):
        self.cabeza = None
        self.tamaño_lista = 0
    
    def agregar_paciente(self, paciente_id, datos_clinicos):
        nuevo_nodo = NodoPaciente(paciente_id, datos_clinicos)
        nuevo_nodo.siguiente = self.cabeza
        self.cabeza = nuevo_nodo
        self.tamaño_lista += 1
    
    def buscar_paciente(self, paciente_id):
        actual = self.cabeza
        while actual:
            if actual.paciente_id == paciente_id:
                return actual.datos_clinicos
            actual = actual.siguiente
        return None
    
    def eliminar_paciente(self, paciente_id):
        if not self.cabeza:
            return False
        
        # Si es el primer nodo
        if self.cabeza.paciente_id == paciente_id:
            self.cabeza = self.cabeza.siguiente
            self.tamaño_lista -= 1
            return True
        
        # Buscar en el resto de la lista
        actual = self.cabeza
        while actual.siguiente:
            if actual.siguiente.paciente_id == paciente_id:
                actual.siguiente = actual.siguiente.siguiente
                self.tamaño_lista -= 1
                return True
            actual = actual.siguiente
        
        return False
    
    def mostrar_historial(self):
        pacientes = []
        actual = self.cabeza
        while actual:
            pacientes.append({
                'id': actual.paciente_id,
                'datos': actual.datos_clinicos
            })
            actual = actual.siguiente
        return pacientes
    
    def tamaño(self):
        return self.tamaño_lista

# Función de testing
def test_historial_pacientes():
    historial = HistorialPacientes()
    
    historial.agregar_paciente("P001", {"edad": 25, "genero": "M"})
    historial.agregar_paciente("P002", {"edad": 30, "genero": "F"})
    
    assert historial.tamaño() == 2
    
    datos = historial.buscar_paciente("P001")
    assert datos["edad"] == 25
    
    eliminado = historial.eliminar_paciente("P001")
    assert eliminado == True
    assert historial.tamaño() == 1
    
    print("✅ Historial de pacientes: CORRECTO")
```

---

## 🌳 **SOLUCIÓN EJERCICIO 3: Árboles Binarios de Búsqueda**

### Implementación Completa de BST

```python
class NodoTaxonomico:
    def __init__(self, especie):
        self.especie = especie
        self.izquierdo = None
        self.derecho = None

class ArbolTaxonomico:
    def __init__(self):
        self.raiz = None
    
    def insertar_especie(self, especie):
        if self.raiz is None:
            self.raiz = NodoTaxonomico(especie)
        else:
            self._insertar_recursivo(self.raiz, especie)
    
    def _insertar_recursivo(self, nodo, especie):
        if especie.nombre_cientifico < nodo.especie.nombre_cientifico:
            if nodo.izquierdo is None:
                nodo.izquierdo = NodoTaxonomico(especie)
            else:
                self._insertar_recursivo(nodo.izquierdo, especie)
        else:
            if nodo.derecho is None:
                nodo.derecho = NodoTaxonomico(especie)
            else:
                self._insertar_recursivo(nodo.derecho, especie)
    
    def buscar_especie(self, nombre_cientifico):
        return self._buscar_recursivo(self.raiz, nombre_cientifico)
    
    def _buscar_recursivo(self, nodo, nombre_cientifico):
        if nodo is None:
            return None
        
        if nombre_cientifico == nodo.especie.nombre_cientifico:
            return nodo.especie
        elif nombre_cientifico < nodo.especie.nombre_cientifico:
            return self._buscar_recursivo(nodo.izquierdo, nombre_cientifico)
        else:
            return self._buscar_recursivo(nodo.derecho, nombre_cientifico)
    
    def especies_en_peligro(self, nivel_minimo=3):
        especies_amenazadas = []
        self._buscar_amenazadas_recursivo(self.raiz, nivel_minimo, especies_amenazadas)
        return especies_amenazadas
    
    def _buscar_amenazadas_recursivo(self, nodo, nivel_minimo, lista_especies):
        if nodo is not None:
            if nodo.especie.nivel_amenaza >= nivel_minimo:
                lista_especies.append(nodo.especie)
            
            self._buscar_amenazadas_recursivo(nodo.izquierdo, nivel_minimo, lista_especies)
            self._buscar_amenazadas_recursivo(nodo.derecho, nivel_minimo, lista_especies)
    
    def recorrido_inorden(self):
        especies = []
        self._inorden_recursivo(self.raiz, especies)
        return especies
    
    def _inorden_recursivo(self, nodo, lista_especies):
        if nodo is not None:
            self._inorden_recursivo(nodo.izquierdo, lista_especies)
            lista_especies.append(nodo.especie)
            self._inorden_recursivo(nodo.derecho, lista_especies)

# Función de testing
def test_arbol_taxonomico():
    from datetime import datetime
    
    arbol = ArbolTaxonomico()
    
    # Crear especies de prueba
    especies = [
        EspecieBiologica("Panthera leo", "Felidae", "Carnivora", "Mammalia", 4),
        EspecieBiologica("Elephas maximus", "Elephantidae", "Proboscidea", "Mammalia", 5),
        EspecieBiologica("Ara macao", "Psittacidae", "Psittaciformes", "Aves", 2)
    ]
    
    # Insertar especies
    for especie in especies:
        arbol.insertar_especie(especie)
    
    # Test búsqueda
    encontrada = arbol.buscar_especie("Panthera leo")
    assert encontrada is not None
    assert encontrada.familia == "Felidae"
    
    # Test especies en peligro
    amenazadas = arbol.especies_en_peligro(4)
    assert len(amenazadas) == 2  # Panthera leo y Elephas maximus
    
    # Test recorrido ordenado
    ordenadas = arbol.recorrido_inorden()
    nombres = [esp.nombre_cientifico for esp in ordenadas]
    assert nombres == sorted(nombres)  # Debe estar ordenado alfabéticamente
    
    print("✅ Árbol taxonómico: CORRECTO")
```

---

## 🔀 **SOLUCIÓN EJERCICIO 4: Algoritmos de Ordenamiento**

### Implementación de Merge Sort

```python
def merge_sort_genes(genes):
    if len(genes) <= 1:
        return genes.copy(), 0, 0
    
    # Dividir
    medio = len(genes) // 2
    izquierda, comp_izq, int_izq = merge_sort_genes(genes[:medio])
    derecha, comp_der, int_der = merge_sort_genes(genes[medio:])
    
    # Conquistar (merge)
    resultado, comp_merge, int_merge = merge_genes(izquierda, derecha)
    
    # Sumar operaciones
    total_comparaciones = comp_izq + comp_der + comp_merge
    total_intercambios = int_izq + int_der + int_merge
    
    return resultado, total_comparaciones, total_intercambios

def merge_genes(left, right):
    resultado = []
    i = j = 0
    comparaciones = 0
    intercambios = 0
    
    # Merge de las dos mitades ordenadas
    while i < len(left) and j < len(right):
        comparaciones += 1
        if left[i].expresion_level <= right[j].expresion_level:
            resultado.append(left[i])
            i += 1
        else:
            resultado.append(right[j])
            j += 1
        intercambios += 1
    
    # Agregar elementos restantes
    while i < len(left):
        resultado.append(left[i])
        i += 1
        intercambios += 1
    
    while j < len(right):
        resultado.append(right[j])
        j += 1
        intercambios += 1
    
    return resultado, comparaciones, intercambios

# Función de testing
def test_merge_sort():
    genes = [
        GenExpression("GENE_001", 75.5, 0.01),
        GenExpression("GENE_002", 25.3, 0.05),
        GenExpression("GENE_003", 89.1, 0.001)
    ]
    
    genes_ordenados, comp, inter = merge_sort_genes(genes)
    
    # Verificar que está ordenado
    expresiones = [g.expresion_level for g in genes_ordenados]
    assert expresiones == sorted(expresiones)
    
    print(f"✅ Merge Sort: CORRECTO (Comparaciones: {comp}, Intercambios: {inter})")
```

### Implementación de Quick Sort

```python
def quick_sort_genes(genes, low=0, high=None):
    if high is None:
        high = len(genes) - 1
        genes = genes.copy()  # No modificar original
    
    comparaciones = 0
    intercambios = 0
    
    if low < high:
        pi, comp_part, int_part = partition_genes(genes, low, high)
        
        # Recursión en ambas mitades
        _, comp_izq, int_izq = quick_sort_genes(genes, low, pi - 1)
        _, comp_der, int_der = quick_sort_genes(genes, pi + 1, high)
        
        comparaciones = comp_part + comp_izq + comp_der
        intercambios = int_part + int_izq + int_der
    
    return genes, comparaciones, intercambios

def partition_genes(genes, low, high):
    pivot = genes[high].expresion_level
    i = low - 1
    comparaciones = 0
    intercambios = 0
    
    for j in range(low, high):
        comparaciones += 1
        if genes[j].expresion_level <= pivot:
            i += 1
            genes[i], genes[j] = genes[j], genes[i]
            intercambios += 1
    
    genes[i + 1], genes[high] = genes[high], genes[i + 1]
    intercambios += 1
    
    return i + 1, comparaciones, intercambios

# Función de testing
def test_quick_sort():
    genes = [
        GenExpression("GENE_001", 75.5, 0.01),
        GenExpression("GENE_002", 25.3, 0.05),
        GenExpression("GENE_003", 89.1, 0.001)
    ]
    
    genes_ordenados, comp, inter = quick_sort_genes(genes)
    
    # Verificar que está ordenado
    expresiones = [g.expresion_level for g in genes_ordenados]
    assert expresiones == sorted(expresiones)
    
    print(f"✅ Quick Sort: CORRECTO (Comparaciones: {comp}, Intercambios: {inter})")
```

---

## 🕸️ **SOLUCIÓN EJERCICIO 5: Grafos y Redes**

### Implementación Completa de Grafo

```python
from collections import deque, defaultdict

class RedProteinas:
    def __init__(self):
        self.proteinas = {}  # nombre -> objeto Proteina
        self.adyacencias = defaultdict(list)  # nombre -> lista de vecinos
        self.pesos = {}  # (proteina1, proteina2) -> peso de interacción
    
    def agregar_proteina(self, proteina):
        self.proteinas[proteina.nombre] = proteina
        if proteina.nombre not in self.adyacencias:
            self.adyacencias[proteina.nombre] = []
    
    def agregar_interaccion(self, proteina1, proteina2, fuerza=1.0):
        if proteina1 in self.proteinas and proteina2 in self.proteinas:
            # Grafo no dirigido
            self.adyacencias[proteina1].append(proteina2)
            self.adyacencias[proteina2].append(proteina1)
            self.pesos[(proteina1, proteina2)] = fuerza
            self.pesos[(proteina2, proteina1)] = fuerza
    
    def obtener_vecinos(self, nombre_proteina):
        return self.adyacencias.get(nombre_proteina, [])
    
    def bfs_desde_proteina(self, nombre_inicio):
        if nombre_inicio not in self.proteinas:
            return []
        
        visitados = set()
        cola = deque([nombre_inicio])
        visitados.add(nombre_inicio)
        orden_visita = []
        
        while cola:
            actual = cola.popleft()
            orden_visita.append(actual)
            
            for vecino in self.adyacencias[actual]:
                if vecino not in visitados:
                    visitados.add(vecino)
                    cola.append(vecino)
        
        return orden_visita
    
    def encontrar_camino_mas_corto(self, origen, destino):
        if origen not in self.proteinas or destino not in self.proteinas:
            return None
        
        if origen == destino:
            return [origen]
        
        visitados = set()
        cola = deque([(origen, [origen])])
        visitados.add(origen)
        
        while cola:
            actual, camino = cola.popleft()
            
            for vecino in self.adyacencias[actual]:
                if vecino == destino:
                    return camino + [vecino]
                
                if vecino not in visitados:
                    visitados.add(vecino)
                    cola.append((vecino, camino + [vecino]))
        
        return None  # No hay camino
    
    def calcular_centralidad_grado(self):
        centralidades = {}
        for proteina in self.proteinas:
            centralidades[proteina] = len(self.adyacencias[proteina])
        return centralidades

# Función de testing
def test_red_proteinas():
    red = RedProteinas()
    
    # Crear proteínas de prueba
    p53 = Proteina("p53", "factor_transcripcion")
    mdm2 = Proteina("MDM2", "ubiquitin_ligasa")
    atm = Proteina("ATM", "protein_kinasa")
    
    # Agregar a la red
    red.agregar_proteina(p53)
    red.agregar_proteina(mdm2)
    red.agregar_proteina(atm)
    
    # Agregar interacciones
    red.agregar_interaccion("p53", "MDM2", 0.8)
    red.agregar_interaccion("ATM", "p53", 0.9)
    
    # Tests
    vecinos_p53 = red.obtener_vecinos("p53")
    assert "MDM2" in vecinos_p53
    assert "ATM" in vecinos_p53
    
    # Test BFS
    visitados = red.bfs_desde_proteina("ATM")
    assert "ATM" in visitados
    assert "p53" in visitados
    
    # Test camino más corto
    camino = red.encontrar_camino_mas_corto("ATM", "MDM2")
    assert camino == ["ATM", "p53", "MDM2"]
    
    print("✅ Red de proteínas: CORRECTO")
```

---

## ⚡ **Funciones de Testing y Verificación**

### Suite Completa de Tests

```python
def ejecutar_todos_los_tests():
    """Ejecuta todos los tests de verificación"""
    print("=== EJECUTANDO SUITE DE TESTS ===\n")
    
    # Tests de búsqueda
    test_busqueda_lineal()
    test_busqueda_binaria()
    test_hash_table()
    
    # Tests de estructuras de datos
    test_pila_muestras()
    test_cola_analisis()
    test_historial_pacientes()
    
    # Tests de árboles
    test_arbol_taxonomico()
    
    # Tests de ordenamiento
    test_merge_sort()
    test_quick_sort()
    
    # Tests de grafos
    test_red_proteinas()
    
    print("\n🎉 TODOS LOS TESTS PASARON CORRECTAMENTE")

# Ejecutar todos los tests
ejecutar_todos_los_tests()
```

### Función de Benchmark de Rendimiento

```python
import time
import matplotlib.pyplot as plt

def benchmark_completo():
    """Realiza benchmark completo de todos los algoritmos"""
    print("=== BENCHMARK DE RENDIMIENTO ===")
    
    tamaños = [100, 500, 1000, 2000, 5000]
    
    # Benchmark de búsqueda
    tiempos_busqueda = benchmark_busqueda(tamaños)
    
    # Benchmark de ordenamiento
    tiempos_ordenamiento = benchmark_ordenamiento(tamaños)
    
    # Crear gráficas comparativas
    crear_graficas_benchmark(tamaños, tiempos_busqueda, tiempos_ordenamiento)

def benchmark_busqueda(tamaños):
    """Benchmark específico para algoritmos de búsqueda"""
    resultados = {'lineal': [], 'binaria': [], 'hash': []}
    
    for n in tamaños:
        datos = [f"SEQ_{i:04d}" for i in range(n)]
        objetivo = datos[n//2]
        
        # Búsqueda lineal
        inicio = time.time()
        busqueda_lineal(datos, objetivo)
        resultados['lineal'].append(time.time() - inicio)
        
        # Búsqueda binaria
        inicio = time.time()
        busqueda_binaria(datos, objetivo)
        resultados['binaria'].append(time.time() - inicio)
        
        # Hash table
        ht = HashTableSecuencias(n * 2)
        for seq in datos:
            ht.insertar(seq)
        inicio = time.time()
        ht.buscar(objetivo)
        resultados['hash'].append(time.time() - inicio)
    
    return resultados

def crear_graficas_benchmark(tamaños, tiempos_busqueda, tiempos_ordenamiento):
    """Crea gráficas de rendimiento"""
    fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(15, 6))
    
    # Gráfica de búsqueda
    ax1.plot(tamaños, tiempos_busqueda['lineal'], 'r-o', label='Lineal O(n)')
    ax1.plot(tamaños, tiempos_busqueda['binaria'], 'g-s', label='Binaria O(log n)')
    ax1.plot(tamaños, tiempos_busqueda['hash'], 'b-^', label='Hash O(1)')
    ax1.set_xlabel('Tamaño de datos')
    ax1.set_ylabel('Tiempo (segundos)')
    ax1.set_title('Rendimiento: Algoritmos de Búsqueda')
    ax1.legend()
    ax1.grid(True)
    
    # Gráfica de ordenamiento
    for algoritmo, tiempos in tiempos_ordenamiento.items():
        ax2.plot(tamaños, tiempos, '-o', label=algoritmo)
    ax2.set_xlabel('Tamaño de datos')
    ax2.set_ylabel('Tiempo (segundos)')
    ax2.set_title('Rendimiento: Algoritmos de Ordenamiento')
    ax2.legend()
    ax2.grid(True)
    
    plt.tight_layout()
    plt.show()
```

---

## 📊 **Métricas de Evaluación**

### Función de Evaluación Automática

```python
def evaluar_implementacion(tu_funcion, funcion_referencia, datos_prueba):
    """
    Evalúa tu implementación comparándola con la referencia
    """
    print(f"=== EVALUANDO {tu_funcion.__name__} ===")
    
    # Test de corrección
    try:
        resultado_tuyo = tu_funcion(datos_prueba)
        resultado_referencia = funcion_referencia(datos_prueba)
        
        if resultado_tuyo == resultado_referencia:
            print("✅ CORRECCIÓN: PERFECTO")
            puntos_corrección = 100
        else:
            print("❌ CORRECCIÓN: FALLO")
            print(f"   Esperado: {resultado_referencia}")
            print(f"   Obtenido: {resultado_tuyo}")
            puntos_corrección = 0
    except Exception as e:
        print(f"❌ CORRECCIÓN: ERROR - {e}")
        puntos_corrección = 0
    
    # Test de rendimiento
    try:
        import time
        
        # Medir tu implementación
        inicio = time.time()
        tu_funcion(datos_prueba)
        tiempo_tuyo = time.time() - inicio
        
        # Medir implementación de referencia
        inicio = time.time()
        funcion_referencia(datos_prueba)
        tiempo_referencia = time.time() - inicio
        
        ratio_rendimiento = tiempo_referencia / tiempo_tuyo if tiempo_tuyo > 0 else 0
        
        if ratio_rendimiento >= 0.8:
            print("✅ RENDIMIENTO: EXCELENTE")
            puntos_rendimiento = 100
        elif ratio_rendimiento >= 0.5:
            print("⚠️  RENDIMIENTO: ACEPTABLE")
            puntos_rendimiento = 70
        else:
            print("❌ RENDIMIENTO: NECESITA MEJORA")
            puntos_rendimiento = 40
        
        print(f"   Tu tiempo: {tiempo_tuyo:.6f}s")
        print(f"   Tiempo referencia: {tiempo_referencia:.6f}s")
        
    except Exception as e:
        print(f"❌ RENDIMIENTO: ERROR - {e}")
        puntos_rendimiento = 0
    
    # Puntuación final
    puntuacion_final = (puntos_corrección * 0.7) + (puntos_rendimiento * 0.3)
    print(f"📊 PUNTUACIÓN FINAL: {puntuacion_final:.1f}/100")
    
    return puntuacion_final

# Ejemplo de uso
# puntuacion = evaluar_implementacion(tu_busqueda_lineal, busqueda_lineal, datos_test)
```

---

## 💡 **Consejos de Debugging**

### Función de Debug para Estructuras de Datos

```python
def debug_estructura(estructura, operaciones):
    """
    Función de debugging que rastrea operaciones en estructuras de datos
    """
    print(f"=== DEBUG: {type(estructura).__name__} ===")
    
    for i, operacion in enumerate(operaciones):
        print(f"\nPaso {i+1}: {operacion['descripcion']}")
        
        # Ejecutar operación
        if operacion['metodo'] == 'insertar':
            estructura.insertar(operacion['datos'])
        elif operacion['metodo'] == 'buscar':
            resultado = estructura.buscar(operacion['datos'])
            print(f"   Resultado búsqueda: {resultado}")
        elif operacion['metodo'] == 'eliminar':
            resultado = estructura.eliminar(operacion['datos'])
            print(f"   Eliminación exitosa: {resultado}")
        
        # Mostrar estado actual
        print(f"   Estado actual: {estructura.estado_debug()}")

# Ejemplo de operaciones para debug
operaciones_debug = [
    {'metodo': 'insertar', 'datos': 'elemento1', 'descripcion': 'Insertar primer elemento'},
    {'metodo': 'insertar', 'datos': 'elemento2', 'descripcion': 'Insertar segundo elemento'},
    {'metodo': 'buscar', 'datos': 'elemento1', 'descripcion': 'Buscar primer elemento'},
    {'metodo': 'eliminar', 'datos': 'elemento1', 'descripcion': 'Eliminar primer elemento'}
]
```

---

## ✅ **Checklist de Verificación Final**

```python
def verificacion_final():
    """Lista de verificación para completar todos los ejercicios"""
    
    checklist = {
        "Búsqueda Lineal": False,
        "Búsqueda Binaria": False,
        "Hash Table": False,
        "Pila (Stack)": False,
        "Cola (Queue)": False,
        "Lista Enlazada": False,
        "Árbol BST": False,
        "Bubble Sort": False,
        "Merge Sort": False,
        "Quick Sort": False,
        "BFS en Grafo": False,
        "DFS en Grafo": False,
        "Camino más corto": False,
        "Análisis de complejidad": False,
        "Tests unitarios": False
    }
    
    print("=== CHECKLIST DE PROGRESO ===")
    for item, completado in checklist.items():
        status = "✅" if completado else "❌"
        print(f"{status} {item}")
    
    completados = sum(checklist.values())
    total = len(checklist)
    porcentaje = (completados / total) * 100
    
    print(f"\n📊 Progreso: {completados}/{total} ({porcentaje:.1f}%)")
    
    if porcentaje == 100:
        print("🎉 ¡FELICITACIONES! Has completado todos los ejercicios")
    elif porcentaje >= 80:
        print("👍 ¡Excelente progreso! Solo faltan algunos detalles")
    elif porcentaje >= 60:
        print("📈 Buen avance, sigue así")
    else:
        print("💪 ¡Continúa trabajando, vas por buen camino!")

# Ejecutar verificación
verificacion_final()
```

---

## 🚀 **Siguiente Nivel: Optimizaciones Avanzadas**

```python
def optimizaciones_avanzadas():
    """
    Sugerencias para optimizar aún más tus implementaciones
    """
    print("=== OPTIMIZACIONES AVANZADAS ===")
    
    optimizaciones = {
        "Hash Table": [
            "Implementar rehashing dinámico",
            "Usar open addressing en lugar de chaining",
            "Implementar función hash más robusta (como MurmurHash)"
        ],
        "Árboles": [
            "Implementar AVL o Red-Black Trees para auto-balanceo",
            "Agregar operaciones de rango (range queries)",
            "Implementar iteradores para recorridos eficientes"
        ],
        "Grafos": [
            "Implementar algoritmo de Dijkstra para caminos ponderados",
            "Agregar detección de ciclos",
            "Implementar algoritmos de flujo máximo"
        ],
        "Ordenamiento": [
            "Implementar Heap Sort y Radix Sort",
            "Usar insertion sort para arrays pequeños en Quick/Merge Sort",
            "Implementar ordenamiento paralelo"
        ]
    }
    
    for categoria, mejoras in optimizaciones.items():
        print(f"\n🔧 {categoria}:")
        for mejora in mejoras:
            print(f"   • {mejora}")

# Mostrar optimizaciones
optimizaciones_avanzadas()
```

¡Usa estas soluciones de referencia para verificar tu progreso y mejorar tus implementaciones! Recuerda que el objetivo es entender los conceptos, no solo copiar el código.
