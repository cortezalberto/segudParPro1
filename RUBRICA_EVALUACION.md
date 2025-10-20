# Rúbrica de Evaluación - Sistema de Gestión de Biblioteca
## Segundo Parcial - Programación 1

---

## Información General

**Proyecto**: Sistema de Gestión de Biblioteca
**Tipo de Evaluación**: Examen Práctico
**Puntaje Total**: 100 puntos
**Tiempo Sugerido**: 3-4 horas
**Nivel**: Programación 1 - Segundo Parcial

---

## Contexto de la Evaluación

Esta rúbrica evalúa la capacidad del estudiante para:
- Aplicar conceptos de **programación estructurada**
- Implementar **estructuras de datos compuestas** (listas de diccionarios)
- Desarrollar **funciones modulares** con responsabilidades claras
- Gestionar **persistencia de datos** mediante archivos CSV
- Implementar **validación robusta** sin uso de excepciones
- Utilizar **estructuras de control modernas** (while, match)

### Restricciones Técnicas Obligatorias

El proyecto **DEBE** cumplir con:
- ✅ Uso de `while` + `match` para el menú principal
- ✅ Modularización mediante funciones
- ✅ Estructura de datos: lista de diccionarios
- ✅ Persistencia en archivo CSV
- ❌ **NO** usar `lambda` functions
- ❌ **NO** usar type hints
- ❌ **NO** usar excepciones (`try/except`)
- ❌ **NO** usar clases (POO)
- ❌ **NO** usar variables globales

**Penalización**: -10 puntos por cada restricción violada

---

## Criterios de Evaluación

### 1. Estructuras de Control (15 puntos)

#### 1.1 Menú Principal con `while` + `match` (8 puntos)

| Criterio | Excelente (8 pts) | Bueno (6 pts) | Suficiente (4 pts) | Insuficiente (0-2 pts) |
|----------|-------------------|---------------|--------------------|-----------------------|
| **Implementación** | Usa `while` con bandera de control y `match` para todas las opciones | Usa `while` + `match` pero con lógica innecesariamente compleja | Usa `if/elif` en lugar de `match` o `for` en lugar de `while` | No implementa menú o usa estructuras incorrectas |
| **Flujo de control** | Bucle continúa hasta opción salir, sin errores | Funciona pero tiene pequeños problemas de flujo | Flujo confuso o requiere múltiples intentos para salir | Bucle infinito o no permite salir |

**Evidencias a buscar**:
```python
while not salir:
    match int(opcion):
        case 1:
            # ...
        case 8:
            salir = True
```

#### 1.2 Uso de `while` en lugar de `for` (4 puntos)

| Criterio | Excelente (4 pts) | Bueno (3 pts) | Suficiente (2 pts) | Insuficiente (0-1 pts) |
|----------|-------------------|---------------|--------------------|-----------------------|
| **Consistencia** | Todos los loops usan `while` con contadores manuales | La mayoría usa `while`, algunos `for` | Mezcla inconsistente de `while` y `for` | Usa principalmente `for` |

**Evidencias a buscar**:
```python
i = 0
while i < len(catalogo):
    # operaciones
    i += 1
```

#### 1.3 Validación de Entrada con Loops (3 puntos)

| Criterio | Excelente (3 pts) | Bueno (2 pts) | Suficiente (1 pts) | Insuficiente (0 pts) |
|----------|-------------------|---------------|--------------------|-----------------------|
| **Robustez** | Todas las entradas validadas con loops bloqueantes | Mayoría validadas, algunas asumen entrada correcta | Validaciones básicas, permite algunos errores | No valida entradas o usa excepciones |

---

### 2. Modularización y Funciones (20 puntos)

#### 2.1 Separación de Responsabilidades (10 puntos)

| Criterio | Excelente (9-10 pts) | Bueno (7-8 pts) | Suficiente (5-6 pts) | Insuficiente (0-4 pts) |
|----------|----------------------|-----------------|----------------------|------------------------|
| **Organización** | Funciones claramente agrupadas por propósito (validación, persistencia, operaciones, menú) | Buena organización con algunas funciones sobrecargadas | Funciones existen pero con responsabilidades mezcladas | Código monolítico en `main()` o funciones confusas |
| **Reutilización** | Funciones reutilizables, evitan duplicación de código | Funciones específicas pero sin duplicación | Algo de código duplicado entre funciones | Código altamente duplicado |

**Módulos esperados**:
- ✅ Utilidades de validación (2-3 funciones)
- ✅ Persistencia CSV (2 funciones)
- ✅ Operaciones sobre catálogo (7-8 funciones)
- ✅ Sistema de menú (2 funciones)

#### 2.2 Parámetros y Retorno (5 puntos)

| Criterio | Excelente (5 pts) | Bueno (4 pts) | Suficiente (2-3 pts) | Insuficiente (0-1 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Paso de datos** | Catálogo pasado como parámetro, no usa variables globales | Catálogo parametrizado, algunas variables globales menores | Mezcla parámetros con globales | Depende totalmente de variables globales |
| **Retornos** | Funciones retornan valores apropiados, no modifican estado global | Retorna valores, algunas funciones modifican globales | Retornos inconsistentes | No usa retornos o retorna sin sentido |

#### 2.3 Nombres Descriptivos (5 puntos)

| Criterio | Excelente (5 pts) | Bueno (4 pts) | Suficiente (2-3 pts) | Insuficiente (0-1 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Claridad** | Nombres de funciones y variables son autoexplicativos | Nombres buenos, algunos requieren contexto | Nombres genéricos (f1, f2, temp) | Nombres confusos o sin sentido |

**Ejemplos buenos**: `buscar_indice_por_titulo()`, `pedir_entero_positivo()`, `guardar_catalogo()`

---

### 3. Estructuras de Datos (20 puntos)

#### 3.1 Uso de Lista de Diccionarios (12 puntos)

| Criterio | Excelente (11-12 pts) | Bueno (9-10 pts) | Suficiente (6-8 pts) | Insuficiente (0-5 pts) |
|----------|----------------------|-----------------|----------------------|------------------------|
| **Estructura** | Lista de diccionarios con claves consistentes `{"Titulo": str, "Num_Ejemplares": int}` | Estructura correcta con pequeñas inconsistencias | Usa lista de listas o tuplas en lugar de diccionarios | Estructura de datos inadecuada o confusa |
| **Acceso** | Acceso mediante claves de diccionario en todas las operaciones | Mayoría usa claves, algunos índices numéricos | Mezcla confusa de acceso | Acceso erróneo o inconsistente |

**Evidencias a buscar**:
```python
catalogo = [
    {"Titulo": "Harry Potter", "Num_Ejemplares": 2},
    {"Titulo": "1984", "Num_Ejemplares": 3}
]
item["Titulo"]  # Acceso correcto
item["Num_Ejemplares"]  # Acceso correcto
```

#### 3.2 Manipulación de la Estructura (8 puntos)

| Criterio | Excelente (7-8 pts) | Bueno (5-6 pts) | Suficiente (3-4 pts) | Insuficiente (0-2 pts) |
|----------|-------------------|-----------------|----------------------|------------------------|
| **Operaciones** | Implementa correctamente: agregar, buscar, modificar, listar, filtrar | Mayoría de operaciones correctas, algunos errores menores | Operaciones básicas funcionan, otras con errores | Operaciones no funcionan o son incorrectas |
| **Algoritmos** | Búsqueda implementada eficientemente con normalización | Búsqueda funciona, normalización incompleta | Búsqueda básica sin normalización | Búsqueda no funciona |

---

### 4. Persistencia de Datos (15 puntos)

#### 4.1 Carga desde CSV (6 puntos)

| Criterio | Excelente (6 pts) | Bueno (5 pts) | Suficiente (3-4 pts) | Insuficiente (0-2 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Lectura** | Lee CSV correctamente, maneja archivo inexistente, parsea tipos de datos | Lee CSV, maneja archivo inexistente, algunos errores de parsing | Lee CSV solo si existe, no maneja errores | No implementa carga o falla con errores |
| **Validación** | Valida formato de datos al cargar, ignora líneas mal formadas | Carga datos asumiendo formato correcto | Carga sin validación, puede corromper catálogo | No valida, genera errores |

**Evidencias a buscar**:
```python
if os.path.exists(ruta_csv):
    # leer archivo
    if titulo != "" and num_str.isdigit():
        # agregar al catálogo
```

#### 4.2 Guardado a CSV (6 puntos)

| Criterio | Excelente (6 pts) | Bueno (5 pts) | Suficiente (3-4 pts) | Insuficiente (0-2 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Escritura** | Escribe CSV con encabezados, UTF-8, formato correcto | Escribe CSV correctamente, falta encoding o detalles | Escribe pero con formato incorrecto | No guarda o genera archivos corruptos |
| **Momento** | Guarda automáticamente después de operaciones de modificación | Guarda al final, requiere salida explícita | Requiere guardar manualmente | No guarda o pierde datos |

#### 4.3 Integridad de Datos (3 puntos)

| Criterio | Excelente (3 pts) | Bueno (2 pts) | Suficiente (1 pts) | Insuficiente (0 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Consistencia** | Datos cargados y guardados son idénticos, sin pérdida | Datos consistentes, pequeñas diferencias de formato | Algunas inconsistencias o pérdidas | Datos corruptos o perdidos |

---

### 5. Validación de Entrada (10 puntos)

#### 5.1 Validación Numérica (4 puntos)

| Criterio | Excelente (4 pts) | Bueno (3 pts) | Suficiente (2 pts) | Insuficiente (0-1 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Robustez** | Valida tipo numérico y rango (≥0) con loops bloqueantes | Valida tipo, no siempre verifica rango | Validación básica, acepta algunos inválidos | No valida o usa excepciones |

**Evidencias a buscar**:
```python
while not (numero_str.isdigit() and int(numero_str) >= 0):
    print("Error")
    numero_str = input(msg)
```

#### 5.2 Validación de Texto (3 puntos)

| Criterio | Excelente (3 pts) | Bueno (2 pts) | Suficiente (1 pts) | Insuficiente (0 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Completitud** | Valida títulos no vacíos, elimina espacios con `strip()` | Valida no vacíos, no siempre normaliza | Validación básica o inconsistente | No valida texto |

#### 5.3 Normalización de Búsqueda (3 puntos)

| Criterio | Excelente (3 pts) | Bueno (2 pts) | Suficiente (1 pts) | Insuficiente (0 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Implementación** | Normaliza mayúsculas y espacios para todas las búsquedas | Normaliza mayúsculas o espacios, no ambos | Normalización parcial | Búsquedas sensibles a mayúsculas |

**Evidencias a buscar**:
```python
def normalizar(t):
    return " ".join(t.strip().lower().split())
```

---

### 6. Funcionalidades Requeridas (15 puntos)

#### Checklist de Funcionalidades (1 punto por funcionalidad básica, 2 puntos por avanzada)

| Funcionalidad | Puntos | Funciona Correctamente | Funciona Parcialmente | No Funciona |
|--------------|--------|----------------------|----------------------|-------------|
| **1. Ingresar títulos múltiples** | 2 | 2 pts | 1 pts | 0 pts |
| **2. Ingresar ejemplares a título existente** | 2 | 2 pts | 1 pts | 0 pts |
| **3. Mostrar catálogo** | 1 | 1 pts | 0.5 pts | 0 pts |
| **4. Consultar disponibilidad** | 2 | 2 pts | 1 pts | 0 pts |
| **5. Listar agotados** | 1 | 1 pts | 0.5 pts | 0 pts |
| **6. Agregar título nuevo individual** | 2 | 2 pts | 1 pts | 0 pts |
| **7. Actualizar ejemplares (Préstamo)** | 2 | 2 pts | 1 pts | 0 pts |
| **8. Actualizar ejemplares (Devolución)** | 2 | 2 pts | 1 pts | 0 pts |
| **9. Opción Salir** | 1 | 1 pts | 0.5 pts | 0 pts |

**Total funcionalidades**: 15 puntos

---

### 7. Calidad de Código (10 puntos)

#### 7.1 Legibilidad (4 puntos)

| Criterio | Excelente (4 pts) | Bueno (3 pts) | Suficiente (2 pts) | Insuficiente (0-1 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Formato** | Código bien indentado, espaciado consistente, fácil de leer | Buena indentación, algunos problemas de espaciado | Indentación inconsistente | Código difícil de leer |
| **Comentarios** | Comentarios claros en secciones clave, sin sobre-comentar | Comentarios útiles en mayoría de secciones | Pocos comentarios o muy obvios | Sin comentarios o confusos |

#### 7.2 Eficiencia (3 puntos)

| Criterio | Excelente (3 pts) | Bueno (2 pts) | Suficiente (1 pts) | Insuficiente (0 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Algoritmos** | Algoritmos apropiados, evita operaciones innecesarias | Funciona bien, algunas ineficiencias menores | Ineficiente pero funciona | Extremadamente ineficiente o no termina |

#### 7.3 Manejo de Casos Límite (3 puntos)

| Criterio | Excelente (3 pts) | Bueno (2 pts) | Suficiente (1 pts) | Insuficiente (0 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Robustez** | Maneja: catálogo vacío, stock 0, títulos duplicados, búsqueda no encontrada | Maneja mayoría de casos límite | Maneja algunos casos, otros fallan | No maneja casos límite |

**Casos límite a probar**:
- Catálogo vacío al inicio
- Préstamo con stock 0
- Búsqueda de título inexistente
- Título duplicado con diferente capitalización
- Devolución que incrementa stock

---

### 8. Experiencia de Usuario (5 puntos)

#### 8.1 Mensajes de Retroalimentación (3 puntos)

| Criterio | Excelente (3 pts) | Bueno (2 pts) | Suficiente (1 pts) | Insuficiente (0 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Claridad** | Mensajes claros, informativos, con emojis/formato apropiado | Mensajes claros sin formato especial | Mensajes básicos o confusos | Mensajes ausentes o crípticos |

**Ejemplos**:
- ✅ "Préstamo registrado. Quedan 2 ejemplar(es)."
- ❌ "No hay ejemplares disponibles para préstamo."
- ⚠️ "El título no puede estar vacío."

#### 8.2 Flujo de Interacción (2 puntos)

| Criterio | Excelente (2 pts) | Bueno (1.5 pts) | Suficiente (1 pts) | Insuficiente (0 pts) |
|----------|-------------------|---------------|----------------------|------------------------|
| **Intuitividad** | Flujo lógico, prompts claros, menú bien organizado | Flujo bueno, algunos prompts confusos | Flujo funcional pero confuso | Flujo ilógico o frustrante |

---

## Tabla de Conversión de Puntaje a Calificación

| Puntaje | Calificación | Nivel |
|---------|--------------|-------|
| 95-100 | 10.0 | Excelente - Supera expectativas |
| 90-94 | 9.0-9.5 | Muy bueno - Cumple todos los requisitos con calidad |
| 85-89 | 8.5-9.0 | Bueno - Cumple requisitos con pequeños detalles |
| 80-84 | 8.0-8.5 | Bueno - Cumple requisitos básicos |
| 75-79 | 7.5-8.0 | Satisfactorio - Cumple la mayoría de requisitos |
| 70-74 | 7.0-7.5 | Satisfactorio - Cumple requisitos mínimos |
| 60-69 | 6.0-7.0 | Suficiente - Funcionalidad básica con deficiencias |
| 50-59 | 5.0-6.0 | Insuficiente - Funcionalidad incompleta |
| 0-49 | 0-5.0 | Reprobado - No cumple requisitos mínimos |

---

## Hoja de Evaluación Individual

### Información del Estudiante

- **Nombre**: _______________________________________________
- **Fecha**: _______________________________________________
- **Evaluador**: _______________________________________________

### Resumen de Puntuación

| Criterio | Puntos Obtenidos | Puntos Máximos |
|----------|------------------|----------------|
| 1. Estructuras de Control | ______ / 15 | 15 |
| 2. Modularización y Funciones | ______ / 20 | 20 |
| 3. Estructuras de Datos | ______ / 20 | 20 |
| 4. Persistencia de Datos | ______ / 15 | 15 |
| 5. Validación de Entrada | ______ / 10 | 10 |
| 6. Funcionalidades Requeridas | ______ / 15 | 15 |
| 7. Calidad de Código | ______ / 10 | 10 |
| 8. Experiencia de Usuario | ______ / 5 | 5 |
| **Subtotal** | ______ / 110 | 110 |
| **Penalizaciones** | ______ | (Máx -50) |
| **TOTAL FINAL** | ______ / 100 | 100 |

### Penalizaciones Aplicadas

| Penalización | Puntos | Motivo |
|--------------|--------|--------|
| Uso de `lambda` | -10 | ☐ |
| Uso de type hints | -10 | ☐ |
| Uso de excepciones | -10 | ☐ |
| Uso de clases | -10 | ☐ |
| Uso de variables globales | -10 | ☐ |
| No usa `match` para menú | -5 | ☐ |
| Usa `for` en lugar de `while` | -5 | ☐ |
| Código no ejecuta | -20 | ☐ |
| Plagio detectado | -100 | ☐ |

---

## Guía de Aplicación de la Rúbrica

### Paso 1: Verificación de Restricciones (5 min)

1. **Abrir archivo `examen2.py`**
2. **Búsqueda rápida de palabras prohibidas**:
   - `lambda` → Si encontrado: -10 pts
   - `->` (type hints) → Si encontrado: -10 pts
   - `try:` o `except:` → Si encontrado: -10 pts
   - `class` → Si encontrado: -10 pts
3. **Verificar variables globales** (fuera de funciones):
   - Catálogo como global → -10 pts
4. **Verificar estructura del menú**:
   - Debe tener `match` → Si no: -5 pts
   - Debe usar `while` para iteraciones → Si usa `for`: -5 pts

### Paso 2: Ejecución y Pruebas Funcionales (20 min)

#### Prueba 1: Inicialización
```
1. Ejecutar: python examen2.py
2. Verificar que carga sin errores
3. Seleccionar Opción 3 (Mostrar catálogo)
   - Esperado: Muestra catálogo vacío o datos previos
```

#### Prueba 2: Agregar Títulos
```
1. Seleccionar Opción 1
2. Ingresar: 2 títulos
   - "Harry Potter" con 3 ejemplares
   - "1984" con 5 ejemplares
3. Verificar confirmación
4. Opción 3 → Verificar que aparecen ambos libros
```

#### Prueba 3: Validación de Duplicados
```
1. Seleccionar Opción 6
2. Intentar agregar "HARRY POTTER" (mayúsculas)
3. Esperado: Sistema rechaza por duplicado
```

#### Prueba 4: Búsqueda Normalizada
```
1. Seleccionar Opción 4
2. Buscar: "  harry   potter  " (espacios extras)
3. Esperado: Encuentra y muestra el libro
```

#### Prueba 5: Préstamo con Stock
```
1. Seleccionar Opción 7
2. Título: "Harry Potter"
3. Operación: P
4. Verificar decremento de stock
```

#### Prueba 6: Préstamo sin Stock
```
1. Repetir préstamos hasta stock = 0
2. Intentar un préstamo más
3. Esperado: Sistema rechaza con mensaje
```

#### Prueba 7: Devolución
```
1. Seleccionar Opción 7
2. Título: "Harry Potter"
3. Operación: D
4. Verificar incremento de stock
```

#### Prueba 8: Libros Agotados
```
1. Reducir stock de un libro a 0
2. Seleccionar Opción 5
3. Verificar que lista el libro agotado
```

#### Prueba 9: Persistencia
```
1. Salir del programa (Opción 8)
2. Verificar que catalogo_biblioteca.csv existe
3. Abrir CSV, verificar formato correcto
4. Ejecutar programa nuevamente
5. Verificar que datos persisten
```

#### Prueba 10: Validaciones de Entrada
```
1. Intentar ingresar letras donde se piden números
2. Intentar ingresar números negativos
3. Intentar ingresar títulos vacíos
4. Verificar re-solicitud con mensajes de error
```

### Paso 3: Revisión de Código (25 min)

#### Checklist de Revisión

**Estructuras de Control**:
- [ ] Menú usa `while` + `match`
- [ ] Todas las iteraciones usan `while` (no `for`)
- [ ] Validaciones usan loops bloqueantes

**Modularización**:
- [ ] Código dividido en funciones (no monolítico)
- [ ] Funciones tienen un propósito claro
- [ ] Nombres de funciones son descriptivos
- [ ] Catálogo pasado como parámetro

**Estructuras de Datos**:
- [ ] Usa lista de diccionarios
- [ ] Claves consistentes: "Titulo", "Num_Ejemplares"
- [ ] Acceso mediante claves (no índices numéricos)

**Persistencia**:
- [ ] Implementa `cargar_catalogo()`
- [ ] Implementa `guardar_catalogo()`
- [ ] Guarda después de operaciones de modificación
- [ ] CSV con encoding UTF-8

**Validación**:
- [ ] Función para validar enteros positivos
- [ ] Función para validar títulos no vacíos
- [ ] Función de normalización para búsquedas

**Calidad**:
- [ ] Código bien indentado
- [ ] Comentarios explicativos en secciones
- [ ] Maneja catálogo vacío
- [ ] Maneja stock 0
- [ ] Mensajes claros al usuario

### Paso 4: Cálculo Final (5 min)

1. Sumar puntos de cada criterio
2. Aplicar penalizaciones identificadas
3. Calcular total final (máx 100)
4. Convertir a calificación según tabla
5. Documentar retroalimentación

---

## Ejemplos de Retroalimentación

### Ejemplo 1: Excelente (95 pts)

**Fortalezas**:
- Excelente modularización con funciones claras y bien nombradas
- Implementación perfecta de todas las validaciones
- Búsqueda normalizada funciona impecablemente
- Persistencia robusta con manejo de casos límite
- Mensajes de usuario muy claros e informativos
- Código limpio y bien comentado

**Áreas de mejora**:
- Podría agregar función para validar opción P/D reutilizable
- Considerar constantes para mensajes repetidos

**Calificación**: 10.0

---

### Ejemplo 2: Bueno (82 pts)

**Fortalezas**:
- Todas las funcionalidades implementadas correctamente
- Buena estructura de funciones
- Validaciones funcionan bien
- Persistencia CSV correcta

**Áreas de mejora**:
- Algunas funciones son muy largas, podrían descomponerse
- Normalización de búsqueda no siempre aplicada consistentemente
- Falta validación de catálogo vacío en algunas funciones
- Nombres de variables a veces genéricos (i, j, temp)

**Penalizaciones**:
- Usa `for` loop en 2 ocasiones (-5 pts)

**Calificación**: 8.2

---

### Ejemplo 3: Suficiente (68 pts)

**Fortalezas**:
- Funcionalidades básicas funcionan
- Estructura de datos correcta
- Persistencia básica implementada

**Áreas de mejora**:
- Código monolítico con funciones muy extensas
- Validaciones incompletas (acepta números negativos)
- No normaliza búsquedas (sensible a mayúsculas)
- No maneja catálogo vacío correctamente
- Mensajes de error poco claros
- Código mal indentado en secciones
- Falta modularización significativa

**Penalizaciones**:
- Usa variables globales para catálogo (-10 pts)
- No usa `match` en menú, usa `if/elif` (-5 pts)

**Calificación**: 6.8

---

### Ejemplo 4: Insuficiente (45 pts)

**Fortalezas**:
- Intento de implementar estructura básica
- Algunas funcionalidades parcialmente funcionan

**Problemas críticos**:
- Código no ejecuta sin errores
- Persistencia no funciona (no guarda cambios)
- Validaciones ausentes o incorrectas
- Búsqueda no funciona correctamente
- Préstamos no decrementan stock
- Estructura de datos incorrecta (usa listas simples)
- Código extremadamente confuso y mal organizado

**Penalizaciones**:
- Usa excepciones `try/except` (-10 pts)
- Usa `for` loops exclusivamente (-5 pts)
- Variables globales extensivamente (-10 pts)

**Calificación**: 4.5 - REPROBADO

---

## Recomendaciones para Estudiantes

### Antes del Examen

1. **Practicar**:
   - Escribir funciones con `while` en lugar de `for`
   - Implementar validaciones sin excepciones
   - Trabajar con listas de diccionarios
   - Leer/escribir archivos CSV

2. **Estudiar**:
   - Sintaxis de `match` (Python 3.10+)
   - Módulos `os` y `csv`
   - Métodos de string: `strip()`, `lower()`, `isdigit()`, `split()`, `join()`

3. **Entender**:
   - Diferencia entre paso por referencia y valor
   - Cuándo guardar datos (después de modificaciones)
   - Búsqueda lineal vs otras búsquedas

### Durante el Examen

1. **Planificar** (15 min):
   - Leer todos los requisitos
   - Dibujar estructura de datos
   - Listar funciones necesarias

2. **Implementar** (2-2.5 horas):
   - Comenzar con estructura básica (menú + persistencia)
   - Implementar funciones una por una
   - Probar cada función al terminarla

3. **Probar** (30 min):
   - Ejecutar todos los casos de uso
   - Probar casos límite
   - Verificar persistencia

4. **Revisar** (15 min):
   - Verificar restricciones cumplidas
   - Leer código buscando errores
   - Mejorar comentarios y nombres

### Después del Examen

1. **Autoevaluación**:
   - Usar esta rúbrica para evaluar tu propio código
   - Identificar áreas de mejora

2. **Aprendizaje**:
   - Revisar soluciones correctas
   - Practicar conceptos donde tuviste dificultad
   - Entender retroalimentación del profesor

---

## Recursos Adicionales

### Conceptos Clave a Repasar

1. **Estructuras de Control**:
   - `while` loops con contadores manuales
   - `match` statement (nuevo en Python 3.10)
   - Condicionales anidados

2. **Funciones**:
   - Definición con `def`
   - Parámetros y argumentos
   - Retorno de valores con `return`
   - Scope de variables

3. **Estructuras de Datos**:
   - Listas: `append()`, `len()`, acceso por índice
   - Diccionarios: claves, valores, acceso por clave
   - Listas de diccionarios (estructura compuesta)

4. **Módulo CSV**:
   - `csv.reader()` para lectura
   - `csv.writer()` para escritura
   - Manejo de `newline=""` y `encoding="utf-8"`

5. **Módulo OS**:
   - `os.path.exists()` para verificar archivos

6. **Métodos de String**:
   - `strip()`: eliminar espacios
   - `lower()`: convertir a minúsculas
   - `split()`: dividir en palabras
   - `join()`: unir palabras
   - `isdigit()`: verificar si es número

### Ejemplos de Código para Practicar

#### Validación sin Excepciones
```python
def pedir_numero(msg):
    num = input(msg)
    while not num.isdigit():
        print("Debe ser un número")
        num = input(msg)
    return int(num)
```

#### Búsqueda en Lista de Diccionarios
```python
def buscar_por_titulo(lista, titulo):
    i = 0
    while i < len(lista):
        if lista[i]["Titulo"].lower() == titulo.lower():
            return i
        i += 1
    return -1
```

#### Persistencia CSV
```python
import csv

def guardar_csv(archivo, datos):
    with open(archivo, "w", newline="", encoding="utf-8") as f:
        escritor = csv.writer(f)
        escritor.writerow(["Clave1", "Clave2"])
        for item in datos:
            escritor.writerow([item["Clave1"], item["Clave2"]])
```

---

## Preguntas Frecuentes

### ¿Por qué no puedo usar `for` loops?
El objetivo es reforzar el entendimiento de control de flujo explícito con condiciones y contadores manuales.

### ¿Por qué no puedo usar excepciones?
Para practicar validación preventiva y control de flujo sin depender de manejo de errores.

### ¿Por qué no puedo usar variables globales?
Para fomentar paso de parámetros explícito y diseño de funciones puras.

### ¿Puedo usar funciones adicionales de Python?
Sí, mientras no violes las restricciones. Métodos de string, funciones built-in (`len`, `int`, `str`), etc. están permitidos.

### ¿Qué pasa si mi código no ejecuta?
Penalización severa (-20 pts) pero aún se evalúa estructura y concepto. Código que no ejecuta no puede obtener puntos de funcionalidad.

### ¿Puedo consultar documentación durante el examen?
Depende de las reglas del instructor. Típicamente se permite documentación oficial de Python.

---

**Versión de la Rúbrica**: 1.0
**Última Actualización**: 2025
**Autor**: Material de Evaluación - Programación 1
**Aplicable a**: Segundo Parcial - Sistema de Gestión de Biblioteca
