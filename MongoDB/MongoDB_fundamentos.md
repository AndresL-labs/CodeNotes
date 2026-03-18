## 1. Introducción

### ¿Qué es MongoDB?
MongoDB es una base de datos **NoSQL** orientada a **documentos**. A diferencia de las bases de datos relacionales (SQL) que utilizan tablas, filas y columnas, MongoDB almacena la información en estructuras similares a objetos JSON, llamadas **BSON** (Binary JSON).

* **Documento:** Es la unidad básica de datos (equivalente a una "fila" en SQL).
* **Colección:** Un conjunto de documentos (equivalente a una "tabla" en SQL).
* **Esquema Flexible:** No todos los documentos de una colección necesitan tener los mismos campos.

---

### ¿Cuándo usar MongoDB vs. SQL?

La elección depende de la flexibilidad que necesite el proyecto y la estructura de los datos.

| Característica | SQL (Relacional) | MongoDB (NoSQL) |
| :--- | :--- | :--- |
| **Esquema** | **Rígido:** Estructura fija de columnas definida previamente. | **Flexible:** Los documentos pueden evolucionar sin afectar a los anteriores. |
| **Relaciones** | Basado en **JOINs** entre tablas. | Basado en datos **embebidos** (subdocumentos) o referencias. |
| **Escalabilidad** | Vertical (mejorar el servidor actual). | Horizontal (añadir más servidores económicos). |
| **Uso Ideal** | Contabilidad, ERPs, sistemas con datos muy estructurados. | Big Data, Catálogos, Logs e **Integraciones de APIs**. |

---

### Comparación Visual de Estructuras

**En SQL (Tabla de Precios):**
| id | producto | precio | fecha |
| :--- | :--- | :--- | :--- |
| 1 | Papa Capira | 2500 | 2026-03-17 |

**En MongoDB (Documento de Precios):**
```json
{
  "_id": ObjectId("65f1..."),
  "producto": "Papa Capira",
  "precio": 2500,
  "fecha": "2026-03-17T00:00:00Z",
  "metadatos": {
    "origen": "SIPSA",
    "unidad": "kg"
  }
}
```

## 2. Conceptos Básicos

Para entender MongoDB, es útil compararlo con la jerarquía de una base de datos relacional (SQL) que ya conocemos:

| Concepto SQL | Concepto MongoDB | Definición |
| :--- | :--- | :--- |
| **Database** | **Database** | El contenedor de nivel superior para las colecciones. |
| **Tabla** | **Collection** | Un grupo de documentos (similares a una tabla). |
| **Fila/Registro** | **Document** | Un registro individual de datos en formato BSON. |
| **Columna** | **Field** | Un par clave-valor dentro de un documento. |

---

### Database (Base de Datos)
Es el contenedor físico de las colecciones. En tu VS Code, cada elemento bajo la conexión (como `api-integration` o `api-catalog`) es una base de datos independiente con su propio conjunto de archivos en el disco.

### Collection (Colección)
Es un grupo de documentos de MongoDB. Las colecciones no imponen un esquema rígido; sin embargo, en **arquitecturas limpias**, solemos mantener documentos con propósitos similares en la misma colección (ej. todos los precios de SIPSA en `sipsa_prices`).

### Document (Documento)
Es la unidad básica de información. Se estructuran como objetos de **llave-valor**. 
* Pueden contener datos simples (strings, números) o complejos (objetos anidados y arreglos).
* El límite máximo de tamaño de un documento es de **16 MB**.

---

### BSON vs. JSON: ¿Cuál es la diferencia?

Aunque en el Playground de VS Code escribes y ves **JSON**, MongoDB almacena los datos internamente como **BSON**.

| Característica | JSON (JavaScript Object Notation) | BSON (Binary JSON) |
| :--- | :--- | :--- |
| **Formato** | Texto legible para humanos. | Binario (optimizado para la máquina). |
| **Velocidad** | Lento para parsear (leer/escribir). | Muy rápido de escanear y procesar. |
| **Tipos de Datos** | Limitado (String, Number, Boolean). | Extendido (**Date**, **ObjectId**, Decimal128). |
| **Uso** | Intercambio de datos entre Apps/APIs. | Almacenamiento interno de MongoDB. |

> **Dato Clave:** El campo `_id` que ves en tus documentos es un **ObjectId** de BSON. Es un identificador único de 12 bytes que incluye una marca de tiempo (timestamp), lo que permite saber cuándo se creó el registro sin tener un campo "fecha_creacion" explícito.


## 3. Operaciones CRUD

CRUD es el acrónimo de **C**reate, **R**ead, **U**pdate y **D**elete. En MongoDB, estas operaciones se realizan mediante métodos aplicados a una colección.

### 3.1. Create (Crear)
Para insertar documentos, usamos `insertOne` o `insertMany`.

```javascript
// Insertar un solo registro
db.getCollection('sipsa_prices').insertOne({
  producto: "Yuca",
  precio: 1800,
  fecha: new Date()
});

// Insertar varios registros a la vez
db.getCollection('sipsa_prices').insertMany([
  { producto: "Limón", precio: 3000 },
  { producto: "Tomate", precio: 2200 }
]);
```

### 3.2. Read (Leer) - El más usado en Analítica
Es la forma en que extraemos información. El método principal es .find().

- Consultar todo: db.collection.find({})
- Filtrar por campo: db.collection.find({ producto: "Papa Capira" })
- Operadores Lógicos:
  - $gt (Greater than / Mayor que)
  - $lt (Less than / Menor que)
  - $gte / $lte (Mayor o igual / Menor o igual)

```javascript
// Ejemplo: Precios mayores a 2000 pesos
db.getCollection('sipsa_prices').find({ 
  precio: { $gt: 2000 } 
});
```

### 3.3. Update (Actualizar)
Permite modificar documentos existentes. Importante: Siempre usa el operador $set para no borrar el resto de los campos del documento.

```javascript
// Actualizar el precio de un producto específico
db.getCollection('sipsa_prices').updateOne(
  { _id: ObjectId("ID_DEL_DOCUMENTO") }, // Filtro
  { $set: { precio: 2600 } }             // Cambio
);
```

### 3.4. Delete (Borrar)
Elimina documentos de la colección. ⚠️ Usar con extrema precaución en entornos de producción.
```javascript
// Borrar un documento por su ID
db.getCollection('sipsa_prices').deleteOne({ _id: ObjectId("ID_A_BORRAR") });
```

**Pro-Tips para el Playground:**
> Sort: Usa .sort({ campo: 1 }) para orden ascendente y -1 para descendente.
> Limit: Usa .limit(n) para no saturar la memoria de VS Code si la colección tiene millones de datos.
> Count: Usa .countDocuments() para saber cuántos registros hay en total.


```javascript
// Ejemplo Pro: Los 5 precios más caros de SIPSA
db.getCollection('sipsa_prices')
  .find()
  .sort({ precio: -1 })
  .limit(5);
```

## 4. Operadores de Consulta

Los operadores en MongoDB siempre empiezan con el símbolo `$` y nos permiten realizar comparaciones, filtros lógicos y búsquedas en arreglos.

### 4.1. Operadores de Comparación
Son los bloques básicos para filtrar valores numéricos o fechas.

| Operador | Significado | Ejemplo (Precio de Sipsa) |
| :--- | :--- | :--- |
| **$eq** | Igual a (=) | `{ producto: { $eq: "Papa" } }` |
| **$ne** | No igual a (!=) | `{ producto: { $ne: "Yuca" } }` |
| **$gt** | Mayor que (>) | `{ precio: { $gt: 5000 } }` |
| **$gte** | Mayor o igual (>=) | `{ precio: { $gte: 5000 } }` |
| **$lt** | Menor que (<) | `{ precio: { $lt: 2000 } }` |
| **$lte** | Menor o igual (<=) | `{ precio: { $lte: 2000 } }` |
| **$in** | Está en la lista (IN) | `{ producto: { $in: ["Papa", "Arroz"] } }` |
| **$nin** | No está en la lista | `{ producto: { $nin: ["Cebolla"] } }` |

### 4.2. Operadores Lógicos
Sirven para combinar múltiples condiciones en una sola consulta.

* **$and:** Se deben cumplir todas las condiciones (es el valor por defecto si pones varias comas).
* **$or:** Se debe cumplir al menos una de las condiciones.
* **$not:** Invierte el resultado de un operador.

```javascript
// Ejemplo: Buscar productos que sean "Papa" O que cuesten más de 8000
db.getCollection('sipsa_prices').find({
  $or: [
    { producto: "Papa" },
    { precio: { $gt: 8000 } }
  ]
});
```

### 4.3. Operadores de Elementos y Evaluación
Muy útiles para limpiar datos o buscar patrones de texto.

- $exists: Verifica si un campo existe en el documento.
  - { metadatos: { $exists: true } }
- $type: Filtra por el tipo de dato (ej. buscar solo donde el precio sea un número).
- $regex: Búsqueda por expresiones regulares (como el LIKE de SQL).
  - { producto: { $regex: "Arroz", $options: "i" } } -> Busca "Arroz" ignorando mayúsculas.

**Ejemplo Combinado (Query Real)**
Si quisieras buscar precios de Papa que estén entre 2000 y 5000 pesos, registrados hoy:
```javascript
db.getCollection('sipsa_prices').find({
  producto: "Papa",
  precio: { $gte: 2000, $lte: 5000 },
  fecha: { $gte: ISODate("2026-03-17") }
});
```

---

# 5. Framework de Agregación (Aggregation Framework)

El Framework de Agregación es la herramienta más potente para un Data Analyst. Funciona como una **tubería (pipeline)**: los datos entran, pasan por varias etapas de transformación (filtrado, agrupamiento, cálculo) y salen como un resultado procesado.

### 5.1. Etapas principales del Pipeline

| Etapa | Equivalente SQL | Función |
| :--- | :--- | :--- |
| **$match** | WHERE | Filtra los documentos que queremos procesar. |
| **$group** | GROUP BY | Agrupa los documentos y calcula métricas (sumas, promedios). |
| **$project** | SELECT | Elige qué campos mostrar o crea campos calculados. |
| **$sort** | ORDER BY | Ordena los resultados finales. |
| **$limit** | LIMIT | Recorta la cantidad de resultados. |

---

### 5.2. Ejemplo: Promedio de precios por producto

Si quieres saber el precio promedio de cada producto hoy en 'sipsa_prices':


```javascript
db.getCollection("sipsa_prices").aggregate([
  // Etapa 1: Filtrar solo los datos de hoy
  { $match: { fecha: { $gte: ISODate("2026-03-17") } } },

  // Etapa 2: Agrupar por producto y calcular métricas
  { $group: { 
      _id: "$producto", 
      precioPromedio: { $avg: "$precio" },
      totalRegistros: { $sum: 1 }
    } 
  },

  // Etapa 3: Ordenar de mayor a menor precio promedio
  { $sort: { precioPromedio: -1 } }
]);
```

---

### 5.3. Acumuladores comunes en $group

Dentro de la etapa '$group', puedes usar estos operadores para generar tus métricas:
* **$sum**: Suma valores o cuenta registros (usando 1).
* **$avg**: Calcula el promedio.
* **$min / $max**: Encuentra los valores mínimos o máximos del grupo.
* **$push**: Crea un arreglo con todos los valores encontrados en el grupo.

---

### 5.4. El operador $lookup (El "JOIN" de MongoDB)

A veces necesitarás cruzar los precios con información técnica del catálogo. Para eso usamos '$lookup':

```javascript
{
  $lookup: {
    from: "api-catalog",       // Colección con la que queremos unir
    localField: "producto_id", // Campo en la colección actual (sipsa_prices)
    foreignField: "_id",       // Campo en la colección destino (api-catalog)
    as: "detalle_producto"     // Nombre del nuevo campo donde se guardará la unión
  }
}
```

---

> **Tip de Rendimiento:** Siempre coloca el '$match' al principio del pipeline. Esto hace que MongoDB trabaje con menos datos desde el inicio, ahorrando memoria y tiempo de ejecución en los servidores de producción.

---

## 6. Índices y Rendimiento (Performance)

Los índices son estructuras especiales que almacenan una pequeña parte del conjunto de datos de la colección de una forma fácil de recorrer. Sin índices, MongoDB debe realizar un **Collection Scan** (revisar cada documento uno por uno), lo cual es ineficiente en colecciones grandes como 'sipsa_prices'.

### 6.1. ¿Por qué usar Índices?
* **Velocidad:** Una consulta con índice puede ser mil veces más rápida.
* **Eficiencia:** Reduce la carga de CPU y memoria en el servidor de producción.
* **Ordenamiento:** Los índices ayudan a que las operaciones de '$sort' sean casi instantáneas.

### 6.2. Tipos de Índices comunes

| Tipo de Índice | Uso Principal | Ejemplo de Creación |
| :--- | :--- | :--- |
| **Single Field** | Filtrar por un solo campo (ej. producto). | 'db.collection.createIndex({ producto: 1 })' |
| **Compound** | Filtrar por varios campos a la vez (ej. producto + fecha). | 'db.collection.createIndex({ producto: 1, fecha: -1 })' |
| **TTL (Time To Live)** | Borrar documentos automáticamente tras cierto tiempo (ej. logs). | 'db.collection.createIndex({ "createdAt": 1 }, { expireAfterSeconds: 3600 })' |
| **Geospatial** | Consultas por ubicación (latitud/longitud). | 'db.collection.createIndex({ ubicacion: "2dsphere" })' |

---

### 6.3. Cómo saber si tu consulta es eficiente: .explain()

Antes de ejecutar una consulta pesada en producción, puedes agregar '.explain("executionStats")' al final de tu comando en el Playground.

```javascript
db.getCollection("sipsa_prices")
  .find({ producto: "Papa Capira" })
  .explain("executionStats");
```

**¿Qué revisar en el resultado?**
* **stage:** Si dice 'COLLSCAN', significa que no está usando índices (lento). Si dice 'IXSCAN', está usando índices (rápido).
* **nReturned:** Cantidad de documentos encontrados.
* **totalKeysExamined:** Cuántas entradas del índice revisó. Lo ideal es que este número sea cercano a 'nReturned'.

---

### 6.4. Buenas Prácticas para Analistas
1. **Indexar campos de filtro frecuente:** Si siempre filtras por 'producto_id' o 'fecha', esos campos deben tener índice.
2. **Cuidado con el exceso:** Cada índice ocupa espacio en disco y hace que las escrituras (inserts) sean un poco más lentas.
3. **Regla de Oro:** Indexa primero los campos que filtran más datos (mayor selectividad).

---

> **Conclusión de la Guía:** Con estos 6 puntos ya tienes una base sólida para navegar por el ecosistema de datos de MongoDB, desde entender un documento JSON hasta optimizar reportes complejos de analítica.

---

## 7. Ejercicio Práctico: Consulta de Analítica Compleja

### Escenario
Necesitamos un reporte de los lotes de **Aguacate Hass** en la zona de **Antioquia** que tengan una humedad mayor al **60%**, agrupados por municipio, calculando el promedio de producción estimada y mostrando solo aquellos municipios donde el promedio sea mayor a 5 toneladas.

### La Consulta (Pipeline de Agregación)
```javascript
use("agrotech_db");

db.getCollection("monitoreo_lotes").aggregate([
  // PASO 1: Filtrar (Match) por cultivo, ubicación y umbral de humedad
  { 
    $match: { 
      cultivo: "Aguacate Hass",
      departamento: "Antioquia",
      "sensores.humedad": { $gt: 60 },
      estado: { $ne: "Cosechado" } // Que sigan activos
    } 
  },

  // PASO 2: Agrupar (Group) por municipio
  { 
    $group: {
      _id: "$municipio", 
      promedioProduccion: { $avg: "$estimado_toneladas" },
      cantidadLotes: { $sum: 1 },
      maxHumedadRegistrada: { $max: "$sensores.humedad" }
    } 
  },

  // PASO 3: Filtrar grupos (Match post-agrupación)
  // Solo municipios con promedio de producción alto
  { 
    $match: { 
      promedioProduccion: { $gte: 5 } 
    } 
  },

  // PASO 4: Dar formato a la salida (Project)
  { 
    $project: {
      _id: 0, // Ocultar el ID interno de Mongo
      municipio: "$_id",
      produccion_media: { $round: ["$promedioProduccion", 2] },
      lotes_activos: "$cantidadLotes",
      alerta_humedad: "$maxHumedadRegistrada"
    } 
  },

  // PASO 5: Ordenar (Sort) por producción de mayor a menor
  { $sort: { produccion_media: -1 } }
]);
```

---

### Análisis del Código:

1.  **Uso de Objetos Anidados:** Nota cómo accedemos a `sensores.humedad`. En MongoDB usamos el "Dot Notation" (punto) para entrar en subdocumentos.
2.  **Operadores de Acumulación:** Usamos `$avg`, `$sum` y `$max` dentro del mismo `$group` para obtener múltiples métricas en un solo paso.
3.  **Doble $match:** El primero filtra los **datos crudos** (eficiencia). El segundo filtra los **resultados calculados** (lógica de negocio).
4.  **$project con $round:** Es ideal para reportes finales, entregando datos limpios y fáciles de leer en un dashboard o Excel.

---