# Sistema de Gestión de Biblioteca

## Descripción General

Sistema de gestión de inventario para bibliotecas desarrollado en Python como parte del examen del segundo parcial de Programación 1. El sistema permite administrar un catálogo de libros, gestionar préstamos y devoluciones, consultar disponibilidad y mantener un registro persistente de todas las operaciones.

Este proyecto implementa conceptos fundamentales de programación estructurada, incluyendo estructuras de control, manejo de datos con estructuras compuestas, persistencia de datos mediante archivos CSV, y validación de entrada de usuario.

## Contexto Académico

### Propósito del Proyecto

Este sistema fue diseñado para evaluar competencias específicas en:
- **Programación estructurada**: Uso de funciones para modularizar código sin recurrir a programación orientada a objetos
- **Estructuras de datos**: Manejo de listas de diccionarios como estructura principal de datos
- **Persistencia de datos**: Lectura y escritura de archivos CSV para almacenamiento permanente
- **Validación de entrada**: Implementación de validaciones robustas sin uso de excepciones
- **Estructuras de control**: Uso de `while`, `match` (Python 3.10+), y condicionales
- **Algoritmos de búsqueda**: Implementación de búsqueda lineal con normalización de datos

### Restricciones de Implementación

El proyecto debe cumplir con las siguientes restricciones pedagógicas:
- ✅ Uso obligatorio de `while` + `match` para el menú principal
- ✅ Modularización mediante funciones
- ✅ Estructura de datos: lista de diccionarios
- ✅ Persistencia en archivo CSV
- ❌ No usar `lambda` functions
- ❌ No usar type hints
- ❌ No usar manejo de excepciones (`try/except`)
- ❌ No usar clases (POO)
- ❌ No usar variables globales

## Características del Sistema

### Funcionalidades Principales

1. **Ingreso Masivo de Títulos**
   - Permite agregar múltiples libros en una sola operación
   - Validación de títulos duplicados
   - Asignación de cantidad inicial de ejemplares

2. **Gestión de Inventario**
   - Agregar ejemplares a títulos existentes
   - Agregar nuevos títulos individuales
   - Consultar disponibilidad de libros específicos
   - Listar libros agotados (stock 0)

3. **Operaciones de Préstamo y Devolución**
   - Registro de préstamos (decrementa ejemplares disponibles)
   - Registro de devoluciones (incrementa ejemplares disponibles)
   - Validación de disponibilidad antes de préstamos

4. **Persistencia de Datos**
   - Carga automática del catálogo al iniciar
   - Guardado automático después de cada operación que modifica datos
   - Formato CSV legible y editable manualmente

5. **Visualización del Catálogo**
   - Listado completo de todos los libros
   - Información de disponibilidad por título
   - Identificación de títulos agotados

## Requisitos del Sistema

### Requisitos de Software

- **Python**: Versión 3.10 o superior (requerido para sintaxis `match`)
- **Sistema Operativo**: Windows, Linux, macOS
- **Librerías**: Solo módulos estándar de Python (`os`, `csv`)

### Instalación

1. **Verificar versión de Python**:
   ```bash
   python --version
   ```
   Debe mostrar Python 3.10 o superior

2. **Clonar o descargar el proyecto**:
   ```bash
   cd "C:\2025Desarrollo\ensayo segundo parcial\ensayo segundo parcial"
   ```

3. **Verificar archivos necesarios**:
   - `examen2.py` - Código fuente principal
   - `catalogo_biblioteca.csv` - Archivo de datos (se crea automáticamente si no existe)

## Uso del Sistema

### Ejecución

```bash
python examen2.py
```

### Menú Principal

```
========= MENÚ BIBLIOTECA =========
1. Ingresar títulos (múltiples)
2. Ingresar ejemplares a un título existente
3. Mostrar catálogo
4. Consultar disponibilidad de un título
5. Listar agotados (stock 0)
6. Agregar título (nuevo) con ejemplares
7. Actualizar ejemplares (Préstamo/Devolución)
8. Salir
```

### Ejemplos de Uso

#### Agregar Múltiples Títulos (Opción 1)
```
Elija una opción (1-8): 1
¿Cuántos títulos desea ingresar? 2
Título 1/2: Cien Años de Soledad
Cantidad de ejemplares iniciales: 5
Título 2/2: El Aleph
Cantidad de ejemplares iniciales: 3
✅ Se agregaron 2 título(s) al catálogo.
```

#### Registrar Préstamo (Opción 7)
```
Elija una opción (1-8): 7
Seleccione el título para préstamo/devolución: Cien Años de Soledad
Operación: [P]réstamo / [D]evolución
Ingrese P o D: P
✅ Préstamo registrado. Quedan 4 ejemplar(es).
```

#### Consultar Disponibilidad (Opción 4)
```
Elija una opción (1-8): 4
🔎 Ingrese el título a consultar: el aleph
✅ 'El Aleph' tiene 3 ejemplar(es) disponible(s).
```

## Arquitectura del Código

### Estructura de Datos

El catálogo se representa como una lista de diccionarios:

```python
catalogo = [
    {"Titulo": "Harry Potter", "Num_Ejemplares": 2},
    {"Titulo": "1984", "Num_Ejemplares": 3},
    {"Titulo": "El Perfume", "Num_Ejemplares": 0}
]
```

### Módulos Funcionales

#### 1. Utilidades de Validación (líneas 16-32)
- `pedir_entero_positivo(msg)`: Valida entrada de números enteros ≥ 0
- `pedir_titulo(msg)`: Valida entrada de títulos no vacíos
- `normalizar(t)`: Normaliza títulos para comparación (sin importar mayúsculas/espacios)

#### 2. Persistencia CSV (líneas 38-61)
- `cargar_catalogo(ruta_csv)`: Carga datos desde archivo CSV
- `guardar_catalogo(ruta_csv, catalogo)`: Guarda catálogo en archivo CSV

#### 3. Operaciones sobre el Catálogo (líneas 67-175)
- `buscar_indice_por_titulo()`: Búsqueda lineal normalizada
- `mostrar_catalogo()`: Visualización completa del catálogo
- `consultar_disponibilidad()`: Consulta de libro específico
- `listar_agotados()`: Filtrado de libros sin stock
- `ingresar_titulos()`: Ingreso masivo de títulos
- `ingresar_ejemplares()`: Agregar copias a título existente
- `agregar_titulo()`: Agregar título individual
- `actualizar_ejemplares()`: Gestión de préstamos/devoluciones

#### 4. Sistema de Menú (líneas 181-232)
- `mostrar_menu()`: Presenta opciones al usuario
- `main()`: Controlador principal con `while` + `match`

### Algoritmos Clave

#### Búsqueda de Títulos
- **Algoritmo**: Búsqueda lineal con normalización
- **Complejidad**: O(n)
- **Características**: Insensible a mayúsculas/minúsculas y espacios extras

```python
def buscar_indice_por_titulo(catalogo, titulo_busqueda):
    buscado = normalizar(titulo_busqueda)
    i = 0
    while i < len(catalogo):
        if normalizar(catalogo[i]["Titulo"]) == buscado:
            return i
        i += 1
    return -1
```

#### Validación de Entrada
- **Estrategia**: Loops bloqueantes con re-solicitud hasta entrada válida
- **Sin excepciones**: Validación mediante métodos de string (`isdigit()`, `strip()`)

```python
def pedir_entero_positivo(msg):
    numero_str = input(msg).strip()
    while not (numero_str.isdigit() and int(numero_str) >= 0):
        print("⚠️  Debe ser un número entero mayor o igual a 0.")
        numero_str = input(msg).strip()
    return int(numero_str)
```

## Formato de Datos CSV

### Estructura del Archivo `catalogo_biblioteca.csv`

```csv
Titulo,Num_Ejemplares
Harry Potter,2
1984,3
El Perfume,0
```

### Especificaciones
- **Codificación**: UTF-8
- **Separador**: Coma (`,`)
- **Encabezado**: Obligatorio en primera línea
- **Campos**:
  - `Titulo`: String (texto del título)
  - `Num_Ejemplares`: Integer (cantidad disponible)

## Manejo de Errores

### Validaciones Implementadas

| Situación | Validación | Comportamiento |
|-----------|------------|----------------|
| Entrada no numérica | `str.isdigit()` | Re-solicita entrada |
| Número negativo | Comparación `>= 0` | Re-solicita entrada |
| Título vacío | `str.strip() == ""` | Re-solicita entrada |
| Título duplicado | Búsqueda normalizada | Rechaza y muestra advertencia |
| Préstamo sin stock | Validación `> 0` | Rechaza operación |
| Catálogo vacío | Verificación `len()` | Muestra mensaje informativo |
| Opción de menú inválida | Rango `1-8` + `isdigit()` | Re-solicita opción |

### Asunciones del Sistema

- Archivo CSV bien formado (sin manejo de errores de lectura)
- Valores numéricos válidos en CSV
- Permisos de escritura en directorio de trabajo
- Python 3.10+ instalado

## Guía para Estudiantes

### Conceptos de Programación Evaluados

1. **Estructuras de Control**
   - `while` loops con contadores manuales
   - `match` statement (Python 3.10+)
   - Condicionales `if/elif/else`

2. **Funciones y Modularización**
   - Separación de responsabilidades
   - Funciones con propósito único
   - Paso de parámetros y retorno de valores

3. **Estructuras de Datos**
   - Listas como colecciones
   - Diccionarios para datos estructurados
   - Manipulación de estructuras anidadas

4. **Persistencia de Datos**
   - Lectura de archivos CSV
   - Escritura de archivos CSV
   - Codificación UTF-8

5. **Validación de Datos**
   - Validación de tipos
   - Validación de rangos
   - Validación de unicidad

### Puntos de Aprendizaje

#### ¿Por qué usar `while` en lugar de `for`?
El proyecto utiliza `while` loops exclusivamente para reforzar el entendimiento de:
- Control manual de iteraciones
- Condiciones de terminación explícitas
- Incremento manual de contadores

#### ¿Por qué normalizar títulos?
La función `normalizar()` permite búsquedas flexibles:
```python
# Todas estas búsquedas encontrarán el mismo libro:
"Harry Potter"
"harry potter"
"HARRY  POTTER"
"  Harry   Potter  "
```

#### ¿Por qué no usar excepciones?
El código asume archivos bien formados para centrarse en:
- Validación preventiva de entrada de usuario
- Control de flujo explícito sin `try/except`
- Condiciones de validación claras y legibles

## Pruebas y Verificación

### Casos de Prueba Sugeridos

1. **Agregar títulos duplicados** → Debe rechazar
2. **Préstamo sin stock** → Debe rechazar
3. **Búsqueda insensible a mayúsculas** → Debe encontrar
4. **Persistencia después de salir** → Datos deben mantenerse
5. **Entradas inválidas en menú** → Debe re-solicitar
6. **Título con espacios extras** → Debe normalizar y encontrar

### Checklist de Funcionalidad

- [ ] Se pueden agregar múltiples títulos a la vez
- [ ] No se permiten títulos duplicados
- [ ] La búsqueda funciona sin importar mayúsculas
- [ ] Los préstamos decrementan el stock
- [ ] Las devoluciones incrementan el stock
- [ ] No se pueden prestar libros sin stock
- [ ] Los datos persisten entre ejecuciones
- [ ] El catálogo se muestra correctamente
- [ ] Los libros agotados se listan correctamente
- [ ] El archivo CSV se actualiza después de cambios

## Posibles Mejoras Futuras

### Extensiones Sugeridas (Mantener Restricciones)

1. **Filtros avanzados**:
   - Buscar libros con stock mayor a X
   - Ordenar catálogo alfabéticamente

2. **Validaciones adicionales**:
   - Límite máximo de ejemplares
   - Confirmación antes de operaciones críticas

3. **Reportes**:
   - Total de libros en catálogo
   - Total de ejemplares disponibles
   - Historial de préstamos

4. **Búsqueda parcial**:
   - Encontrar libros por palabras clave
   - Sugerencias de títulos similares

### Mejoras Fuera del Alcance Actual

- Interfaz gráfica (GUI)
- Base de datos relacional
- Sistema de usuarios y permisos
- Fechas de préstamo/devolución
- Multas por retraso

## Solución de Problemas

### Errores Comunes

**Error: `SyntaxError` en línea del `match`**
- **Causa**: Python < 3.10
- **Solución**: Actualizar a Python 3.10 o superior

**Error: Archivo CSV no se guarda**
- **Causa**: Sin permisos de escritura
- **Solución**: Ejecutar desde directorio con permisos

**Error: Caracteres especiales no se muestran**
- **Causa**: Terminal sin soporte UTF-8
- **Solución**: Configurar terminal para UTF-8

**Comportamiento: Títulos duplicados no se detectan**
- **Causa**: Diferencias en mayúsculas/espacios
- **Solución**: Sistema ya normaliza (verificar implementación)

## Contribuciones y Autoría

### Autor
Proyecto desarrollado para evaluación académica - Segundo Parcial de Programación 1

### Licencia
Código con fines educativos

### Contacto
Para consultas relacionadas con el proyecto, contactar al instructor del curso.

---

**Fecha de Creación**: 2025
**Versión**: 1.0
**Lenguaje**: Python 3.10+
**Tipo de Proyecto**: Académico - Evaluación de Programación Estructurada
