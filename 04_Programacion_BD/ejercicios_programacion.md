# 💻 Ejercicios de Programación - Lenguajes de Programación y Bases de Datos

## 🎯 Objetivo

Estos ejercicios combinan conceptos fundamentales de programación, orientación a objetos y bases de datos con aplicaciones prácticas en bioinformática. Cada ejercicio incluye:

- **Programación modular** con pseudocódigo y implementación
- **Análisis de alcance** de variables y paso de parámetros
- **Programación Orientada a Objetos** completa
- **Implementación en Java** y Python
- **Diseño de bases de datos** relacionales
- **Aplicaciones biológicas** específicas

---

## 📋 Instalación de Dependencias

```bash
# Para Python
pip install pandas sqlite3 matplotlib numpy biopython

# Para Java (opcional - usar IDE como IntelliJ o Eclipse)
# Descargar OpenJDK 11+ desde https://openjdk.java.net/
```

---

## 🔍 **EJERCICIO 1: Pseudocódigo y Análisis de Algoritmos**

### Contexto Biológico
Desarrolla algoritmos para análisis de secuencias genéticas usando pseudocódigo y después impleméntalo en código real.

```python
import time
import random
import matplotlib.pyplot as plt

# EJERCICIO 1.1: Convierte el siguiente pseudocódigo a Python
"""
PSEUDOCÓDIGO: Análisis de frecuencia de nucleótidos

ALGORITMO frecuencia_nucleotidos
VARIABLES
    secuencia: cadena
    nucleotidos: vector[A, T, G, C] de enteros
    i: entero
    nucleotido_actual: caracter
INICIO
    PARA cada nucleotido en [A, T, G, C] HACER
        nucleotidos[nucleotido] ← 0
    FIN PARA
    
    PARA i ← 1 HASTA longitud(secuencia) HACER
        nucleotido_actual ← secuencia[i]
        SI nucleotido_actual EN [A, T, G, C] ENTONCES
            nucleotidos[nucleotido_actual] ← nucleotidos[nucleotido_actual] + 1
        FIN SI
    FIN PARA
    
    RETORNAR nucleotidos
FIN
"""

def frecuencia_nucleotidos(secuencia):
    """
    Implementa el pseudocódigo anterior en Python
    
    Args:
        secuencia (str): Secuencia de ADN
    
    Returns:
        dict: Frecuencia de cada nucleótido
    """
    # TU CÓDIGO AQUÍ
    pass

# EJERCICIO 1.2: Escribe pseudocódigo para encontrar ORFs (Open Reading Frames)
def escribir_pseudocodigo_orfs():
    """
    Escribe en comentarios el pseudocódigo para encontrar ORFs en una secuencia de ADN
    
    Un ORF es una secuencia que:
    1. Comienza con un codón de inicio (ATG)
    2. Termina con un codón de parada (TAA, TAG, TGA)
    3. Su longitud es múltiplo de 3
    """
    
    # TU PSEUDOCÓDIGO AQUÍ (en comentarios)
    """
    ALGORITMO encontrar_orfs
    VARIABLES
        // Define aquí tus variables
    INICIO
        // Escribe aquí tu algoritmo paso a paso
    FIN
    """
    pass

def encontrar_orfs(secuencia_adn):
    """
    Implementa tu pseudocódigo aquí
    
    Args:
        secuencia_adn (str): Secuencia de ADN
    
    Returns:
        list: Lista de ORFs encontrados con sus posiciones
    """
    # TU CÓDIGO AQUÍ
    pass

# EJERCICIO 1.3: Análisis de complejidad temporal
def analizar_complejidad_algoritmos():
    """
    Implementa y analiza la complejidad de diferentes algoritmos de búsqueda en secuencias
    """
    
    def busqueda_lineal_secuencia(secuencias, patron):
        """
        Busca un patrón en una lista de secuencias
        Complejidad esperada: O(n*m) donde n=número de secuencias, m=longitud promedio
        """
        # TU CÓDIGO AQUÍ
        pass
    
    def busqueda_con_indice(secuencias_indexadas, patron):
        """
        Busca usando un índice hash de k-meros
        Complejidad esperada: O(1) para búsqueda + O(k) para verificación
        """
        # TU CÓDIGO AQUÍ
        pass
    
    def crear_indice_kmeros(secuencias, k=6):
        """
        Crea un índice de k-meros para búsqueda rápida
        """
        # TU CÓDIGO AQUÍ
        pass
    
    # Comparar tiempos de ejecución
    tamaños = [100, 500, 1000, 2000, 5000]
    tiempos_lineal = []
    tiempos_indice = []
    
    for n in tamaños:
        # TU CÓDIGO AQUÍ
        # 1. Genera secuencias de prueba
        # 2. Mide tiempo de búsqueda lineal
        # 3. Mide tiempo de búsqueda con índice
        # 4. Guarda los tiempos
        pass
    
    # Crear gráfica de comparación
    plt.figure(figsize=(10, 6))
    plt.plot(tamaños, tiempos_lineal, 'r-o', label='Búsqueda Lineal O(n*m)')
    plt.plot(tamaños, tiempos_indice, 'b-s', label='Búsqueda con Índice O(1)')
    plt.xlabel('Número de Secuencias')
    plt.ylabel('Tiempo (segundos)')
    plt.title('Comparación de Algoritmos de Búsqueda de Secuencias')
    plt.legend()
    plt.grid(True)
    plt.show()

# Ejecutar ejercicios
print("=== EJERCICIO 1: PSEUDOCÓDIGO Y ANÁLISIS ===")
test_secuencia = "ATGCGATCGATCGTAGTAA"
resultado = frecuencia_nucleotidos(test_secuencia)
print(f"Frecuencias: {resultado}")

orfs = encontrar_orfs("ATGAAATTTTAGATGCCCTAA")
print(f"ORFs encontrados: {orfs}")

analizar_complejidad_algoritmos()
```

---

## 🏗️ **EJERCICIO 2: Programación Modular y Alcance de Variables**

### Contexto Biológico
Desarrolla un sistema modular para análisis de datos de secuenciación usando diferentes alcances de variables.

```python
# Variables globales del módulo
CODIGO_GENETICO = {
    'TTT': 'F', 'TTC': 'F', 'TTA': 'L', 'TTG': 'L',
    'TCT': 'S', 'TCC': 'S', 'TCA': 'S', 'TCG': 'S',
    'TAT': 'Y', 'TAC': 'Y', 'TAA': '*', 'TAG': '*',
    'TGT': 'C', 'TGC': 'C', 'TGA': '*', 'TGG': 'W',
    # ... código genético completo
}

contador_secuencias_procesadas = 0
log_operaciones = []

# EJERCICIO 2.1: Módulo de traducción de secuencias
def traducir_adn_a_proteina(secuencia_adn):
    """
    Traduce una secuencia de ADN a proteína
    Demuestra alcance estático y uso de variables globales
    """
    global contador_secuencias_procesadas, log_operaciones
    
    def validar_secuencia(seq):
        """Función anidada - alcance enclosing"""
        nucleotidos_validos = {'A', 'T', 'G', 'C'}
        # TU CÓDIGO AQUÍ
        # Valida que la secuencia solo contenga nucleótidos válidos
        pass
    
    def transcribir_adn_arn(seq_adn):
        """Convierte ADN a ARN (T -> U)"""
        # TU CÓDIGO AQUÍ
        pass
    
    def traducir_arn_proteina(seq_arn):
        """Traduce ARN a secuencia de aminoácidos"""
        # TU CÓDIGO AQUÍ
        # Usa la variable global CODIGO_GENETICO
        pass
    
    # Función principal
    # TU CÓDIGO AQUÍ
    # 1. Validar secuencia
    # 2. Transcribir ADN a ARN
    # 3. Traducir ARN a proteína
    # 4. Actualizar contador global
    # 5. Agregar operación al log
    pass

# EJERCICIO 2.2: Diferentes métodos de paso de parámetros
def demostrar_paso_parametros():
    """
    Demuestra diferentes métodos de paso de parámetros
    """
    
    # Caso 1: Paso por valor (tipos inmutables)
    def modificar_numero(num):
        """Intenta modificar un número"""
        print(f"Dentro de la función, antes: {num}")
        num += 10
        print(f"Dentro de la función, después: {num}")
        return num
    
    # Caso 2: Paso por referencia de objeto (tipos mutables)
    def modificar_lista_secuencias(secuencias):
        """Modifica una lista de secuencias"""
        # TU CÓDIGO AQUÍ
        # Modifica la lista original agregando una secuencia
        pass
    
    def modificar_copia_lista(secuencias):
        """Modifica una copia de la lista"""
        # TU CÓDIGO AQUÍ
        # Crea una copia y modifícala sin afectar la original
        pass
    
    # Caso 3: Uso de parámetros por defecto y *args, **kwargs
    def analizar_secuencia(secuencia, incluir_gc=True, incluir_longitud=True, *opciones, **parametros):
        """
        Análisis flexible de secuencias con múltiples parámetros
        """
        resultado = {'secuencia': secuencia}
        
        # TU CÓDIGO AQUÍ
        # 1. Si incluir_gc es True, calcula contenido GC
        # 2. Si incluir_longitud es True, incluye la longitud
        # 3. Procesa opciones adicionales en *opciones
        # 4. Procesa parámetros nombrados en **parametros
        pass
    
    # Pruebas
    print("=== DEMOSTRACIÓN DE PASO DE PARÁMETROS ===")
    
    # Test paso por valor
    x = 5
    print(f"Antes de la función: {x}")
    resultado = modificar_numero(x)
    print(f"Después de la función: {x}")
    print(f"Valor retornado: {resultado}")
    
    # Test paso por referencia
    mis_secuencias = ["ATCG", "GCTA"]
    print(f"Lista original: {mis_secuencias}")
    modificar_lista_secuencias(mis_secuencias)
    print(f"Lista después de modificación: {mis_secuencias}")
    
    # Test con copia
    lista_copia = modificar_copia_lista(mis_secuencias)
    print(f"Lista original no modificada: {mis_secuencias}")
    print(f"Lista copia modificada: {lista_copia}")

# EJERCICIO 2.3: Análisis de alcance con closures
def crear_analizador_secuencias(tipo_analisis="basico"):
    """
    Factory function que crea diferentes tipos de analizadores
    Demuestra closures y alcance de variables
    """
    
    # Variables del closure
    contador_analisis = 0
    configuracion = {"tipo": tipo_analisis, "precision": 2}
    
    def analizador_interno(secuencia):
        nonlocal contador_analisis
        contador_analisis += 1
        
        if configuracion["tipo"] == "basico":
            # TU CÓDIGO AQUÍ
            # Análisis básico: longitud, contenido GC
            pass
        elif configuracion["tipo"] == "avanzado":
            # TU CÓDIGO AQUÍ
            # Análisis avanzado: incluye complejidad, codones raros, etc.
            pass
        
        return {
            "numero_analisis": contador_analisis,
            "tipo": configuracion["tipo"],
            # ... otros resultados
        }
    
    def obtener_estadisticas():
        return {"total_analisis": contador_analisis, "configuracion": configuracion}
    
    # Retornar el closure
    analizador_interno.estadisticas = obtener_estadisticas
    return analizador_interno

# Pruebas de alcance
analizador_basico = crear_analizador_secuencias("basico")
analizador_avanzado = crear_analizador_secuencias("avanzado")

# TU CÓDIGO AQUÍ
# Prueba ambos analizadores con diferentes secuencias
# Verifica que mantienen estados independientes

# Ejecutar demostraciones
demostrar_paso_parametros()
```

---

## 🧬 **EJERCICIO 3: Programación Orientada a Objetos - Sistema Biológico**

### Contexto Biológico
Implementa un sistema completo de clasificación y análisis de organismos usando POO.

```python
from abc import ABC, abstractmethod
from datetime import datetime
import json

# EJERCICIO 3.1: Diseño de jerarquía de clases biológicas

class Organismo(ABC):
    """
    Clase abstracta base para todos los organismos
    Demuestra abstracción y encapsulamiento
    """
    
    # Variable de clase (compartida por todas las instancias)
    total_organismos = 0
    
    def __init__(self, nombre_cientifico, reino, filo, clase, orden, familia, genero, especie):
        # TU CÓDIGO AQUÍ
        # 1. Inicializa todos los atributos privados
        # 2. Incrementa el contador de organismos
        # 3. Registra la fecha de creación
        pass
    
    # Métodos abstractos (deben implementarse en clases hijas)
    @abstractmethod
    def obtener_tipo_reproduccion(self):
        """Retorna el tipo de reproducción del organismo"""
        pass
    
    @abstractmethod
    def obtener_habitat_principal(self):
        """Retorna el hábitat principal del organismo"""
        pass
    
    @abstractmethod
    def calcular_complejidad_genomica(self):
        """Calcula una métrica de complejidad genómica"""
        pass
    
    # Métodos concretos (heredados por todas las clases hijas)
    def obtener_clasificacion_completa(self):
        """Retorna la clasificación taxonómica completa"""
        # TU CÓDIGO AQUÍ
        pass
    
    def actualizar_informacion(self, **kwargs):
        """Permite actualizar información del organismo"""
        # TU CÓDIGO AQUÍ
        # Actualiza atributos usando kwargs
        pass
    
    # Métodos especiales
    def __str__(self):
        # TU CÓDIGO AQUÍ
        pass
    
    def __eq__(self, other):
        """Compara organismos por nombre científico"""
        # TU CÓDIGO AQUÍ
        pass
    
    def __lt__(self, other):
        """Permite ordenar organismos alfabéticamente"""
        # TU CÓDIGO AQUÍ
        pass
    
    @classmethod
    def obtener_total_organismos(cls):
        """Método de clase para obtener el total de organismos"""
        return cls.total_organismos
    
    @staticmethod
    def validar_nombre_cientifico(nombre):
        """Valida que el nombre científico tenga formato correcto"""
        # TU CÓDIGO AQUÍ
        # Formato: "Género especie" (dos palabras, primera con mayúscula)
        pass

class Bacteria(Organismo):
    """
    Clase para bacterias - demuestra herencia e implementación de métodos abstractos
    """
    
    def __init__(self, nombre_cientifico, reino, filo, clase, orden, familia, genero, especie, 
                 forma, gram_positiva, patogena=False):
        # TU CÓDIGO AQUÍ
        # 1. Llamar al constructor padre
        # 2. Inicializar atributos específicos de bacteria
        pass
    
    def obtener_tipo_reproduccion(self):
        return "Fisión binaria"
    
    def obtener_habitat_principal(self):
        # TU CÓDIGO AQUÍ
        # Retorna hábitat basado en características
        pass
    
    def calcular_complejidad_genomica(self):
        # TU CÓDIGO AQUÍ
        # Cálculo simple basado en características bacterianas
        pass
    
    def es_patogena(self):
        return self._patogena
    
    def obtener_informacion_clinica(self):
        """Información relevante para aplicaciones médicas"""
        # TU CÓDIGO AQUÍ
        pass

class Mamifero(Organismo):
    """
    Clase para mamíferos - herencia con características específicas
    """
    
    def __init__(self, nombre_cientifico, reino, filo, clase, orden, familia, genero, especie,
                 periodo_gestacion, peso_promedio, longevidad_promedio, estado_conservacion="LC"):
        # TU CÓDIGO AQUÍ
        pass
    
    def obtener_tipo_reproduccion(self):
        return "Sexual con gestación interna"
    
    def obtener_habitat_principal(self):
        # TU CÓDIGO AQUÍ
        # Basado en orden taxonómico
        pass
    
    def calcular_complejidad_genomica(self):
        # TU CÓDIGO AQUÍ
        # Basado en longevidad y peso
        pass
    
    def esta_en_peligro(self):
        """Verifica si la especie está en peligro de extinción"""
        # TU CÓDIGO AQUÍ
        # Basado en estado_conservacion (CR, EN, VU = en peligro)
        pass
    
    def calcular_indice_desarrollo(self):
        """Calcula un índice de desarrollo basado en características"""
        # TU CÓDIGO AQUÍ
        pass

class Planta(Organismo):
    """
    Clase para plantas - otra implementación de herencia
    """
    
    def __init__(self, nombre_cientifico, reino, filo, clase, orden, familia, genero, especie,
                 tipo_fotosintesis, altura_maxima, ciclo_vida, produce_flores=True):
        # TU CÓDIGO AQUÍ
        pass
    
    def obtener_tipo_reproduccion(self):
        # TU CÓDIGO AQUÍ
        # Basado en si produce flores
        pass
    
    def obtener_habitat_principal(self):
        # TU CÓDIGO AQUÍ
        pass
    
    def calcular_complejidad_genomica(self):
        # TU CÓDIGO AQUÍ
        pass
    
    def es_comestible(self):
        """Determina si la planta es comestible (simplificado)"""
        # TU CÓDIGO AQUÍ
        pass

# EJERCICIO 3.2: Composición y agregación
class EcosistemaManager:
    """
    Clase que maneja colecciones de organismos
    Demuestra composición y agregación
    """
    
    def __init__(self, nombre_ecosistema, ubicacion_geografica):
        # TU CÓDIGO AQUÍ
        # Inicializa listas de organismos por tipo
        pass
    
    def agregar_organismo(self, organismo):
        """Agrega un organismo al ecosistema apropiado"""
        # TU CÓDIGO AQUÍ
        # Clasifica por tipo y agrega a la lista correspondiente
        pass
    
    def obtener_biodiversidad(self):
        """Calcula métricas de biodiversidad"""
        # TU CÓDIGO AQUÍ
        # 1. Número total de especies
        # 2. Número de especies por reino
        # 3. Índice de Shannon (simplificado)
        pass
    
    def buscar_organismo(self, criterio, valor):
        """Busca organismos por diferentes criterios"""
        # TU CÓDIGO AQUÍ
        # Criterios: nombre, familia, orden, etc.
        pass
    
    def generar_reporte_conservacion(self):
        """Genera reporte de especies en peligro"""
        # TU CÓDIGO AQUÍ
        pass
    
    def simular_interacciones(self):
        """Simula interacciones básicas entre especies"""
        # TU CÓDIGO AQUÍ
        # Predador-presa, competencia, simbiosis simplificada
        pass

# EJERCICIO 3.3: Polimorfismo y sobrecarga
class AnalizadorGenetico:
    """
    Clase que demuestra polimorfismo en análisis de diferentes organismos
    """
    
    def analizar(self, organismo):
        """Método polimórfico que se comporta diferente según el tipo de organismo"""
        # TU CÓDIGO AQUÍ
        # Usa isinstance() para determinar el tipo y aplicar análisis específico
        pass
    
    def comparar_organismos(self, org1, org2):
        """Compara dos organismos"""
        # TU CÓDIGO AQUÍ
        pass
    
    def agrupar_por_similitud(self, lista_organismos, criterio="familia"):
        """Agrupa organismos por similitud taxonómica"""
        # TU CÓDIGO AQUÍ
        pass

# Pruebas del sistema POO
def probar_sistema_biologico():
    """
    Función para probar todo el sistema orientado a objetos
    """
    print("=== PRUEBAS DEL SISTEMA BIOLÓGICO POO ===")
    
    # TU CÓDIGO AQUÍ
    # 1. Crear varios organismos de diferentes clases
    # 2. Probar herencia y polimorfismo
    # 3. Crear ecosistema y agregar organismos
    # 4. Generar reportes y análisis
    # 5. Demostrar encapsulamiento y abstracción
    
    # Ejemplos de organismos para crear:
    # - E. coli (bacteria)
    # - Homo sapiens (mamífero)
    # - Panthera leo (mamífero)
    # - Arabidopsis thaliana (planta)
    # - Quercus robur (planta)
    pass

# Ejecutar pruebas
probar_sistema_biologico()
```

---

## ☕ **EJERCICIO 4: Implementación en Java**

### Contexto Biológico
Traduce el sistema POO de Python a Java, demostrando las diferencias entre lenguajes.

```java
// EJERCICIO 4.1: Sistema de análisis de secuencias en Java

// SecuenciaADN.java
public class SecuenciaADN {
    private String secuencia;
    private String nombreMuestra;
    private static int contadorSecuencias = 0;
    
    // Constructor
    public SecuenciaADN(String secuencia, String nombreMuestra) {
        // TU CÓDIGO AQUÍ
        // 1. Validar y asignar secuencia
        // 2. Asignar nombre de muestra
        // 3. Incrementar contador
    }
    
    // Métodos de análisis
    public double calcularContenidoGC() {
        // TU CÓDIGO AQUÍ
        // Calcula porcentaje de G y C
    }
    
    public String obtenerSecuenciaComplementaria() {
        // TU CÓDIGO AQUÍ
        // A<->T, G<->C
    }
    
    public String traducirAProteina() {
        // TU CÓDIGO AQUÍ
        // Usa mapa de código genético
    }
    
    public boolean esValida() {
        // TU CÓDIGO AQUÍ
        // Verifica que solo contenga A, T, G, C
    }
    
    // Sobrecarga de métodos
    public String buscarPatron(String patron) {
        // TU CÓDIGO AQUÍ
        // Busca patrón simple
    }
    
    public String buscarPatron(String patron, boolean ignorarCaso) {
        // TU CÓDIGO AQUÍ
        // Sobrecarga con parámetro adicional
    }
    
    public String buscarPatron(String patron, int posicionInicio, int posicionFin) {
        // TU CÓDIGO AQUÍ
        // Sobrecarga con rango específico
    }
    
    // Getters y Setters
    public String getSecuencia() { return secuencia; }
    public String getNombreMuestra() { return nombreMuestra; }
    public static int getContadorSecuencias() { return contadorSecuencias; }
    
    // Métodos Object
    @Override
    public String toString() {
        // TU CÓDIGO AQUÍ
    }
    
    @Override
    public boolean equals(Object obj) {
        // TU CÓDIGO AQUÍ
    }
    
    @Override
    public int hashCode() {
        // TU CÓDIGO AQUÍ
    }
}

// EJERCICIO 4.2: Jerarquía de herencia en Java

// Organismo.java (clase abstracta)
public abstract class Organismo {
    protected String nombreCientifico;
    protected String reino;
    protected String filo;
    protected String clase;
    protected String orden;
    protected String familia;
    protected String genero;
    protected String especie;
    
    protected static int totalOrganismos = 0;
    
    // Constructor
    public Organismo(String nombreCientifico, String reino, String filo, 
                    String clase, String orden, String familia, 
                    String genero, String especie) {
        // TU CÓDIGO AQUÍ
    }
    
    // Métodos abstractos
    public abstract String obtenerTipoReproduccion();
    public abstract String obtenerHabitatPrincipal();
    public abstract double calcularComplejidadGenomica();
    
    // Métodos concretos
    public String obtenerClasificacionCompleta() {
        // TU CÓDIGO AQUÍ
    }
    
    public void actualizarInformacion(String campo, String valor) {
        // TU CÓDIGO AQUÍ
        // Usar switch para diferentes campos
    }
    
    // Getters
    public String getNombreCientifico() { return nombreCientifico; }
    // ... otros getters
    
    public static int getTotalOrganismos() { return totalOrganismos; }
}

// Bacteria.java
public class Bacteria extends Organismo {
    private String forma;
    private boolean gramPositiva;
    private boolean patogena;
    
    public Bacteria(String nombreCientifico, String reino, String filo, 
                   String clase, String orden, String familia, 
                   String genero, String especie, String forma, 
                   boolean gramPositiva, boolean patogena) {
        // TU CÓDIGO AQUÍ
        // Llamar super() e inicializar atributos específicos
    }
    
    @Override
    public String obtenerTipoReproduccion() {
        return "Fisión binaria";
    }
    
    @Override
    public String obtenerHabitatPrincipal() {
        // TU CÓDIGO AQUÍ
    }
    
    @Override
    public double calcularComplejidadGenomica() {
        // TU CÓDIGO AQUÍ
    }
    
    // Métodos específicos
    public boolean esPatogena() { return patogena; }
    
    public String obtenerInformacionClinica() {
        // TU CÓDIGO AQUÍ
    }
}

// Mamifero.java
public class Mamifero extends Organismo {
    private int periodoGestacion;
    private double pesoPromedio;
    private int longevidadPromedio;
    private String estadoConservacion;
    
    public Mamifero(String nombreCientifico, String reino, String filo, 
                   String clase, String orden, String familia, 
                   String genero, String especie, int periodoGestacion,
                   double pesoPromedio, int longevidadPromedio, 
                   String estadoConservacion) {
        // TU CÓDIGO AQUÍ
    }
    
    @Override
    public String obtenerTipoReproduccion() {
        return "Sexual con gestación interna";
    }
    
    @Override
    public String obtenerHabitatPrincipal() {
        // TU CÓDIGO AQUÍ
    }
    
    @Override
    public double calcularComplejidadGenomica() {
        // TU CÓDIGO AQUÍ
    }
    
    public boolean estaEnPeligro() {
        // TU CÓDIGO AQUÍ
        // CR, EN, VU = en peligro
    }
}

// EJERCICIO 4.3: Interfaces y polimorfismo

// Analizable.java (interface)
public interface Analizable {
    String realizarAnalisisBasico();
    String realizarAnalisisAvanzado();
    double calcularPuntuacionCalidad();
}

// Comparable interface para ordenamiento
public class OrganismoComparable extends Organismo implements Comparable<OrganismoComparable>, Analizable {
    
    public OrganismoComparable(/* parámetros */) {
        super(/* parámetros */);
    }
    
    @Override
    public int compareTo(OrganismoComparable otro) {
        // TU CÓDIGO AQUÍ
        // Comparar por nombre científico
    }
    
    @Override
    public String realizarAnalisisBasico() {
        // TU CÓDIGO AQUÍ
    }
    
    @Override
    public String realizarAnalisisAvanzado() {
        // TU CÓDIGO AQUÍ
    }
    
    @Override
    public double calcularPuntuacionCalidad() {
        // TU CÓDIGO AQUÍ
    }
    
    // Implementar métodos abstractos
    @Override
    public String obtenerTipoReproduccion() { return "Variable"; }
    @Override
    public String obtenerHabitatPrincipal() { return "Variable"; }
    @Override
    public double calcularComplejidadGenomica() { return 1.0; }
}

// EJERCICIO 4.4: Manejo de excepciones y colecciones

import java.util.*;
import java.io.*;

public class GestorOrganismos {
    private List<Organismo> organismos;
    private Map<String, List<Organismo>> organismosPorReino;
    
    public GestorOrganismos() {
        // TU CÓDIGO AQUÍ
        // Inicializar colecciones
    }
    
    public void agregarOrganismo(Organismo organismo) throws IllegalArgumentException {
        // TU CÓDIGO AQUÍ
        // Validar y agregar organismo
        // Lanzar excepción si no es válido
    }
    
    public List<Organismo> buscarPorReino(String reino) {
        // TU CÓDIGO AQUÍ
    }
    
    public Optional<Organismo> buscarPorNombre(String nombreCientifico) {
        // TU CÓDIGO AQUÍ
        // Usar Optional para manejo de null
    }
    
    public void guardarEnArchivo(String nombreArchivo) throws IOException {
        // TU CÓDIGO AQUÍ
        // Guardar organismos en archivo
        try (PrintWriter writer = new PrintWriter(new FileWriter(nombreArchivo))) {
            // Escribir datos
        }
    }
    
    public void cargarDeArchivo(String nombreArchivo) throws IOException, ClassNotFoundException {
        // TU CÓDIGO AQUÍ
        // Cargar organismos desde archivo
        try (BufferedReader reader = new BufferedReader(new FileReader(nombreArchivo))) {
            // Leer y procesar datos
        }
    }
    
    public Map<String, Integer> obtenerEstadisticasPorReino() {
        // TU CÓDIGO AQUÍ
        // Usar streams para contar por reino
    }
    
    public List<Organismo> filtrarPorCriterio(Predicate<Organismo> criterio) {
        // TU CÓDIGO AQUÍ
        // Usar streams y filtros
    }
}

// EJERCICIO 4.5: Clase principal con menu interactivo
public class SistemaBiologico {
    private static GestorOrganismos gestor = new GestorOrganismos();
    private static Scanner scanner = new Scanner(System.in);
    
    public static void main(String[] args) {
        // TU CÓDIGO AQUÍ
        // Implementar menú interactivo
        
        while (true) {
            mostrarMenu();
            int opcion = scanner.nextInt();
            scanner.nextLine(); // Consumir newline
            
            try {
                switch (opcion) {
                    case 1:
                        agregarOrganismo();
                        break;
                    case 2:
                        buscarOrganismo();
                        break;
                    case 3:
                        mostrarEstadisticas();
                        break;
                    case 4:
                        guardarDatos();
                        break;
                    case 5:
                        cargarDatos();
                        break;
                    case 0:
                        System.out.println("¡Hasta luego!");
                        return;
                    default:
                        System.out.println("Opción no válida");
                }
            } catch (Exception e) {
                System.out.println("Error: " + e.getMessage());
            }
        }
    }
    
    private static void mostrarMenu() {
        // TU CÓDIGO AQUÍ
        // Mostrar opciones del menú
    }
    
    private static void agregarOrganismo() {
        // TU CÓDIGO AQUÍ
        // Solicitar datos y crear organismo
    }
    
    private static void buscarOrganismo() {
        // TU CÓDIGO AQUÍ
        // Implementar búsqueda
    }
    
    private static void mostrarEstadisticas() {
        // TU CÓDIGO AQUÍ
        // Mostrar estadísticas del sistema
    }
    
    private static void guardarDatos() {
        // TU CÓDIGO AQUÍ
        // Guardar en archivo
    }
    
    private static void cargarDatos() {
        // TU CÓDIGO AQUÍ
        // Cargar desde archivo
    }
}
```

---

## 🗄️ **EJERCICIO 5: Diseño y Gestión de Bases de Datos**

### Contexto Biológico
Diseña e implementa una base de datos completa para un laboratorio de investigación biológica.

```sql
-- EJERCICIO 5.1: Diseño de esquema de base de datos

-- Crear base de datos
CREATE DATABASE laboratorio_biologia;
USE laboratorio_biologia;

-- TU CÓDIGO AQUÍ: Define las siguientes tablas

-- Tabla de especies
CREATE TABLE especies (
    -- Define la estructura de la tabla
    -- Incluye: id, nombre_cientifico, reino, filo, clase, orden, familia, genero, especie
    -- estado_conservacion, fecha_descubrimiento, descripcion
);

-- Tabla de muestras
CREATE TABLE muestras (
    -- Define la estructura
    -- Incluye: id, codigo_muestra, especie_id (FK), tipo_muestra, ubicacion_recoleccion
    -- fecha_recoleccion, investigador_responsable, estado_procesamiento
);

-- Tabla de secuencias genéticas
CREATE TABLE secuencias_geneticas (
    -- Define la estructura
    -- Incluye: id, muestra_id (FK), tipo_secuencia (ADN/ARN/Proteína), secuencia
    -- longitud, calidad, fecha_secuenciacion, equipo_utilizado
);

-- Tabla de experimentos
CREATE TABLE experimentos (
    -- Define la estructura
    -- Incluye: id, titulo, descripcion, fecha_inicio, fecha_fin, estado
    -- investigador_principal, presupuesto, resultados
);

-- Tabla de análisis (relación muchos a muchos entre muestras y experimentos)
CREATE TABLE analisis (
    -- Define la estructura
    -- Incluye: id, muestra_id (FK), experimento_id (FK), fecha_analisis
    -- metodologia, resultados, observaciones
);

-- Tabla de investigadores
CREATE TABLE investigadores (
    -- Define la estructura
    -- Incluye: id, nombre, apellido, email, especialidad, institucion
    -- fecha_ingreso, activo
);

-- EJERCICIO 5.2: Inserción de datos de prueba
-- Insertar especies
INSERT INTO especies VALUES
-- TU CÓDIGO AQUÍ
-- Inserta al menos 10 especies diferentes de varios reinos

-- Insertar investigadores
INSERT INTO investigadores VALUES
-- TU CÓDIGO AQUÍ
-- Inserta al menos 5 investigadores

-- Insertar muestras
INSERT INTO muestras VALUES
-- TU CÓDIGO AQUÍ
-- Inserta al menos 20 muestras de diferentes especies

-- Insertar experimentos
INSERT INTO experimentos VALUES
-- TU CÓDIGO AQUÍ
-- Inserta al menos 8 experimentos diferentes

-- Insertar secuencias genéticas
INSERT INTO secuencias_geneticas VALUES
-- TU CÓDIGO AQUÍ
-- Inserta secuencias para varias muestras

-- EJERCICIO 5.3: Consultas básicas y avanzadas

-- Consulta 1: Listar todas las especies en peligro de extinción
-- TU CÓDIGO AQUÍ

-- Consulta 2: Encontrar todas las muestras recolectadas en el último año
-- TU CÓDIGO AQUÍ

-- Consulta 3: Contar el número de secuencias por tipo
-- TU CÓDIGO AQUÍ

-- Consulta 4: Listar investigadores con más de 5 experimentos
-- TU CÓDIGO AQUÍ

-- Consulta 5: Especies con mayor número de muestras recolectadas
-- TU CÓDIGO AQUÍ

-- Consulta 6: Promedio de longitud de secuencias por especie
-- TU CÓDIGO AQUÍ

-- Consulta 7: Experimentos activos con presupuesto mayor a $10,000
-- TU CÓDIGO AQUÍ

-- EJERCICIO 5.4: Consultas complejas con JOINs

-- Consulta compleja 1: Información completa de muestras con sus especies y análisis
SELECT 
    m.codigo_muestra,
    e.nombre_cientifico,
    e.reino,
    COUNT(a.id) as numero_analisis,
    i.nombre + ' ' + i.apellido as investigador
FROM muestras m
-- TU CÓDIGO AQUÍ: Completa el JOIN

-- Consulta compleja 2: Estadísticas por investigador
-- TU CÓDIGO AQUÍ
-- Incluye: nombre del investigador, número de experimentos, número de muestras analizadas,
-- presupuesto total manejado

-- Consulta compleja 3: Análisis de biodiversidad por ubicación
-- TU CÓDIGO AQUÍ
-- Agrupa por ubicación de recolección y cuenta especies únicas

-- EJERCICIO 5.5: Vistas y procedimientos almacenados

-- Vista para resumen de especies
CREATE VIEW resumen_especies AS
-- TU CÓDIGO AQUÍ
-- Incluye nombre científico, reino, número de muestras, número de secuencias

-- Procedimiento para agregar nueva muestra
DELIMITER //
CREATE PROCEDURE AgregarMuestra(
    IN p_codigo VARCHAR(50),
    IN p_especie_id INT,
    IN p_tipo VARCHAR(100),
    IN p_ubicacion VARCHAR(200),
    IN p_investigador_id INT
)
BEGIN
    -- TU CÓDIGO AQUÍ
    -- Validar datos y insertar nueva muestra
    -- Manejar errores apropiadamente
END //
DELIMITER ;

-- Función para calcular diversidad por ubicación
DELIMITER //
CREATE FUNCTION CalcularDiversidad(ubicacion VARCHAR(200))
RETURNS DECIMAL(5,2)
READS SQL DATA
DETERMINISTIC
BEGIN
    -- TU CÓDIGO AQUÍ
    -- Calcula índice de diversidad de Shannon simplificado
    DECLARE diversidad DECIMAL(5,2);
    -- Implementar cálculo
    RETURN diversidad;
END //
DELIMITER ;

-- EJERCICIO 5.6: Optimización y índices

-- Crear índices para optimizar consultas frecuentes
-- TU CÓDIGO AQUÍ
-- Crear índices en:
-- - especies.nombre_cientifico
-- - muestras.fecha_recoleccion
-- - secuencias_geneticas.tipo_secuencia
-- - experimentos.fecha_inicio

-- Analizar planes de ejecución
EXPLAIN SELECT /* tu consulta */;

-- EJERCICIO 5.7: Triggers para auditoría

-- Trigger para auditar cambios en experimentos
CREATE TABLE auditoria_experimentos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    experimento_id INT,
    accion VARCHAR(10),
    usuario VARCHAR(100),
    fecha_cambio TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    valores_anteriores TEXT,
    valores_nuevos TEXT
);

DELIMITER //
CREATE TRIGGER audit_experimentos_update
    AFTER UPDATE ON experimentos
    FOR EACH ROW
BEGIN
    -- TU CÓDIGO AQUÍ
    -- Registrar cambios en la tabla de auditoría
END //
DELIMITER ;
```

### Implementación en Python con SQLite

```python
import sqlite3
import pandas as pd
import matplotlib.pyplot as plt
from datetime import datetime, timedelta
import random

class GestorBaseDatos:
    """
    Clase para gestionar la base de datos del laboratorio
    """
    
    def __init__(self, archivo_db="laboratorio_biologia.db"):
        # TU CÓDIGO AQUÍ
        # Conectar a la base de datos y crear tablas si no existen
        pass
    
    def crear_tablas(self):
        """Crea todas las tablas necesarias"""
        # TU CÓDIGO AQUÍ
        # Ejecutar los CREATE TABLE statements
        pass
    
    def insertar_especie(self, nombre_cientifico, reino, filo, clase, orden, familia, genero, especie, estado_conservacion="LC"):
        """Inserta una nueva especie"""
        # TU CÓDIGO AQUÍ
        pass
    
    def insertar_muestra(self, codigo_muestra, especie_id, tipo_muestra, ubicacion, investigador_id):
        """Inserta una nueva muestra"""
        # TU CÓDIGO AQUÍ
        pass
    
    def obtener_estadisticas_generales(self):
        """Obtiene estadísticas generales del laboratorio"""
        # TU CÓDIGO AQUÍ
        # Retorna diccionario con:
        # - Total de especies
        # - Total de muestras
        # - Total de experimentos
        # - Especies por reino
        pass
    
    def buscar_especies_por_criterio(self, criterio, valor):
        """Busca especies por diferentes criterios"""
        # TU CÓDIGO AQUÍ
        pass
    
    def generar_reporte_biodiversidad(self, ubicacion=None):
        """Genera reporte de biodiversidad"""
        # TU CÓDIGO AQUÍ
        pass
    
    def visualizar_datos(self):
        """Crea visualizaciones de los datos"""
        # TU CÓDIGO AQUÍ
        # 1. Gráfico de barras: especies por reino
        # 2. Gráfico de líneas: muestras por mes
        # 3. Gráfico circular: tipos de experimentos
        pass
    
    def exportar_a_excel(self, archivo_salida="reporte_laboratorio.xlsx"):
        """Exporta datos a Excel"""
        # TU CÓDIGO AQUÍ
        # Crear múltiples hojas con diferentes reportes
        pass
    
    def cerrar_conexion(self):
        """Cierra la conexión a la base de datos"""
        # TU CÓDIGO AQUÍ
        pass

# EJERCICIO 5.8: Interfaz de usuario para la base de datos
class InterfazLaboratorio:
    """
    Interfaz de línea de comandos para gestionar el laboratorio
    """
    
    def __init__(self):
        self.gestor_db = GestorBaseDatos()
    
    def mostrar_menu_principal(self):
        """Muestra el menú principal"""
        # TU CÓDIGO AQUÍ
        pass
    
    def agregar_especie_interactivo(self):
        """Permite agregar una especie de forma interactiva"""
        # TU CÓDIGO AQUÍ
        pass
    
    def agregar_muestra_interactivo(self):
        """Permite agregar una muestra de forma interactiva"""
        # TU CÓDIGO AQUÍ
        pass
    
    def realizar_consulta_personalizada(self):
        """Permite realizar consultas SQL personalizadas"""
        # TU CÓDIGO AQUÍ
        pass
    
    def generar_reportes(self):
        """Menu para generar diferentes tipos de reportes"""
        # TU CÓDIGO AQUÍ
        pass
    
    def ejecutar(self):
        """Ejecuta la interfaz principal"""
        # TU CÓDIGO AQUÍ
        # Loop principal del menú
        pass

# Pruebas del sistema de base de datos
def probar_sistema_bd():
    """
    Función para probar todo el sistema de base de datos
    """
    print("=== PRUEBAS DEL SISTEMA DE BASE DE DATOS ===")
    
    # TU CÓDIGO AQUÍ
    # 1. Crear gestor de base de datos
    # 2. Insertar datos de prueba
    # 3. Realizar consultas de ejemplo
    # 4. Generar reportes
    # 5. Crear visualizaciones
    pass

# Ejecutar pruebas
if __name__ == "__main__":
    probar_sistema_bd()
    
    # Opcional: ejecutar interfaz interactiva
    # interfaz = InterfazLaboratorio()
    # interfaz.ejecutar()
```

---

## 🧪 **EJERCICIO INTEGRADO: Sistema Completo de Laboratorio Bioinformático**

### Combina todos los conceptos: modularidad, POO, Java, Python y bases de datos

```python
class SistemaLaboratorioCompleto:
    """
    Sistema integrado que combina todos los conceptos del ejercicio
    """
    
    def __init__(self):
        # TU CÓDIGO AQUÍ
        # Inicializar:
        # - Gestor de base de datos
        # - Sistema de análisis de secuencias
        # - Gestor de organismos POO
        # - Logger para auditoría
        pass
    
    def procesar_muestra_completa(self, codigo_muestra, secuencia_adn, datos_taxonomicos):
        """
        Procesamiento completo de una muestra biológica
        Demuestra integración de todos los módulos
        """
        print(f"=== PROCESANDO MUESTRA {codigo_muestra} ===")
        
        # TU CÓDIGO AQUÍ
        # 1. Crear objeto organismo (POO)
        # 2. Analizar secuencia (programación modular)
        # 3. Almacenar en base de datos
        # 4. Generar reportes
        # 5. Registrar auditoría
        pass
    
    def analisis_comparativo_especies(self, lista_especies):
        """
        Análisis comparativo usando polimorfismo y bases de datos
        """
        # TU CÓDIGO AQUÍ
        pass
    
    def simulacion_ecosistema(self, parametros_simulacion):
        """
        Simula interacciones en un ecosistema
        """
        # TU CÓDIGO AQUÍ
        pass
    
    def generar_reporte_final(self):
        """
        Genera reporte completo del sistema
        """
        # TU CÓDIGO AQUÍ
        pass

# Datos de prueba para el sistema completo
datos_prueba = [
    {
        "codigo": "LAB001",
        "secuencia": "ATGAAATTTCCCGGGTTTAAATAG",
        "taxonomia": {
            "nombre_cientifico": "Escherichia coli",
            "reino": "Bacteria",
            "filo": "Proteobacteria",
            "clase": "Gammaproteobacteria",
            "orden": "Enterobacteriales",
            "familia": "Enterobacteriaceae",
            "genero": "Escherichia",
            "especie": "coli"
        }
    },
    # Agregar más datos de prueba...
]

def demo_sistema_completo():
    """
    Demostración completa del sistema integrado
    """
    sistema = SistemaLaboratorioCompleto()
    
    print("=== DEMOSTRACIÓN DEL SISTEMA INTEGRADO ===")
    
    # TU CÓDIGO AQUÍ
    # 1. Procesar todas las muestras de prueba
    # 2. Realizar análisis comparativos
    # 3. Ejecutar simulaciones
    # 4. Generar reportes finales
    # 5. Mostrar métricas de rendimiento
    pass

# Ejecutar demostración
demo_sistema_completo()
```

---

## ✅ **Lista de Verificación de Progreso**

### Programación Modular y Alcance

- [ ] Implementar funciones modulares para análisis de secuencias
- [ ] Demostrar diferencias entre alcance estático y dinámico
- [ ] Usar correctamente variables globales y locales
- [ ] Implementar closures y factory functions
- [ ] Analizar paso de parámetros por valor vs referencia

### Programación Orientada a Objetos

- [ ] Diseñar jerarquía de clases con herencia
- [ ] Implementar clases abstractas y métodos abstractos
- [ ] Demostrar encapsulamiento con atributos privados
- [ ] Implementar polimorfismo (sobrecarga y sobreescritura)
- [ ] Usar composición y agregación apropiadamente

### Implementación en Java

- [ ] Traducir sistema POO de Python a Java
- [ ] Implementar interfaces y herencia múltiple de comportamiento
- [ ] Manejar excepciones apropiadamente
- [ ] Usar colecciones (List, Map, Set) eficientemente
- [ ] Crear aplicación con menú interactivo

### Bases de Datos

- [ ] Diseñar esquema normalizado de base de datos
- [ ] Implementar todas las operaciones CRUD
- [ ] Crear consultas complejas con múltiples JOINs
- [ ] Implementar vistas y procedimientos almacenados
- [ ] Crear triggers para auditoría
- [ ] Optimizar consultas con índices apropiados

### Integración y Aplicación

- [ ] Integrar todos los módulos en un sistema cohesivo
- [ ] Implementar interfaz de usuario (CLI y/o GUI)
- [ ] Generar reportes y visualizaciones
- [ ] Manejar errores y excepciones globalmente
- [ ] Documentar código apropiadamente

---

## 🎯 **Métricas de Éxito**

### Corrección (40%)

- [ ] Todas las funcionalidades implementadas correctamente
- [ ] Manejo apropiado de errores y casos límite
- [ ] Código compila y ejecuta sin errores

### Diseño y Arquitectura (30%)

- [ ] Uso apropiado de POO (herencia, polimorfismo, encapsulamiento)
- [ ] Modularidad y separación de responsabilidades
- [ ] Diseño de base de datos normalizado y eficiente

### Implementación y Calidad (20%)

- [ ] Código limpio y bien documentado
- [ ] Nomenclatura consistente y descriptiva
- [ ] Uso eficiente de estructuras de datos

### Aplicación Biológica (10%)

- [ ] Conexión clara con problemas biológicos reales
- [ ] Interpretación correcta de resultados
- [ ] Casos de uso relevantes y realistas

---

## 🚀 **Extensiones Avanzadas**

### Para ir más allá:

1. **Interfaz Web**: Crear interfaz web usando Flask/Django o Spring Boot
2. **API REST**: Implementar API para acceso remoto a datos
3. **Análisis Estadístico**: Integrar R para análisis estadísticos avanzados
4. **Machine Learning**: Agregar clasificación automática de especies
5. **Visualización Avanzada**: Crear dashboards interactivos
6. **Distribución**: Dockerizar la aplicación para fácil despliegue

¡Completa estos ejercicios para dominar programación modular, POO y bases de datos aplicados a la bioinformática!
