 Guía de Implementación del Workflow n8n para Corrección Automática

## Descripción General

Este documento explica cómo implementar un sistema de corrección automática de proyectos de programación usando n8n y la rúbrica en formato JSON.

---

## Tabla de Contenidos

1. [Prerequisitos](#prerequisitos)
2. [Arquitectura del Workflow](#arquitectura-del-workflow)
3. [Configuración Paso a Paso](#configuración-paso-a-paso)
4. [Nodos del Workflow](#nodos-del-workflow)
5. [Código de Ejemplo para Nodos](#código-de-ejemplo-para-nodos)
6. [Casos de Uso](#casos-de-uso)
7. [Troubleshooting](#troubleshooting)

---

## Prerequisitos

### Software Requerido

- **n8n**: Versión 1.0+ instalada (self-hosted o cloud)
- **Python**: 3.10+ instalado en el servidor que ejecuta n8n
- **Node.js**: Para ejecutar n8n
- **Git** (opcional): Para versionado de workflows

### Conocimientos Necesarios

- Conocimientos básicos de n8n
- JavaScript/Node.js para nodos de código
- Expresiones regulares (regex)
- Python básico

### Archivos Necesarios

- `rubrica_n8n.json` - Rúbrica de evaluación estructurada
- Archivos `.py` de estudiantes para evaluar
- `catalogo_biblioteca.csv` (se genera automáticamente)

---

## Arquitectura del Workflow

### Flujo General

```
┌─────────────────┐
│  1. Trigger     │  ← Webhook/File Watcher/Manual
│  (Recibir .py)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  2. Leer        │  ← Lee contenido del archivo Python
│  Archivo        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3. Cargar      │  ← Carga rubrica_n8n.json
│  Rúbrica JSON   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  4. Validar     │  ← Verifica restricciones (lambda, try, class, etc.)
│  Restricciones  │  ← Aplica penalizaciones si detecta violaciones
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  5. Análisis    │  ← Cuenta funciones, busca patrones
│  Estático       │  ← Verifica uso de match, while, etc.
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  6. Tests       │  ← Ejecuta el programa con inputs simulados
│  Funcionales    │  ← Verifica funcionamiento correcto
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  7. Calcular    │  ← Suma puntajes de todos los criterios
│  Puntajes       │  ← Aplica penalizaciones
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  8. Generar     │  ← Crea reporte detallado con retroalimentación
│  Reporte        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  9. Enviar      │  ← Email/Slack/Discord/Guardar en DB
│  Resultados     │
└─────────────────┘
```

---

## Configuración Paso a Paso

### Paso 1: Importar Workflow Base

1. Abrir n8n
2. Crear nuevo workflow
3. Nombrar: "Corrección Automática - Biblioteca"

### Paso 2: Configurar Variables de Entorno

En n8n, configurar las siguientes variables:

```json
{
  "PYTHON_PATH": "/usr/bin/python3",
  "RUBRICA_PATH": "/path/to/rubrica_n8n.json",
  "TEMP_DIR": "/tmp/evaluaciones",
  "EMAIL_SMTP": "smtp.gmail.com",
  "EMAIL_FROM": "profesor@universidad.edu"
}
```

### Paso 3: Crear Estructura de Carpetas

```bash
mkdir -p /tmp/evaluaciones/{estudiantes,resultados}
```

---

## Nodos del Workflow

### Nodo 1: Trigger - Webhook

**Tipo**: Webhook
**Nombre**: "Recibir Código Python"

**Configuración**:
- HTTP Method: POST
- Path: `/evaluar-proyecto`
- Response Mode: When Last Node Finishes
- Binary Data: Habilitado

**JSON de Entrada Esperado**:
```json
{
  "estudiante": {
    "nombre": "Juan Pérez",
    "matricula": "2024001",
    "email": "juan.perez@universidad.edu"
  },
  "archivo_nombre": "examen2.py",
  "archivo_contenido": "# código Python aquí..."
}
```

**Alternativa**: File Watcher
```json
{
  "tipo": "File Watcher",
  "directorio": "/tmp/evaluaciones/estudiantes",
  "patron": "*.py",
  "accion": "on_create"
}
```

---

### Nodo 2: Code - Leer Archivo Python

**Tipo**: Code (JavaScript)
**Nombre**: "Leer y Parsear Código"

**Código**:
```javascript
// Obtener datos del trigger
const estudiante = $input.item.json.estudiante;
const codigo = $input.item.json.archivo_contenido;

// Separar en líneas para análisis
const lineas = codigo.split('\n');

// Retornar datos estructurados
return {
  json: {
    estudiante: estudiante,
    codigo_completo: codigo,
    lineas: lineas,
    num_lineas: lineas.length,
    timestamp: new Date().toISOString()
  }
};
```

---

### Nodo 3: Read File - Cargar Rúbrica

**Tipo**: Read Binary File
**Nombre**: "Cargar Rúbrica JSON"

**Configuración**:
- File Path: `{{$env.RUBRICA_PATH}}`
- Output Binary Data: No
- Output Type: JSON

**Seguido por nodo Code para parsear**:
```javascript
const rubrica = JSON.parse($input.item.json.data);

return {
  json: {
    ...($input.all()[0].json), // Mantener datos del nodo anterior
    rubrica: rubrica
  }
};
```

---

### Nodo 4: Code - Validar Restricciones

**Tipo**: Code (JavaScript)
**Nombre**: "Validar Restricciones Obligatorias"

**Código Completo**:
```javascript
const codigo = $input.item.json.codigo_completo;
const rubrica = $input.item.json.rubrica;
const restricciones = rubrica.restricciones_obligatorias.items;

let penalizaciones = [];
let puntaje_penalizacion = 0;

// Iterar sobre cada restricción
for (const restriccion of restricciones) {
  let violacion = false;

  if (restriccion.tipo_busqueda === 'keyword') {
    // Búsqueda simple de palabra clave
    violacion = codigo.includes(restriccion.pattern_busqueda);
  }
  else if (restriccion.tipo_busqueda === 'regex') {
    // Búsqueda con expresión regular
    const regex = new RegExp(restriccion.pattern_busqueda, 'gm');
    violacion = regex.test(codigo);
  }

  // Si es obligatorio y NO se encuentra, es violación
  if (restriccion.es_obligatorio && !violacion) {
    penalizaciones.push({
      id: restriccion.id,
      nombre: restriccion.nombre,
      mensaje: restriccion.mensaje,
      penalizacion: restriccion.penalizacion
    });
    puntaje_penalizacion += restriccion.penalizacion;
  }
  // Si está prohibido y SÍ se encuentra, es violación
  else if (!restriccion.es_obligatorio && violacion) {
    penalizaciones.push({
      id: restriccion.id,
      nombre: restriccion.nombre,
      mensaje: restriccion.mensaje,
      penalizacion: restriccion.penalizacion
    });
    puntaje_penalizacion += restriccion.penalizacion;
  }
}

return {
  json: {
    ...($input.item.json),
    penalizaciones: penalizaciones,
    puntaje_penalizacion: puntaje_penalizacion,
    restricciones_evaluadas: restricciones.length
  }
};
```

---

### Nodo 5: Code - Análisis Estático

**Tipo**: Code (JavaScript)
**Nombre**: "Análisis Estático del Código"

**Código Completo**:
```javascript
const codigo = $input.item.json.codigo_completo;
const rubrica = $input.item.json.rubrica;
const criterios = rubrica.criterios_evaluacion;

let resultados_analisis = [];
let puntaje_total_estatico = 0;

// Iterar sobre cada criterio
for (const criterio of criterios) {
  let puntaje_criterio = 0;
  let detalles_subcategorias = [];

  // Iterar sobre subcategorías
  if (criterio.subcategorias) {
    for (const subcat of criterio.subcategorias) {
      let puntaje_subcat = 0;
      let validaciones_pasadas = [];

      // Ejecutar validaciones automáticas
      if (subcat.validaciones_automaticas) {
        for (const validacion of subcat.validaciones_automaticas) {
          let resultado = false;

          switch (validacion.tipo) {
            case 'regex':
              const regex = new RegExp(validacion.pattern, 'gm');
              resultado = regex.test(codigo);
              break;

            case 'function_exists':
              const funcName = validacion.function_name;
              const funcRegex = new RegExp(`def\\s+${funcName}\\s*\\(`, 'gm');
              resultado = funcRegex.test(codigo);
              break;

            case 'count_functions':
              const funcRegex2 = /def\s+\w+\s*\(/gm;
              const matches = codigo.match(funcRegex2);
              const numFunctions = matches ? matches.length : 0;
              resultado = numFunctions >= (validacion.min_esperado || 0);
              if (resultado && validacion.puntaje_por_funcion) {
                puntaje_subcat += Math.min(
                  numFunctions * validacion.puntaje_por_funcion,
                  validacion.max_puntaje || validacion.puntaje_por_funcion * numFunctions
                );
              }
              break;

            case 'regex_count':
              const regexCount = new RegExp(validacion.pattern, 'gm');
              const matchesCount = codigo.match(regexCount);
              const count = matchesCount ? matchesCount.length : 0;
              resultado = count >= (validacion.min_esperado || 0);
              break;

            case 'regex_anti_pattern':
              const antiRegex = new RegExp(validacion.pattern, 'gm');
              const antiMatches = codigo.match(antiRegex);
              const antiCount = antiMatches ? antiMatches.length : 0;
              if (antiCount > 0 && validacion.penalizacion_por_ocurrencia) {
                puntaje_subcat += antiCount * validacion.penalizacion_por_ocurrencia;
              }
              resultado = antiCount === 0;
              break;
          }

          if (resultado && validacion.puntaje_si_cumple) {
            puntaje_subcat += validacion.puntaje_si_cumple;
          }

          validaciones_pasadas.push({
            descripcion: validacion.descripcion,
            resultado: resultado,
            puntaje: validacion.puntaje_si_cumple || 0
          });
        }
      }

      // Limitar al puntaje máximo de la subcategoría
      puntaje_subcat = Math.min(puntaje_subcat, subcat.puntaje_maximo);
      puntaje_criterio += puntaje_subcat;

      detalles_subcategorias.push({
        id: subcat.id,
        nombre: subcat.nombre,
        puntaje_obtenido: puntaje_subcat,
        puntaje_maximo: subcat.puntaje_maximo,
        validaciones: validaciones_pasadas
      });
    }
  }

  // Limitar al puntaje máximo del criterio
  puntaje_criterio = Math.min(puntaje_criterio, criterio.puntaje_maximo);
  puntaje_total_estatico += puntaje_criterio;

  resultados_analisis.push({
    id: criterio.id,
    nombre: criterio.nombre,
    puntaje_obtenido: puntaje_criterio,
    puntaje_maximo: criterio.puntaje_maximo,
    subcategorias: detalles_subcategorias
  });
}

return {
  json: {
    ...($input.item.json),
    resultados_analisis_estatico: resultados_analisis,
    puntaje_analisis_estatico: puntaje_total_estatico
  }
};
```

---

### Nodo 6: Execute Command - Tests Funcionales

**Tipo**: Execute Command
**Nombre**: "Ejecutar Tests Funcionales"

**Configuración**:
- Command: `python3`
- Arguments: Ver código abajo

**Código del Nodo Code Previo** (para preparar archivo de test):
```javascript
const codigo = $input.item.json.codigo_completo;
const estudiante = $input.item.json.estudiante;
const rubrica = $input.item.json.rubrica;
const tests = rubrica.tests_ejecucion.test_cases;

// Guardar código en archivo temporal
const fs = require('fs');
const path = require('path');
const { exec } = require('child_process');
const util = require('util');
const execPromise = util.promisify(exec);

const tempDir = process.env.TEMP_DIR || '/tmp/evaluaciones';
const estudianteDir = path.join(tempDir, estudiante.matricula);

// Crear directorio si no existe
if (!fs.existsSync(estudianteDir)) {
  fs.mkdirSync(estudianteDir, { recursive: true });
}

const codigoPath = path.join(estudianteDir, 'examen2.py');
fs.writeFileSync(codigoPath, codigo);

// Preparar tests
let resultados_tests = [];

// Ejecutar cada test
for (const test of tests) {
  if (test.entrada_simulada) {
    // Crear archivo de entrada simulada
    const inputPath = path.join(estudianteDir, `input_${test.id}.txt`);
    fs.writeFileSync(inputPath, test.entrada_simulada.join('\n'));

    try {
      // Ejecutar con timeout de 30 segundos
      const { stdout, stderr } = await execPromise(
        `cd ${estudianteDir} && timeout 30 python3 examen2.py < input_${test.id}.txt`,
        { maxBuffer: 1024 * 1024 }
      );

      // Validar resultado
      let test_pasa = false;
      if (test.validacion) {
        test_pasa = stdout.includes(test.validacion);
      }

      resultados_tests.push({
        id: test.id,
        nombre: test.nombre,
        resultado: test_pasa ? 'PASS' : 'FAIL',
        puntaje: test_pasa ? (test.puntaje_si_pasa || 0) : 0,
        stdout: stdout.substring(0, 500), // Limitar output
        stderr: stderr.substring(0, 500)
      });
    } catch (error) {
      resultados_tests.push({
        id: test.id,
        nombre: test.nombre,
        resultado: 'ERROR',
        puntaje: 0,
        error: error.message
      });
    }
  }
}

// Calcular puntaje total de tests
const puntaje_tests = resultados_tests.reduce((sum, test) => sum + test.puntaje, 0);

return {
  json: {
    ...($input.item.json),
    resultados_tests_funcionales: resultados_tests,
    puntaje_tests_funcionales: puntaje_tests,
    codigo_path: codigoPath
  }
};
```

**Nota**: Este nodo requiere que n8n tenga permisos para ejecutar Python y crear archivos temporales.

---

### Nodo 7: Code - Calcular Puntaje Final

**Tipo**: Code (JavaScript)
**Nombre**: "Calcular Puntaje Total"

**Código**:
```javascript
const data = $input.item.json;

// Sumar todos los puntajes
const puntaje_estatico = data.puntaje_analisis_estatico || 0;
const puntaje_tests = data.puntaje_tests_funcionales || 0;
const penalizaciones = data.puntaje_penalizacion || 0;

// Calcular puntaje bruto
const puntaje_bruto = puntaje_estatico + puntaje_tests;

// Aplicar penalizaciones
const puntaje_final = Math.max(0, puntaje_bruto + penalizaciones); // penalizaciones son negativas

// Calcular calificación (escala 0-10)
let calificacion = 0;
if (puntaje_final >= 95) calificacion = 10.0;
else if (puntaje_final >= 90) calificacion = 9.5;
else if (puntaje_final >= 85) calificacion = 9.0;
else if (puntaje_final >= 80) calificacion = 8.5;
else if (puntaje_final >= 75) calificacion = 8.0;
else if (puntaje_final >= 70) calificacion = 7.5;
else if (puntaje_final >= 60) calificacion = 6.0 + (puntaje_final - 60) * 0.1;
else if (puntaje_final >= 50) calificacion = 5.0 + (puntaje_final - 50) * 0.1;
else calificacion = puntaje_final * 0.05;

// Determinar estado
const estado = puntaje_final >= 60 ? 'APROBADO' : 'REPROBADO';

return {
  json: {
    ...data,
    evaluacion_final: {
      puntaje_bruto: puntaje_bruto,
      penalizaciones_aplicadas: penalizaciones,
      puntaje_final: puntaje_final,
      calificacion: calificacion.toFixed(1),
      estado: estado,
      fecha_evaluacion: new Date().toISOString()
    }
  }
};
```

---

### Nodo 8: Code - Generar Reporte

**Tipo**: Code (JavaScript)
**Nombre**: "Generar Reporte Detallado"

**Código**:
```javascript
const data = $input.item.json;
const estudiante = data.estudiante;
const evaluacion = data.evaluacion_final;
const analisis = data.resultados_analisis_estatico;
const tests = data.resultados_tests_funcionales;
const penalizaciones = data.penalizaciones;

// Generar reporte en formato Markdown
let reporte = `# Reporte de Evaluación - Sistema de Gestión de Biblioteca

## Información del Estudiante
- **Nombre**: ${estudiante.nombre}
- **Matrícula**: ${estudiante.matricula}
- **Fecha de Evaluación**: ${new Date(evaluacion.fecha_evaluacion).toLocaleString('es-ES')}

## Resultado Final
- **Puntaje Total**: ${evaluacion.puntaje_final}/100
- **Calificación**: ${evaluacion.calificacion}/10.0
- **Estado**: ${evaluacion.estado}

---

## Detalle de Evaluación

### Restricciones Técnicas
`;

if (penalizaciones && penalizaciones.length > 0) {
  reporte += `\n⚠️ **Se encontraron ${penalizaciones.length} violaciones de restricciones**:\n\n`;
  for (const pen of penalizaciones) {
    reporte += `- **${pen.nombre}** (${pen.penalizacion} pts): ${pen.mensaje}\n`;
  }
} else {
  reporte += `\n✅ **No se encontraron violaciones de restricciones**\n`;
}

reporte += `\n### Análisis Estático del Código\n\n`;

for (const criterio of analisis) {
  const porcentaje = ((criterio.puntaje_obtenido / criterio.puntaje_maximo) * 100).toFixed(0);
  reporte += `#### ${criterio.nombre}\n`;
  reporte += `- **Puntaje**: ${criterio.puntaje_obtenido}/${criterio.puntaje_maximo} (${porcentaje}%)\n\n`;

  if (criterio.subcategorias) {
    for (const sub of criterio.subcategorias) {
      reporte += `  - **${sub.nombre}**: ${sub.puntaje_obtenido}/${sub.puntaje_maximo}\n`;
    }
  }
  reporte += `\n`;
}

reporte += `### Tests Funcionales\n\n`;

if (tests && tests.length > 0) {
  const tests_pasados = tests.filter(t => t.resultado === 'PASS').length;
  reporte += `**Tests Pasados**: ${tests_pasados}/${tests.length}\n\n`;

  for (const test of tests) {
    const emoji = test.resultado === 'PASS' ? '✅' : '❌';
    reporte += `${emoji} **${test.nombre}**: ${test.resultado}\n`;
    if (test.error) {
      reporte += `  - Error: ${test.error}\n`;
    }
  }
} else {
  reporte += `No se ejecutaron tests funcionales.\n`;
}

reporte += `\n---

## Retroalimentación

`;

// Generar retroalimentación basada en puntaje
if (evaluacion.puntaje_final >= 90) {
  reporte += `### ¡Excelente trabajo!

Tu código cumple con todos los requisitos y demuestra dominio de los conceptos evaluados.

**Fortalezas destacadas**:
- Implementación correcta de todas las funcionalidades
- Código bien estructurado y modular
- Validaciones robustas
- Persistencia de datos implementada correctamente

**Sugerencias para seguir mejorando**:
- Considera agregar más comentarios explicativos en secciones complejas
- Explora patrones de diseño más avanzados
`;
} else if (evaluacion.puntaje_final >= 70) {
  reporte += `### Buen trabajo

Tu código funciona correctamente y cumple con la mayoría de los requisitos.

**Áreas a fortalecer**:
`;
  // Identificar áreas débiles
  for (const criterio of analisis) {
    const porcentaje = (criterio.puntaje_obtenido / criterio.puntaje_maximo) * 100;
    if (porcentaje < 70) {
      reporte += `- **${criterio.nombre}**: Revisar y mejorar esta área\n`;
    }
  }
} else if (evaluacion.puntaje_final >= 60) {
  reporte += `### Aprobado con observaciones

Tu código cumple con los requisitos mínimos, pero hay áreas importantes que mejorar.

**Problemas identificados**:
`;
  for (const criterio of analisis) {
    const porcentaje = (criterio.puntaje_obtenido / criterio.puntaje_maximo) * 100;
    if (porcentaje < 60) {
      reporte += `- **${criterio.nombre}**: Requiere mejoras significativas\n`;
    }
  }

  reporte += `\n**Recomendaciones**:
- Revisar la documentación del proyecto
- Estudiar los ejemplos proporcionados
- Practicar las áreas débiles identificadas
`;
} else {
  reporte += `### Necesita mejoras importantes

Tu código no alcanza los requisitos mínimos para aprobar.

**Problemas críticos**:
`;
  for (const criterio of analisis) {
    const porcentaje = (criterio.puntaje_obtenido / criterio.puntaje_maximo) * 100;
    if (porcentaje < 50) {
      reporte += `- **${criterio.nombre}**: No cumple con los requisitos\n`;
    }
  }

  if (penalizaciones && penalizaciones.length > 0) {
    reporte += `\n**Restricciones violadas**: Se encontraron violaciones que resultaron en penalizaciones.\n`;
  }

  reporte += `\n**Acción requerida**:
- Revisar completamente los requisitos del proyecto
- Consultar con el profesor para aclarar dudas
- Estudiar los conceptos fundamentales que se están evaluando
- Practicar con ejercicios similares antes de reintentar
`;
}

reporte += `\n---

*Evaluación generada automáticamente por el Sistema de Corrección n8n*
*Para consultas, contactar al profesor*
`;

// Generar también reporte en JSON
const reporte_json = {
  estudiante: estudiante,
  evaluacion: evaluacion,
  analisis_detallado: analisis,
  tests: tests,
  penalizaciones: penalizaciones
};

return {
  json: {
    ...data,
    reporte_markdown: reporte,
    reporte_json: reporte_json
  }
};
```

---

### Nodo 9: Send Email - Enviar Resultados

**Tipo**: Send Email
**Nombre**: "Enviar Reporte al Estudiante"

**Configuración**:
- From: `{{$env.EMAIL_FROM}}`
- To: `{{$json.estudiante.email}}`
- Subject: `Resultados de Evaluación - Proyecto Biblioteca [{{$json.evaluacion_final.estado}}]`
- Email Type: Text
- Text: `{{$json.reporte_markdown}}`

**Alternativas**:
- **Slack**: Enviar a canal del curso
- **Discord**: Bot de notificaciones
- **Google Sheets**: Guardar resultados
- **Database**: Almacenar en PostgreSQL/MongoDB

---

## Código de Ejemplo para Nodos

### Ejemplo Completo de Validación de una Restricción

```javascript
// Validar que NO se use lambda
function validarSinLambda(codigo) {
  const regex = /lambda\s+/g;
  const matches = codigo.match(regex);

  if (matches && matches.length > 0) {
    return {
      violacion: true,
      mensaje: `Se encontraron ${matches.length} usos de lambda (prohibido)`,
      penalizacion: -10,
      detalles: matches
    };
  }

  return {
    violacion: false,
    mensaje: "No se encontró uso de lambda",
    penalizacion: 0
  };
}

// Uso
const resultado = validarSinLambda($input.item.json.codigo_completo);
```

### Ejemplo de Contar Funciones

```javascript
function contarFunciones(codigo) {
  const regex = /def\s+(\w+)\s*\(/g;
  const funciones = [];
  let match;

  while ((match = regex.exec(codigo)) !== null) {
    funciones.push(match[1]); // Nombre de la función
  }

  return {
    cantidad: funciones.length,
    nombres: funciones
  };
}

// Uso
const resultado = contarFunciones($input.item.json.codigo_completo);
// resultado = { cantidad: 12, nombres: ['main', 'cargar_catalogo', ...] }
```

### Ejemplo de Test Funcional Simulado

```javascript
// Simular ejecución con input
async function ejecutarTest(codigoPath, inputs) {
  const { exec } = require('child_process');
  const fs = require('fs');

  // Crear archivo de entrada
  const inputFile = '/tmp/test_input.txt';
  fs.writeFileSync(inputFile, inputs.join('\n'));

  return new Promise((resolve, reject) => {
    exec(`python3 ${codigoPath} < ${inputFile}`,
         { timeout: 30000 },
         (error, stdout, stderr) => {
      if (error) {
        resolve({ success: false, error: error.message });
      } else {
        resolve({ success: true, output: stdout, stderr: stderr });
      }
    });
  });
}

// Uso
const resultado = await ejecutarTest(
  '/tmp/examen2.py',
  ['1', '2', 'Harry Potter', '3', '1984', '5', '8']
);
```

---

## Casos de Uso

### Caso 1: Evaluación Individual al Entregar

**Trigger**: Estudiante sube archivo a plataforma web

**Flujo**:
1. Webhook recibe archivo
2. Evaluación automática se ejecuta
3. Estudiante recibe resultados inmediatos por email
4. Profesor recibe notificación con resumen

### Caso 2: Evaluación Masiva de Exámenes

**Trigger**: Profesor carga carpeta con múltiples archivos

**Flujo**:
1. File Watcher detecta nuevos archivos
2. Loop sobre cada archivo
3. Evaluación paralela de todos los estudiantes
4. Generación de reporte consolidado
5. Exportación a Excel/Google Sheets

### Caso 3: Evaluación en Tiempo Real Durante Examen

**Trigger**: Estudiantes trabajan en plataforma online

**Flujo**:
1. Autosave cada 5 minutos
2. Validación de restricciones en tiempo real
3. Alertas si se detectan violaciones
4. Evaluación final al terminar tiempo

---

## Troubleshooting

### Problema: n8n no puede ejecutar Python

**Solución**:
```bash
# Verificar que Python está en el PATH
which python3

# Dar permisos a n8n
sudo usermod -aG sudo n8n

# O ejecutar n8n con permisos necesarios
```

### Problema: Timeout en tests funcionales

**Solución**:
```javascript
// Aumentar timeout en Execute Command
exec(`timeout 60 python3 ${codigoPath}`, ...);

// O en código
{ timeout: 60000 } // 60 segundos
```

### Problema: Regex no detecta patrones

**Solución**:
```javascript
// Asegurarse de usar flags correctos
const regex = new RegExp(pattern, 'gm'); // g = global, m = multiline

// Para detectar lambda:
const regexLambda = /lambda\s+[\w,\s]*:/gm;

// Para detectar class:
const regexClass = /^class\s+\w+/gm;
```

### Problema: Memoria insuficiente con muchos estudiantes

**Solución**:
```javascript
// Procesar en lotes
const BATCH_SIZE = 10;
const estudiantes = [...]; // Array de estudiantes

for (let i = 0; i < estudiantes.length; i += BATCH_SIZE) {
  const batch = estudiantes.slice(i, i + BATCH_SIZE);
  await procesarLote(batch);
  // Esperar entre lotes
  await new Promise(resolve => setTimeout(resolve, 5000));
}
```

---

## Optimizaciones y Mejoras Futuras

### 1. Cache de Resultados

```javascript
// Almacenar hash del código para evitar re-evaluaciones
const crypto = require('crypto');
const hash = crypto.createHash('sha256').update(codigo).digest('hex');

// Verificar si ya fue evaluado
const cacheKey = `eval_${estudiante.matricula}_${hash}`;
// Buscar en Redis/DB
```

### 2. Evaluación Distribuida

```javascript
// Usar múltiples workers de n8n
// Configurar Queue Mode en n8n
// Distribuir carga entre servidores
```

### 3. Machine Learning para Detección

```javascript
// Entrenar modelo para detectar:
// - Código copiado
// - Patrones de trampa
// - Similitud entre entregas
```

### 4. Interfaz Web para Profesores

```javascript
// Dashboard con:
// - Estadísticas de clase
// - Comparación de estudiantes
// - Identificación de problemas comunes
// - Exportación de reportes
```

---

## Recursos Adicionales

### Documentación
- [n8n Docs](https://docs.n8n.io/)
- [n8n Code Node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.code/)
- [Regex Testing](https://regex101.com/)

### Ejemplos de Workflows
- [GitHub n8n workflows](https://github.com/n8n-io/n8n/tree/master/packages/nodes-base/nodes)
- [n8n Community](https://community.n8n.io/)

### Soporte
- Comunidad n8n: https://community.n8n.io/
- Stack Overflow: Tag `n8n`

---

**Última Actualización**: 2025-01-20
**Versión**: 1.0
**Autor**: Sistema de Evaluación Automatizada
