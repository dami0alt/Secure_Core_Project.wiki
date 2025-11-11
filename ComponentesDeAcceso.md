# BaseDeDades  
`versión 1.0`

Clase de acceso a datos que encapsula operaciones comunes sobre una base de datos SQL Server mediante ADO.NET. Utiliza una cadena de conexión definida en `App.config` bajo el nombre `SecureCoreG2Connection`.

---

## Propiedades y Campos

**'*'** = obligatorio

- *conf: Objeto `ConnectionStringSettings` que obtiene la cadena de conexión desde el archivo de configuración.
- *cnx: Cadena de conexión (`string`) extraída de `conf`.
- *cnn: Objeto `SqlConnection` utilizado para abrir y cerrar la conexión a la base de datos.
- adapter: Adaptador de datos (`SqlDataAdapter`) para ejecutar consultas y llenar `DataSet`.

> Nota: Todos los métodos abren y cierran la conexión automáticamente. No es necesario gestionarla externamente.

---

## Métodos Públicos

### **BaseDeDades()**
Constructor. Llama automáticamente a `Connectar()` para inicializar la conexión.

---

### **Connectar()**
Inicializa la conexión a la base de datos leyendo la cadena desde `App.config`.

---

### **PortarTaula(string NomTaula)**
Devuelve un `DataSet` con todos los registros de la tabla especificada.

- **Parámetros**:  
  - `NomTaula`: nombre de la tabla a consultar.

---

### **PortarPerConsulta(string consultaSql)**
Ejecuta una consulta SQL y devuelve un `DataSet`.

- **Parámetros**:  
  - `consultaSql`: consulta SQL completa.

---

### **PortarPerConsulta(string consultaSql, string nomTabla)**
Igual que el anterior, pero permite nombrar la tabla dentro del `DataSet`.

- **Parámetros**:  
  - `consultaSql`: consulta SQL.  
  - `nomTabla`: nombre de la tabla en el `DataSet`.

---

### **Actualitzar(string consultaSqlOG, DataSet dataSet)**
Actualiza la base de datos con los cambios realizados en el `DataSet`.

- **Parámetros**:  
  - `consultaSqlOG`: consulta SQL base para generar los comandos de actualización.  
  - `dataSet`: conjunto de datos con cambios.

---

### **PortarDataTable(string consultaSql)**
Ejecuta una consulta SQL y devuelve un `DataTable` con los resultados.

- **Parámetros**:  
  - `consultaSql`: consulta SQL.

---

### **AfegirDataTable(string consultaSql, DataSet dataSet)**
Agrega los resultados de una consulta al `DataSet` existente.

- **Parámetros**:  
  - `consultaSql`: consulta SQL.  
  - `dataSet`: conjunto de datos al que se agregará la nueva tabla.

---

### **Executa(string querySQL)**
Ejecuta una consulta SQL sin retorno (por ejemplo, `INSERT`, `UPDATE`, `DELETE`).

- **Parámetros**:  
  - `querySQL`: consulta SQL a ejecutar.

---

## Consideraciones

- Todas las conexiones se abren y cierran automáticamente dentro de cada método.
- No se implementa manejo de errores (try-catch), por lo que se recomienda envolver las llamadas en bloques de control desde el exterior.
- El uso de `SqlCommandBuilder` en `Actualitzar()` permite generar automáticamente los comandos `INSERT`, `UPDATE` y `DELETE`.
