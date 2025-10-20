# Historias de Usuario - Sistema de Gestión de Biblioteca

## Contexto del Proyecto

Este documento describe las historias de usuario para el Sistema de Gestión de Biblioteca, un proyecto académico diseñado para el segundo parcial de Programación 1. Las historias están escritas desde la perspectiva de los usuarios del sistema (bibliotecarios) y reflejan las necesidades reales de gestión de inventario en una biblioteca.

### Propósito Educativo

Las historias de usuario ayudan a:
- **Comprender los requisitos funcionales** desde la perspectiva del usuario final
- **Identificar casos de uso** y flujos de interacción
- **Definir criterios de aceptación** para validar la implementación
- **Priorizar funcionalidades** según valor para el usuario

### Estructura de las Historias

Cada historia sigue el formato estándar:
```
Como [tipo de usuario]
Quiero [realizar una acción]
Para [obtener un beneficio]
```

Incluye:
- **Criterios de aceptación**: Condiciones que deben cumplirse
- **Prioridad**: Alta, Media o Baja
- **Puntos de complejidad**: Estimación relativa (1-5)
- **Notas técnicas**: Restricciones o consideraciones de implementación

---

## Historias de Usuario

### HU-01: Ingreso Masivo de Títulos Iniciales

**Como** bibliotecario responsable de la carga inicial del sistema
**Quiero** poder ingresar múltiples libros en una sola operación
**Para** inicializar el catálogo rápidamente sin tener que agregar libro por libro

#### Criterios de Aceptación

1. **DADO** que inicio la operación de ingreso masivo
   **CUANDO** ingreso la cantidad de títulos a agregar
   **ENTONCES** el sistema me solicita información de cada título secuencialmente

2. **DADO** que estoy ingresando títulos
   **CUANDO** ingreso un título que ya existe en el catálogo
   **ENTONCES** el sistema rechaza el duplicado y me permite reintentar con otro título

3. **DADO** que completo el ingreso de todos los títulos
   **CUANDO** finaliza la operación
   **ENTONCES** el sistema muestra confirmación con la cantidad de títulos agregados

4. **DADO** que ingreso títulos nuevos
   **CUANDO** finaliza la operación exitosamente
   **ENTONCES** los cambios se guardan automáticamente en el archivo CSV

#### Validaciones Requeridas

- La cantidad de títulos debe ser un número entero ≥ 0
- Los títulos no pueden estar vacíos
- No se permiten títulos duplicados (sin importar mayúsculas/minúsculas)
- La cantidad de ejemplares debe ser un número entero ≥ 0

#### Ejemplo de Uso

```
Entrada:
¿Cuántos títulos desea ingresar? 2
Título 1/2: Cien Años de Soledad
Cantidad de ejemplares iniciales: 5
Título 2/2: El Aleph
Cantidad de ejemplares iniciales: 3

Salida:
✅ Se agregaron 2 título(s) al catálogo.
```

**Prioridad**: Alta
**Complejidad**: 3/5
**Implementación**: Función `ingresar_titulos()` (líneas 111-126)

---

### HU-02: Agregar Ejemplares a Título Existente

**Como** bibliotecario
**Quiero** agregar más copias a un libro que ya está en el catálogo
**Para** incrementar el stock cuando la biblioteca adquiere ejemplares adicionales

#### Criterios de Aceptación

1. **DADO** que el catálogo contiene libros
   **CUANDO** ingreso el título de un libro existente
   **ENTONCES** el sistema me permite especificar la cantidad de ejemplares a agregar

2. **DADO** que el catálogo está vacío
   **CUANDO** intento agregar ejemplares
   **ENTONCES** el sistema me informa que debo agregar títulos primero

3. **DADO** que ingreso un título inexistente
   **CUANDO** el sistema no encuentra el libro
   **ENTONCES** muestra mensaje de error indicando que no existe

4. **DADO** que agrego ejemplares exitosamente
   **CUANDO** finaliza la operación
   **ENTONCES** el sistema muestra el nuevo total de ejemplares y guarda los cambios

#### Validaciones Requeridas

- El título debe existir en el catálogo
- La búsqueda debe ser insensible a mayúsculas/minúsculas
- La cantidad a agregar debe ser un número entero ≥ 0

#### Ejemplo de Uso

```
Entrada:
Ingrese el título al que desea agregar ejemplares: harry potter
¿Cuántos ejemplares desea agregar? 3

Salida:
✅ Actualizado: 'Harry Potter' ahora tiene 5 ejemplar(es).
```

**Prioridad**: Alta
**Complejidad**: 2/5
**Implementación**: Función `ingresar_ejemplares()` (líneas 128-139)

---

### HU-03: Visualizar Catálogo Completo

**Como** bibliotecario
**Quiero** ver un listado completo de todos los libros con su disponibilidad
**Para** tener una visión general del inventario de la biblioteca

#### Criterios de Aceptación

1. **DADO** que el catálogo contiene libros
   **CUANDO** selecciono la opción de mostrar catálogo
   **ENTONCES** el sistema muestra todos los libros numerados con sus ejemplares disponibles

2. **DADO** que el catálogo está vacío
   **CUANDO** intento visualizarlo
   **ENTONCES** el sistema muestra mensaje indicando que está vacío

3. **DADO** que hay múltiples libros
   **CUANDO** se muestra el catálogo
   **ENTONCES** cada libro aparece en una línea con formato: `Nº. Título | Ejemplares: X`

#### Formato de Salida

```
📚 Catálogo de libros
----------------------------------------
 1. Harry Potter  |  Ejemplares: 2
 2. 1984  |  Ejemplares: 3
 3. El Perfume  |  Ejemplares: 0
----------------------------------------
```

**Prioridad**: Alta
**Complejidad**: 1/5
**Implementación**: Función `mostrar_catalogo()` (líneas 76-87)

---

### HU-04: Consultar Disponibilidad de un Título

**Como** bibliotecario atendiendo a un usuario
**Quiero** consultar rápidamente la disponibilidad de un libro específico
**Para** informar al usuario si hay copias disponibles para préstamo

#### Criterios de Aceptación

1. **DADO** que ingreso el título de un libro existente
   **CUANDO** el sistema lo encuentra
   **ENTONCES** muestra el título exacto y la cantidad de ejemplares disponibles

2. **DADO** que ingreso un título inexistente
   **CUANDO** el sistema no lo encuentra
   **ENTONCES** muestra mensaje indicando que no existe en el catálogo

3. **DADO** que la búsqueda utiliza mayúsculas/minúsculas diferentes
   **CUANDO** el título existe con otra capitalización
   **ENTONCES** el sistema lo encuentra igualmente (búsqueda normalizada)

4. **DADO** que el título tiene espacios extras
   **CUANDO** realizo la búsqueda
   **ENTONCES** el sistema normaliza y encuentra el libro

#### Validaciones Requeridas

- El título no puede estar vacío
- La búsqueda debe ser insensible a mayúsculas/minúsculas y espacios extras

#### Ejemplo de Uso

```
Entrada:
🔎 Ingrese el título a consultar: HARRY POTTER

Salida exitosa:
✅ 'Harry Potter' tiene 2 ejemplar(es) disponible(s).

Salida con error:
❌ El título 'Libro Inexistente' no existe en el catálogo.
```

**Prioridad**: Alta
**Complejidad**: 2/5
**Implementación**: Función `consultar_disponibilidad()` (líneas 89-95)

---

### HU-05: Listar Libros Agotados

**Como** bibliotecario
**Quiero** ver qué libros tienen stock cero
**Para** identificar títulos que necesitan reposición urgente

#### Criterios de Aceptación

1. **DADO** que existen libros con 0 ejemplares
   **CUANDO** solicito el listado de agotados
   **ENTONCES** el sistema muestra solo los títulos sin stock

2. **DADO** que no hay libros agotados
   **CUANDO** solicito el listado
   **ENTONCES** el sistema indica que no hay títulos agotados

3. **DADO** que hay múltiples libros agotados
   **CUANDO** se muestra el listado
   **ENTONCES** aparecen todos los títulos con stock 0

#### Formato de Salida

```
Con libros agotados:
📕 Títulos agotados (0 ejemplares)
----------------------------------------
- El Perfume
- 1984
----------------------------------------

Sin libros agotados:
📕 Títulos agotados (0 ejemplares)
----------------------------------------
No hay títulos agotados.
----------------------------------------
```

**Prioridad**: Media
**Complejidad**: 2/5
**Implementación**: Función `listar_agotados()` (líneas 97-109)

---

### HU-06: Agregar Nuevo Título Individual

**Como** bibliotecario
**Quiero** agregar un solo libro nuevo al catálogo
**Para** registrar adquisiciones puntuales sin proceso masivo

#### Criterios de Aceptación

1. **DADO** que ingreso un título que no existe
   **CUANDO** especifico la cantidad de ejemplares
   **ENTONCES** el sistema agrega el libro y confirma la operación

2. **DADO** que ingreso un título que ya existe
   **CUANDO** intento agregarlo
   **ENTONCES** el sistema rechaza la operación y sugiere usar "Ingresar ejemplares"

3. **DADO** que agrego un título exitosamente
   **CUANDO** finaliza la operación
   **ENTONCES** los cambios se guardan automáticamente en CSV

#### Validaciones Requeridas

- El título no puede estar vacío
- No debe existir previamente (verificación normalizada)
- La cantidad de ejemplares debe ser un número entero ≥ 0

#### Ejemplo de Uso

```
Entrada exitosa:
Título: Don Quijote de la Mancha
Cantidad de ejemplares: 4
✅ Agregado: 'Don Quijote de la Mancha' con 4 ejemplar(es).

Entrada duplicada:
Título: Harry Potter
⚠️  Ya existe un libro con ese título. Use 'Ingresar ejemplares' si desea sumar copias.
```

**Prioridad**: Alta
**Complejidad**: 2/5
**Implementación**: Función `agregar_titulo()` (líneas 141-149)

---

### HU-07: Registrar Préstamo de Libro

**Como** bibliotecario
**Quiero** registrar cuando un usuario retira un libro
**Para** mantener actualizado el inventario de ejemplares disponibles

#### Criterios de Aceptación

1. **DADO** que un libro tiene ejemplares disponibles (> 0)
   **CUANDO** registro un préstamo
   **ENTONCES** el sistema decrementa en 1 los ejemplares disponibles

2. **DADO** que un libro tiene 0 ejemplares
   **CUANDO** intento registrar un préstamo
   **ENTONCES** el sistema rechaza la operación indicando falta de stock

3. **DADO** que ingreso un título inexistente
   **CUANDO** intento el préstamo
   **ENTONCES** el sistema indica que el título no existe

4. **DADO** que registro un préstamo exitoso
   **CUANDO** finaliza la operación
   **ENTONCES** el sistema muestra la cantidad restante y guarda los cambios

#### Validaciones Requeridas

- El título debe existir en el catálogo
- Debe haber al menos 1 ejemplar disponible
- La búsqueda debe ser normalizada

#### Ejemplo de Uso

```
Entrada:
Seleccione el título para préstamo/devolución: Harry Potter
Operación: [P]réstamo / [D]evolución
Ingrese P o D: P

Salida exitosa:
✅ Préstamo registrado. Quedan 1 ejemplar(es).

Salida sin stock:
❌ No hay ejemplares disponibles para préstamo.
```

**Prioridad**: Alta
**Complejidad**: 3/5
**Implementación**: Función `actualizar_ejemplares()` caso préstamo (líneas 167-172)

---

### HU-08: Registrar Devolución de Libro

**Como** bibliotecario
**Quiero** registrar cuando un usuario devuelve un libro
**Para** incrementar el inventario de ejemplares disponibles

#### Criterios de Aceptación

1. **DADO** que un usuario devuelve un libro
   **CUANDO** registro la devolución
   **ENTONCES** el sistema incrementa en 1 los ejemplares disponibles

2. **DADO** que el título existe (independiente del stock actual)
   **CUANDO** registro la devolución
   **ENTONCES** el sistema acepta la operación (sin límite superior)

3. **DADO** que ingreso un título inexistente
   **CUANDO** intento la devolución
   **ENTONCES** el sistema indica que el título no existe

4. **DADO** que registro una devolución exitosa
   **CUANDO** finaliza la operación
   **ENTONCES** el sistema muestra el nuevo total y guarda los cambios

#### Validaciones Requeridas

- El título debe existir en el catálogo
- La búsqueda debe ser normalizada
- No hay límite superior de ejemplares

#### Ejemplo de Uso

```
Entrada:
Seleccione el título para préstamo/devolución: 1984
Operación: [P]réstamo / [D]evolución
Ingrese P o D: D

Salida:
✅ Devolución registrada. Ahora hay 4 ejemplar(es).
```

**Prioridad**: Alta
**Complejidad**: 2/5
**Implementación**: Función `actualizar_ejemplares()` caso devolución (líneas 173-175)

---

### HU-09: Persistencia Automática de Datos

**Como** bibliotecario
**Quiero** que el sistema guarde automáticamente todos los cambios
**Para** no perder información si cierro el programa inesperadamente

#### Criterios de Aceptación

1. **DADO** que inicio el sistema
   **CUANDO** existe un archivo CSV previo
   **ENTONCES** el sistema carga automáticamente todos los datos

2. **DADO** que realizo una operación que modifica datos
   **CUANDO** la operación finaliza exitosamente
   **ENTONCES** el sistema guarda inmediatamente en el archivo CSV

3. **DADO** que cierro y vuelvo a abrir el sistema
   **CUANDO** el sistema inicia
   **ENTONCES** todos los datos previos están disponibles

4. **DADO** que no existe archivo CSV
   **CUANDO** inicio el sistema
   **ENTONCES** comienza con catálogo vacío (no genera error)

#### Operaciones que Activan Guardado Automático

- Ingresar títulos múltiples (Opción 1)
- Ingresar ejemplares a título existente (Opción 2)
- Agregar título nuevo individual (Opción 6)
- Actualizar ejemplares (préstamo/devolución) (Opción 7)

#### Operaciones de Solo Lectura (No Guardan)

- Mostrar catálogo (Opción 3)
- Consultar disponibilidad (Opción 4)
- Listar agotados (Opción 5)

**Prioridad**: Alta
**Complejidad**: 3/5
**Implementación**: Funciones `cargar_catalogo()` y `guardar_catalogo()` (líneas 38-61)

---

### HU-10: Validación Robusta de Entrada de Usuario

**Como** bibliotecario usuario del sistema
**Quiero** que el sistema valide mis entradas y me guíe cuando cometo errores
**Para** evitar ingresar datos inválidos que corrompan el catálogo

#### Criterios de Aceptación

1. **DADO** que el sistema solicita un número
   **CUANDO** ingreso texto no numérico
   **ENTONCES** el sistema muestra mensaje de error y vuelve a solicitar la entrada

2. **DADO** que el sistema solicita un número positivo
   **CUANDO** ingreso un número negativo
   **ENTONCES** el sistema rechaza la entrada y solicita un valor válido

3. **DADO** que el sistema solicita un título
   **CUANDO** ingreso solo espacios o texto vacío
   **ENTONCES** el sistema rechaza la entrada y solicita un título válido

4. **DADO** que el sistema solicita una opción del menú
   **CUANDO** ingreso una opción fuera del rango 1-8
   **ENTONCES** el sistema rechaza y vuelve a mostrar el menú

5. **DADO** que el sistema solicita P o D
   **CUANDO** ingreso otra letra
   **ENTONCES** el sistema rechaza y vuelve a solicitar

#### Validaciones Implementadas

| Campo | Validación | Mensaje de Error |
|-------|------------|------------------|
| Número entero positivo | `isdigit()` y `>= 0` | "⚠️ Debe ser un número entero mayor o igual a 0." |
| Título | `strip() != ""` | "⚠️ El título no puede estar vacío." |
| Opción menú | `isdigit()` y `1-8` | "⚠️ Opción inválida. Ingrese un número del 1 al 8." |
| Préstamo/Devolución | `== "p" or == "d"` | "⚠️ Opción inválida. Debe ser 'P' o 'D'." |

**Prioridad**: Alta
**Complejidad**: 2/5
**Implementación**: Funciones `pedir_entero_positivo()` y `pedir_titulo()` (líneas 16-28)

---

## Mapeo de Historias a Funcionalidades

### Matriz de Trazabilidad

| Historia | Opción Menú | Función Principal | Módulo |
|----------|-------------|-------------------|--------|
| HU-01 | 1 | `ingresar_titulos()` | Operaciones |
| HU-02 | 2 | `ingresar_ejemplares()` | Operaciones |
| HU-03 | 3 | `mostrar_catalogo()` | Operaciones |
| HU-04 | 4 | `consultar_disponibilidad()` | Operaciones |
| HU-05 | 5 | `listar_agotados()` | Operaciones |
| HU-06 | 6 | `agregar_titulo()` | Operaciones |
| HU-07 | 7 | `actualizar_ejemplares()` (P) | Operaciones |
| HU-08 | 7 | `actualizar_ejemplares()` (D) | Operaciones |
| HU-09 | - | `cargar_catalogo()` / `guardar_catalogo()` | Persistencia |
| HU-10 | - | `pedir_entero_positivo()` / `pedir_titulo()` | Validación |

---

## Flujos de Usuario Completos

### Flujo 1: Carga Inicial del Sistema

1. Bibliotecario inicia el sistema por primera vez
2. Sistema carga catálogo vacío
3. Bibliotecario selecciona Opción 1 (Ingresar títulos)
4. Ingresa 5 libros con sus cantidades
5. Sistema guarda en CSV
6. Bibliotecario selecciona Opción 3 (Mostrar catálogo)
7. Verifica que todos los libros están correctamente registrados

### Flujo 2: Operación de Préstamo Típica

1. Usuario solicita libro al bibliotecario
2. Bibliotecario selecciona Opción 4 (Consultar disponibilidad)
3. Verifica que hay stock disponible
4. Bibliotecario selecciona Opción 7 (Actualizar ejemplares)
5. Ingresa título y selecciona P (Préstamo)
6. Sistema decrementa stock y confirma
7. Bibliotecario entrega libro al usuario

### Flujo 3: Reposición de Stock

1. Biblioteca recibe nuevos ejemplares
2. Bibliotecario selecciona Opción 2 (Ingresar ejemplares)
3. Ingresa título existente y cantidad recibida
4. Sistema actualiza stock
5. Bibliotecario selecciona Opción 5 (Listar agotados)
6. Verifica que el título ya no aparece como agotado

### Flujo 4: Identificación de Necesidades de Compra

1. Bibliotecario inicia jornada
2. Selecciona Opción 5 (Listar agotados)
3. Identifica títulos populares sin stock
4. Genera lista de compra para reponer
5. Registra nuevas adquisiciones con Opción 1 o 2

---

## Escenarios de Error Comunes

### Escenario 1: Intento de Préstamo sin Stock

**DADO** que un libro tiene 0 ejemplares
**CUANDO** un bibliotecario intenta registrar préstamo
**ENTONCES** el sistema muestra "❌ No hay ejemplares disponibles para préstamo"
**Y** el stock permanece en 0

### Escenario 2: Ingreso de Título Duplicado

**DADO** que "Harry Potter" ya existe en el catálogo
**CUANDO** intento agregar "HARRY POTTER" (mayúsculas diferentes)
**ENTONCES** el sistema detecta duplicado mediante normalización
**Y** rechaza la operación

### Escenario 3: Búsqueda con Espacios Extras

**DADO** que "El Aleph" existe en el catálogo
**CUANDO** busco "  el   aleph  " (espacios extras)
**ENTONCES** el sistema normaliza y encuentra el libro
**Y** muestra el título original correcto

### Escenario 4: Entrada Numérica Inválida

**DADO** que el sistema solicita cantidad de ejemplares
**CUANDO** ingreso "abc"
**ENTONCES** el sistema muestra "⚠️ Debe ser un número entero mayor o igual a 0"
**Y** vuelve a solicitar la entrada

---

## Glosario de Términos

- **Catálogo**: Colección completa de libros registrados en el sistema
- **Ejemplar**: Copia física individual de un libro
- **Stock/Disponibilidad**: Cantidad de ejemplares disponibles para préstamo
- **Título**: Nombre del libro (identificador único)
- **Préstamo**: Operación que decrementa stock cuando un usuario retira libro
- **Devolución**: Operación que incrementa stock cuando un usuario retorna libro
- **Agotado**: Libro con 0 ejemplares disponibles
- **Normalización**: Proceso de estandarizar texto (minúsculas, sin espacios extras)
- **Persistencia**: Almacenamiento permanente de datos en archivo CSV

---

## Notas para Estudiantes

### Valor de las Historias de Usuario

Las historias de usuario te ayudan a:
1. **Entender el "por qué"** detrás de cada funcionalidad
2. **Identificar casos límite** que debes manejar
3. **Validar tu implementación** comparando con criterios de aceptación
4. **Diseñar pruebas** basadas en escenarios reales

### Cómo Usar Este Documento

1. **Antes de codificar**: Lee las historias para entender requisitos
2. **Durante el desarrollo**: Usa criterios de aceptación como checklist
3. **Al probar**: Verifica cada escenario descrito
4. **En la documentación**: Referencia historias en comentarios de código

### Relación con el Código

Cada historia está mapeada a:
- Una o más funciones en `examen2.py`
- Una opción específica del menú
- Validaciones y reglas de negocio implementadas

---

**Última Actualización**: 2025
**Versión del Documento**: 1.0
**Historias Totales**: 10
**Prioridad Alta**: 8 historias
**Prioridad Media**: 2 historias
