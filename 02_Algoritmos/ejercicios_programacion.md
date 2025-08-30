# 💻 Ejercicios de Programación - Algoritmos y Estructuras de Datos

## 🎯 Objetivo
Estos ejercicios combinan conceptos fundamentales de algoritmos y estructuras de datos con programación práctica. Cada ejercicio incluye:
- **Implementación desde cero** de estructuras de datos
- **Análisis de complejidad** temporal y espacial
- **Aplicaciones biológicas** relevantes para tu formación
- **Comparación de rendimiento** entre diferentes enfoques

---

## 📋 Instalación de Dependencias

```bash
pip install matplotlib time random numpy pandas
```

---

## 🔍 **EJERCICIO 1: Análisis de Complejidad Temporal**

### Contexto Biológico
Analiza diferentes métodos para buscar secuencias genéticas en una base de datos de ADN.

```python
import time
import random
import matplotlib.pyplot as plt

# Base de datos simulada de secuencias genéticas
def generar_secuencias_adn(n, longitud=100):
    """Genera n secuencias de ADN aleatorias de longitud especificada"""
    bases = ['A', 'T', 'G', 'C']
    secuencias = []
    for _ in range(n):
        secuencia = ''.join(random.choice(bases) for _ in range(longitud))
        secuencias.append(secuencia)
    return secuencias

# EJERCICIO 1.1: Implementa búsqueda lineal
def busqueda_lineal(secuencias, objetivo):
    """
    Busca una secuencia objetivo en la lista de secuencias
    Complejidad esperada: O(n)
    """
    # TU CÓDIGO AQUÍ
    pass

# EJERCICIO 1.2: Implementa búsqueda binaria (requiere lista ordenada)
def busqueda_binaria(secuencias_ordenadas, objetivo):
    """
    Busca una secuencia objetivo en una lista ordenada
    Complejidad esperada: O(log n)
    """
    # TU CÓDIGO AQUÍ
    pass

# EJERCICIO 1.3: Implementa búsqueda con hash table
class HashTableSecuencias:
    def __init__(self, tamaño=1000):
        """
        Crea una tabla hash para almacenar secuencias
        Complejidad esperada: O(1) para búsqueda
        """
        # TU CÓDIGO AQUÍ
        pass
    
    def hash_function(self, secuencia):
        """Función hash simple para secuencias de ADN"""
        # TU CÓDIGO AQUÍ
        pass
    
    def insertar(self, secuencia):
        """Inserta una secuencia en la tabla hash"""
        # TU CÓDIGO AQUÍ
        pass
    
    def buscar(self, secuencia):
        """Busca una secuencia en la tabla hash"""
        # TU CÓDIGO AQUÍ
        pass

# EJERCICIO 1.4: Compara el rendimiento de los tres métodos
def comparar_metodos_busqueda():
    """
    Compara el tiempo de ejecución de diferentes métodos de búsqueda
    Genera gráficas de rendimiento vs tamaño de datos
    """
    tamaños = [100, 500, 1000, 2000, 5000, 10000]
    tiempos_lineal = []
    tiempos_binaria = []
    tiempos_hash = []
    
    for n in tamaños:
        print(f"Probando con {n} secuencias...")
        
        # TU CÓDIGO AQUÍ
        # 1. Genera secuencias de prueba
        # 2. Mide tiempo de búsqueda lineal
        # 3. Mide tiempo de búsqueda binaria
        # 4. Mide tiempo de búsqueda con hash
        # 5. Guarda los tiempos en las listas correspondientes
        pass
    
    # Crear gráfica comparativa
    plt.figure(figsize=(12, 8))
    plt.plot(tamaños, tiempos_lineal, 'r-o', label='Búsqueda Lineal O(n)')
    plt.plot(tamaños, tiempos_binaria, 'g-s', label='Búsqueda Binaria O(log n)')
    plt.plot(tamaños, tiempos_hash, 'b-^', label='Tabla Hash O(1)')
    plt.xlabel('Número de Secuencias')
    plt.ylabel('Tiempo de Búsqueda (segundos)')
    plt.title('Comparación de Algoritmos de Búsqueda - Secuencias de ADN')
    plt.legend()
    plt.grid(True)
    plt.show()

# Ejecutar comparación
comparar_metodos_busqueda()
```

---

## 🏗️ **EJERCICIO 2: Estructuras de Datos Fundamentales**

### Contexto Biológico
Implementa estructuras de datos para manejar datos de poblaciones celulares y procesamiento de muestras.

```python
from collections import deque
import matplotlib.pyplot as plt

# EJERCICIO 2.1: Implementa una Pila para procesamiento de muestras (LIFO)
class PilaMuestras:
    """
    Simula el procesamiento de muestras biológicas donde la última 
    muestra recibida es la primera en procesarse
    """
    def __init__(self):
        # TU CÓDIGO AQUÍ
        pass
    
    def agregar_muestra(self, muestra_id, tipo_muestra, prioridad):
        """Agrega una nueva muestra a la pila"""
        # TU CÓDIGO AQUÍ
        pass
    
    def procesar_muestra(self):
        """Procesa (elimina) la muestra más reciente"""
        # TU CÓDIGO AQUÍ
        pass
    
    def ver_siguiente(self):
        """Ve la siguiente muestra a procesar sin eliminarla"""
        # TU CÓDIGO AQUÍ
        pass
    
    def esta_vacia(self):
        """Verifica si hay muestras por procesar"""
        # TU CÓDIGO AQUÍ
        pass
    
    def tamaño(self):
        """Retorna el número de muestras pendientes"""
        # TU CÓDIGO AQUÍ
        pass

# EJERCICIO 2.2: Implementa una Cola para análisis secuencial (FIFO)
class ColaAnalisis:
    """
    Simula una cola de análisis donde las muestras se procesan
    en el orden que llegaron
    """
    def __init__(self):
        # TU CÓDIGO AQUÍ
        pass
    
    def agregar_para_analisis(self, muestra_id, tiempo_llegada):
        """Agrega una muestra a la cola de análisis"""
        # TU CÓDIGO AQUÍ
        pass
    
    def analizar_siguiente(self):
        """Analiza (elimina) la muestra más antigua"""
        # TU CÓDIGO AQUÍ
        pass
    
    def tiempo_espera_promedio(self):
        """Calcula el tiempo de espera promedio"""
        # TU CÓDIGO AQUÍ
        pass

# EJERCICIO 2.3: Implementa una Lista Enlazada para historial de pacientes
class NodoPaciente:
    def __init__(self, paciente_id, datos_clinicos):
        # TU CÓDIGO AQUÍ
        pass

class HistorialPacientes:
    """
    Lista enlazada para mantener historial ordenado de pacientes
    """
    def __init__(self):
        # TU CÓDIGO AQUÍ
        pass
    
    def agregar_paciente(self, paciente_id, datos_clinicos):
        """Agrega un nuevo paciente al inicio de la lista"""
        # TU CÓDIGO AQUÍ
        pass
    
    def buscar_paciente(self, paciente_id):
        """Busca un paciente por ID"""
        # TU CÓDIGO AQUÍ
        pass
    
    def eliminar_paciente(self, paciente_id):
        """Elimina un paciente del historial"""
        # TU CÓDIGO AQUÍ
        pass
    
    def mostrar_historial(self):
        """Muestra todos los pacientes en orden"""
        # TU CÓDIGO AQUÍ
        pass
    
    def tamaño(self):
        """Retorna el número de pacientes"""
        # TU CÓDIGO AQUÍ
        pass

# EJERCICIO 2.4: Simula el flujo de trabajo del laboratorio
def simular_laboratorio():
    """
    Simula un día completo en un laboratorio biológico usando
    las estructuras de datos implementadas
    """
    pila_muestras = PilaMuestras()
    cola_analisis = ColaAnalisis()
    historial = HistorialPacientes()
    
    # Simulación de llegada de muestras
    muestras_del_dia = [
        ("M001", "sangre", 1),
        ("M002", "orina", 2),
        ("M003", "saliva", 1),
        ("M004", "sangre", 3),
        ("M005", "tejido", 1)
    ]
    
    # TU CÓDIGO AQUÍ
    # 1. Agrega todas las muestras a la pila
    # 2. Procesa las muestras de la pila y envíalas a la cola
    # 3. Analiza las muestras de la cola y agrega resultados al historial
    # 4. Genera reportes de estadísticas del día
    pass

# Ejecutar simulación
simular_laboratorio()
```

---

## 🌳 **EJERCICIO 3: Árboles Binarios de Búsqueda**

### Contexto Biológico
Implementa un sistema de clasificación taxonómica usando árboles binarios.

```python
import matplotlib.pyplot as plt
import numpy as np

class EspecieBiologica:
    """Representa una especie con datos taxonómicos"""
    def __init__(self, nombre_cientifico, familia, orden, clase, nivel_amenaza=0):
        self.nombre_cientifico = nombre_cientifico
        self.familia = familia
        self.orden = orden
        self.clase = clase
        self.nivel_amenaza = nivel_amenaza  # 0-5, donde 5 es extinción
        
    def __lt__(self, other):
        return self.nombre_cientifico < other.nombre_cientifico
    
    def __str__(self):
        return f"{self.nombre_cientifico} ({self.familia})"

class NodoTaxonomico:
    def __init__(self, especie):
        # TU CÓDIGO AQUÍ
        pass

class ArbolTaxonomico:
    """
    Árbol binario de búsqueda para clasificación taxonómica
    """
    def __init__(self):
        # TU CÓDIGO AQUÍ
        pass
    
    def insertar_especie(self, especie):
        """Inserta una nueva especie en el árbol"""
        # TU CÓDIGO AQUÍ
        pass
    
    def _insertar_recursivo(self, nodo, especie):
        """Función auxiliar recursiva para inserción"""
        # TU CÓDIGO AQUÍ
        pass
    
    def buscar_especie(self, nombre_cientifico):
        """Busca una especie por nombre científico"""
        # TU CÓDIGO AQUÍ
        pass
    
    def _buscar_recursivo(self, nodo, nombre_cientifico):
        """Función auxiliar recursiva para búsqueda"""
        # TU CÓDIGO AQUÍ
        pass
    
    def especies_en_peligro(self, nivel_minimo=3):
        """Retorna lista de especies con nivel de amenaza >= nivel_minimo"""
        especies_amenazadas = []
        # TU CÓDIGO AQUÍ
        return especies_amenazadas
    
    def _buscar_amenazadas_recursivo(self, nodo, nivel_minimo, lista_especies):
        """Función auxiliar para buscar especies amenazadas"""
        # TU CÓDIGO AQUÍ
        pass
    
    def recorrido_inorden(self):
        """Retorna especies ordenadas alfabéticamente"""
        especies = []
        # TU CÓDIGO AQUÍ
        return especies
    
    def _inorden_recursivo(self, nodo, lista_especies):
        """Función auxiliar para recorrido inorden"""
        # TU CÓDIGO AQUÍ
        pass
    
    def especies_por_familia(self, familia):
        """Retorna todas las especies de una familia específica"""
        especies = []
        # TU CÓDIGO AQUÍ
        return especies
    
    def _buscar_por_familia_recursivo(self, nodo, familia, lista_especies):
        """Función auxiliar para buscar por familia"""
        # TU CÓDIGO AQUÍ
        pass
    
    def estadisticas_taxonomicas(self):
        """Genera estadísticas del árbol taxonómico"""
        stats = {
            'total_especies': 0,
            'familias_unicas': set(),
            'ordenes_unicos': set(),
            'clases_unicas': set(),
            'especies_amenazadas': 0,
            'altura_arbol': 0
        }
        # TU CÓDIGO AQUÍ
        return stats

# EJERCICIO 3.1: Crear base de datos taxonómica
def crear_base_datos_taxonomica():
    """Crea una base de datos de especies para pruebas"""
    arbol = ArbolTaxonomico()
    
    especies = [
        EspecieBiologica("Panthera leo", "Felidae", "Carnivora", "Mammalia", 4),
        EspecieBiologica("Elephas maximus", "Elephantidae", "Proboscidea", "Mammalia", 5),
        EspecieBiologica("Pongo pygmaeus", "Hominidae", "Primates", "Mammalia", 5),
        EspecieBiologica("Chelonia mydas", "Cheloniidae", "Testudines", "Reptilia", 4),
        EspecieBiologica("Spheniscus humboldt", "Spheniscidae", "Sphenisciformes", "Aves", 4),
        EspecieBiologica("Ara macao", "Psittacidae", "Psittaciformes", "Aves", 2),
        EspecieBiologica("Dendrobates auratus", "Dendrobatidae", "Anura", "Amphibia", 3),
        EspecieBiologica("Quercus robur", "Fagaceae", "Fagales", "Magnoliopsida", 1),
        EspecieBiologica("Sequoia sempervirens", "Cupressaceae", "Pinales", "Pinopsida", 3),
        EspecieBiologica("Drosophila melanogaster", "Drosophilidae", "Diptera", "Insecta", 0)
    ]
    
    # TU CÓDIGO AQUÍ
    # Inserta todas las especies en el árbol
    
    return arbol

# EJERCICIO 3.2: Análisis de biodiversidad
def analizar_biodiversidad(arbol):
    """Realiza análisis completo de biodiversidad"""
    print("=== ANÁLISIS DE BIODIVERSIDAD ===")
    
    # TU CÓDIGO AQUÍ
    # 1. Muestra todas las especies ordenadas alfabéticamente
    # 2. Identifica especies en peligro de extinción
    # 3. Agrupa especies por familia
    # 4. Genera estadísticas generales
    # 5. Crea visualizaciones (gráficas de barras para familias, niveles de amenaza)
    pass

# Ejecutar análisis
arbol_taxonomico = crear_base_datos_taxonomica()
analizar_biodiversidad(arbol_taxonomico)
```

---

## 🔀 **EJERCICIO 4: Algoritmos de Ordenamiento**

### Contexto Biológico
Implementa y compara algoritmos de ordenamiento para analizar datos de expresión génica.

```python
import random
import time
import matplotlib.pyplot as plt
import numpy as np

class GenExpression:
    """Representa datos de expresión génica"""
    def __init__(self, gen_id, expresion_level, p_value):
        self.gen_id = gen_id
        self.expresion_level = expresion_level
        self.p_value = p_value
    
    def __lt__(self, other):
        return self.expresion_level < other.expresion_level
    
    def __str__(self):
        return f"Gen {self.gen_id}: expr={self.expresion_level:.2f}, p={self.p_value:.4f}"

# EJERCICIO 4.1: Implementa Bubble Sort
def bubble_sort_genes(genes):
    """
    Ordena genes por nivel de expresión usando Bubble Sort
    Complejidad: O(n²)
    """
    genes_copy = genes.copy()
    n = len(genes_copy)
    comparaciones = 0
    intercambios = 0
    
    # TU CÓDIGO AQUÍ
    
    return genes_copy, comparaciones, intercambios

# EJERCICIO 4.2: Implementa Selection Sort
def selection_sort_genes(genes):
    """
    Ordena genes por nivel de expresión usando Selection Sort
    Complejidad: O(n²)
    """
    genes_copy = genes.copy()
    n = len(genes_copy)
    comparaciones = 0
    intercambios = 0
    
    # TU CÓDIGO AQUÍ
    
    return genes_copy, comparaciones, intercambios

# EJERCICIO 4.3: Implementa Merge Sort
def merge_sort_genes(genes):
    """
    Ordena genes por nivel de expresión usando Merge Sort
    Complejidad: O(n log n)
    """
    if len(genes) <= 1:
        return genes, 0, 0
    
    comparaciones = 0
    intercambios = 0
    
    # TU CÓDIGO AQUÍ
    
    return genes, comparaciones, intercambios

def merge_genes(left, right):
    """Función auxiliar para merge sort"""
    # TU CÓDIGO AQUÍ
    pass

# EJERCICIO 4.4: Implementa Quick Sort
def quick_sort_genes(genes, low=0, high=None):
    """
    Ordena genes por nivel de expresión usando Quick Sort
    Complejidad: O(n log n) promedio, O(n²) peor caso
    """
    if high is None:
        high = len(genes) - 1
        genes = genes.copy()
    
    comparaciones = 0
    intercambios = 0
    
    # TU CÓDIGO AQUÍ
    
    return genes, comparaciones, intercambios

def partition_genes(genes, low, high):
    """Función auxiliar para partición en quick sort"""
    # TU CÓDIGO AQUÍ
    pass

# EJERCICIO 4.5: Compara el rendimiento de todos los algoritmos
def comparar_algoritmos_ordenamiento():
    """
    Compara el rendimiento de diferentes algoritmos de ordenamiento
    con datos de expresión génica
    """
    tamaños = [50, 100, 200, 500, 1000, 2000]
    
    # Almacenar tiempos de ejecución
    tiempos_bubble = []
    tiempos_selection = []
    tiempos_merge = []
    tiempos_quick = []
    
    # Almacenar comparaciones e intercambios
    comp_bubble = []
    comp_selection = []
    comp_merge = []
    comp_quick = []
    
    for n in tamaños:
        print(f"Probando con {n} genes...")
        
        # Generar datos de prueba
        genes = []
        for i in range(n):
            expresion = random.uniform(0, 100)
            p_val = random.uniform(0, 1)
            genes.append(GenExpression(f"GENE_{i:04d}", expresion, p_val))
        
        # TU CÓDIGO AQUÍ
        # 1. Mide tiempo y operaciones para cada algoritmo
        # 2. Guarda los resultados en las listas correspondientes
        pass
    
    # Crear visualizaciones
    # TU CÓDIGO AQUÍ
    # 1. Gráfica de tiempo vs tamaño de datos
    # 2. Gráfica de número de comparaciones
    # 3. Gráfica de número de intercambios
    pass

# EJERCICIO 4.6: Ordenamiento especializado para análisis biológico
def analizar_genes_diferenciales(genes, umbral_fold_change=2.0, umbral_p_value=0.05):
    """
    Identifica y ordena genes diferencialmente expresados
    """
    print("=== ANÁLISIS DE EXPRESIÓN DIFERENCIAL ===")
    
    # TU CÓDIGO AQUÍ
    # 1. Filtra genes que cumplan los umbrales
    # 2. Ordena por nivel de expresión (usar el algoritmo más eficiente)
    # 3. Separa genes sobre-expresados y sub-expresados
    # 4. Genera visualizaciones (volcano plot, heatmap)
    # 5. Calcula estadísticas descriptivas
    pass

# Generar datos de prueba y ejecutar análisis
def generar_datos_expresion_genica(n=1000):
    """Genera datos simulados de expresión génica"""
    genes = []
    for i in range(n):
        # Simulación realista de datos de expresión
        if random.random() < 0.1:  # 10% genes diferenciales
            expresion = random.choice([
                random.uniform(50, 100),  # Sobre-expresados
                random.uniform(0, 20)     # Sub-expresados
            ])
            p_val = random.uniform(0, 0.05)  # Significativo
        else:
            expresion = random.uniform(20, 50)  # Expresión normal
            p_val = random.uniform(0.05, 1)     # No significativo
        
        genes.append(GenExpression(f"GENE_{i:04d}", expresion, p_val))
    
    return genes

# Ejecutar comparaciones y análisis
comparar_algoritmos_ordenamiento()
genes_prueba = generar_datos_expresion_genica(500)
analizar_genes_diferenciales(genes_prueba)
```

---

## 🕸️ **EJERCICIO 5: Grafos y Redes Biológicas**

### Contexto Biológico
Implementa algoritmos de grafos para analizar redes de interacción proteína-proteína.

```python
from collections import deque, defaultdict
import matplotlib.pyplot as plt
import networkx as nx  # Para visualización (opcional)
import numpy as np

class Proteina:
    """Representa una proteína en la red de interacciones"""
    def __init__(self, nombre, funcion, expresion=1.0):
        self.nombre = nombre
        self.funcion = funcion
        self.expresion = expresion
    
    def __str__(self):
        return f"{self.nombre} ({self.funcion})"

class RedProteinas:
    """
    Implementa un grafo para representar redes de interacción proteína-proteína
    """
    def __init__(self):
        # TU CÓDIGO AQUÍ
        pass
    
    def agregar_proteina(self, proteina):
        """Agrega una proteína a la red"""
        # TU CÓDIGO AQUÍ
        pass
    
    def agregar_interaccion(self, proteina1, proteina2, fuerza=1.0):
        """Agrega una interacción entre dos proteínas"""
        # TU CÓDIGO AQUÍ
        pass
    
    def obtener_vecinos(self, nombre_proteina):
        """Retorna las proteínas que interactúan con la proteína dada"""
        # TU CÓDIGO AQUÍ
        pass
    
    def bfs_desde_proteina(self, nombre_inicio):
        """
        Recorrido en anchura desde una proteína
        Útil para encontrar rutas de señalización
        """
        visitados = set()
        cola = deque([nombre_inicio])
        visitados.add(nombre_inicio)
        orden_visita = []
        
        # TU CÓDIGO AQUÍ
        
        return orden_visita
    
    def dfs_desde_proteina(self, nombre_inicio, visitados=None):
        """
        Recorrido en profundidad desde una proteína
        Útil para encontrar componentes conectados
        """
        if visitados is None:
            visitados = set()
        
        visitados.add(nombre_inicio)
        orden_visita = [nombre_inicio]
        
        # TU CÓDIGO AQUÍ
        
        return orden_visita
    
    def encontrar_camino_mas_corto(self, origen, destino):
        """
        Encuentra el camino más corto entre dos proteínas
        Usando BFS modificado
        """
        if origen not in self.proteinas or destino not in self.proteinas:
            return None
        
        # TU CÓDIGO AQUÍ
        pass
    
    def detectar_componentes_conectados(self):
        """
        Encuentra todos los componentes conectados en la red
        Útil para identificar módulos funcionales
        """
        visitados = set()
        componentes = []
        
        # TU CÓDIGO AQUÍ
        
        return componentes
    
    def calcular_centralidad_grado(self):
        """
        Calcula la centralidad de grado para cada proteína
        (número de conexiones)
        """
        centralidades = {}
        # TU CÓDIGO AQUÍ
        return centralidades
    
    def proteinas_hub(self, umbral_percentil=90):
        """
        Identifica proteínas hub (altamente conectadas)
        """
        centralidades = self.calcular_centralidad_grado()
        # TU CÓDIGO AQUÍ
        pass
    
    def analizar_modularidad(self):
        """
        Analiza la estructura modular de la red
        """
        componentes = self.detectar_componentes_conectados()
        hubs = self.proteinas_hub()
        
        print("=== ANÁLISIS DE MODULARIDAD ===")
        # TU CÓDIGO AQUÍ
        # 1. Estadísticas de componentes conectados
        # 2. Distribución de grados
        # 3. Identificación de proteínas clave
        pass

# EJERCICIO 5.1: Construir red de interacción proteína-proteína
def construir_red_ppi():
    """Construye una red de ejemplo de interacciones proteína-proteína"""
    red = RedProteinas()
    
    # Definir proteínas de diferentes vías
    proteinas = [
        Proteina("p53", "factor_transcripcion", 0.8),
        Proteina("MDM2", "ubiquitin_ligasa", 1.2),
        Proteina("ATM", "protein_kinasa", 1.0),
        Proteina("BRCA1", "DNA_repair", 0.9),
        Proteina("BRCA2", "DNA_repair", 0.7),
        Proteina("RAD51", "recombinasa", 1.1),
        Proteina("PARP1", "DNA_repair", 1.3),
        Proteina("TP53BP1", "DNA_damage_response", 0.6),
        Proteina("CHK1", "protein_kinasa", 1.0),
        Proteina("CHK2", "protein_kinasa", 0.8),
        Proteina("CDC25A", "fosfatasa", 1.2),
        Proteina("CDK2", "ciclin_kinasa", 1.1),
        Proteina("CCNE1", "ciclina", 0.9),
        Proteina("RB1", "tumor_suppressor", 0.7),
        Proteina("E2F1", "factor_transcripcion", 1.0)
    ]
    
    # TU CÓDIGO AQUÍ
    # 1. Agrega todas las proteínas a la red
    # 2. Define interacciones biológicamente relevantes:
    #    - p53 - MDM2 (regulación negativa)
    #    - ATM - p53 (activación por daño al ADN)
    #    - BRCA1 - BRCA2 (reparación del ADN)
    #    - BRCA1 - RAD51 (recombinación homóloga)
    #    - ATM - CHK2 (checkpoint del ciclo celular)
    #    - CHK1 - CDC25A (checkpoint S)
    #    - CDK2 - CCNE1 (complejo ciclina-CDK)
    #    - RB1 - E2F1 (control del ciclo celular)
    #    - PARP1 - BRCA1 (reparación del ADN)
    #    - TP53BP1 - BRCA1 (respuesta al daño)
    
    return red

# EJERCICIO 5.2: Análisis de rutas de señalización
def analizar_rutas_senalizacion(red):
    """
    Analiza rutas de señalización en la red de proteínas
    """
    print("=== ANÁLISIS DE RUTAS DE SEÑALIZACIÓN ===")
    
    # TU CÓDIGO AQUÍ
    # 1. Encuentra el camino entre ATM y RB1 (ruta de checkpoint)
    # 2. Identifica todas las proteínas alcanzables desde p53
    # 3. Encuentra componentes conectados (módulos funcionales)
    # 4. Identifica proteínas hub (puntos de control críticos)
    # 5. Simula el efecto de "knockout" de una proteína hub
    pass

# EJERCICIO 5.3: Simulación de perturbaciones en la red
def simular_perturbaciones(red):
    """
    Simula el efecto de perturbaciones (mutaciones, knockout) en la red
    """
    print("=== SIMULACIÓN DE PERTURBACIONES ===")
    
    # Estado inicial
    print("Estado inicial de la red:")
    red.analizar_modularidad()
    
    # TU CÓDIGO AQUÍ
    # 1. Simula knockout de p53 (eliminar nodo y sus conexiones)
    # 2. Analiza cómo cambia la conectividad
    # 3. Identifica proteínas que quedan aisladas
    # 4. Calcula métricas de robustez de la red
    # 5. Visualiza los cambios
    pass

# EJERCICIO 5.4: Visualización de la red
def visualizar_red_proteinas(red):
    """
    Crea visualizaciones de la red de proteínas
    """
    # TU CÓDIGO AQUÍ
    # 1. Crea un grafo usando networkx o matplotlib
    # 2. Colorea nodos por función de la proteína
    # 3. Escala el tamaño de nodos por centralidad
    # 4. Muestra la fuerza de las interacciones en los edges
    # 5. Crea layout que muestre la estructura modular
    pass

# Ejecutar análisis completo
red_ppi = construir_red_ppi()
analizar_rutas_senalizacion(red_ppi)
simular_perturbaciones(red_ppi)
visualizar_red_proteinas(red_ppi)
```

---

## 🧬 **EJERCICIO INTEGRADO: Sistema de Análisis Bioinformático**

### Combina todas las estructuras de datos y algoritmos

```python
class SistemaBioinformatico:
    """
    Sistema integrado que combina todas las estructuras de datos
    y algoritmos para análisis bioinformático completo
    """
    def __init__(self):
        # TU CÓDIGO AQUÍ
        # Inicializa:
        # - Tabla hash para secuencias
        # - Árbol taxonómico
        # - Red de interacciones
        # - Cola de análisis
        # - Historial de resultados
        pass
    
    def procesar_muestra_completa(self, muestra_id, secuencias, datos_expresion, interacciones):
        """
        Procesa una muestra biológica completa usando todos los algoritmos
        """
        print(f"=== PROCESANDO MUESTRA {muestra_id} ===")
        
        # TU CÓDIGO AQUÍ
        # 1. Clasifica secuencias usando el árbol taxonómico
        # 2. Analiza expresión génica usando algoritmos de ordenamiento
        # 3. Construye red de interacciones y analiza rutas
        # 4. Integra todos los resultados
        # 5. Genera reporte comprehensivo
        pass
    
    def comparar_muestras(self, muestras_dict):
        """
        Compara múltiples muestras y encuentra patrones
        """
        # TU CÓDIGO AQUÍ
        pass
    
    def generar_reporte_final(self):
        """
        Genera reporte final con todas las métricas y visualizaciones
        """
        # TU CÓDIGO AQUÍ
        pass

# Ejecutar análisis completo
sistema = SistemaBioinformatico()

# Simular datos de múltiples muestras
muestras = {
    "Control_1": {
        "secuencias": generar_secuencias_adn(100),
        "expresion": generar_datos_expresion_genica(200),
        "interacciones": []  # Definir interacciones
    },
    "Tratamiento_1": {
        "secuencias": generar_secuencias_adn(100),
        "expresion": generar_datos_expresion_genica(200),
        "interacciones": []  # Definir interacciones
    }
}

# Procesar todas las muestras
for muestra_id, datos in muestras.items():
    sistema.procesar_muestra_completa(
        muestra_id,
        datos["secuencias"],
        datos["expresion"],
        datos["interacciones"]
    )

# Comparar muestras y generar reporte
sistema.comparar_muestras(muestras)
sistema.generar_reporte_final()
```

---

## ✅ **Lista de Verificación de Progreso**

### Estructuras de Datos Básicas
- [ ] Implementar Pila (Stack) con todas sus operaciones
- [ ] Implementar Cola (Queue) con operaciones FIFO
- [ ] Implementar Lista Enlazada con inserción, búsqueda y eliminación
- [ ] Calcular complejidades temporales correctamente

### Algoritmos de Búsqueda
- [ ] Implementar búsqueda lineal O(n)
- [ ] Implementar búsqueda binaria O(log n)
- [ ] Implementar tabla hash con función hash apropiada
- [ ] Comparar rendimiento empíricamente

### Árboles Binarios
- [ ] Implementar BST con inserción y búsqueda
- [ ] Implementar recorridos (inorden, preorden, postorden)
- [ ] Buscar elementos con criterios específicos
- [ ] Calcular estadísticas del árbol

### Algoritmos de Ordenamiento
- [ ] Implementar Bubble Sort O(n²)
- [ ] Implementar Selection Sort O(n²)
- [ ] Implementar Merge Sort O(n log n)
- [ ] Implementar Quick Sort O(n log n) promedio
- [ ] Comparar rendimiento con datos reales

### Grafos y Redes
- [ ] Implementar representación de grafo (lista de adyacencia)
- [ ] Implementar BFS para encontrar caminos mínimos
- [ ] Implementar DFS para componentes conectados
- [ ] Calcular métricas de centralidad
- [ ] Analizar modularidad de la red

### Análisis de Complejidad
- [ ] Identificar complejidad temporal de cada algoritmo
- [ ] Medir tiempo de ejecución empíricamente
- [ ] Crear gráficas de rendimiento vs tamaño de entrada
- [ ] Justificar elección de algoritmo según el contexto

### Aplicaciones Biológicas
- [ ] Conectar cada algoritmo con un problema biológico real
- [ ] Implementar análisis de datos biológicos completo
- [ ] Generar visualizaciones científicamente relevantes
- [ ] Interpretar resultados en contexto biológico

---

## 🎯 **Métricas de Éxito**

Para cada ejercicio, evalúa tu implementación usando estas métricas:

### Corrección (40%)
- [ ] El algoritmo produce resultados correctos
- [ ] Maneja casos edge apropiadamente
- [ ] No tiene errores de runtime

### Eficiencia (30%)
- [ ] Complejidad temporal cumple con la esperada
- [ ] Uso eficiente de memoria
- [ ] Optimizaciones apropiadas implementadas

### Claridad del Código (20%)
- [ ] Código bien comentado y documentado
- [ ] Nombres de variables descriptivos
- [ ] Estructura lógica y legible

### Aplicación Biológica (10%)
- [ ] Conexión clara con problema biológico real
- [ ] Interpretación correcta de resultados
- [ ] Visualizaciones apropiadas

¡Completa estos ejercicios para dominar los fundamentos de algoritmos y estructuras de datos aplicados a la bioinformática!
