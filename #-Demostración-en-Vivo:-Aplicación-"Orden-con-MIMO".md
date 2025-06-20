## Objetivo de la Demostración

Demostrar el funcionamiento completo de la aplicación "Orden con MIMO", desde el arranque de servicios y el CRUD con Postman (mostrando el uso de la API REST), hasta la persistencia de datos en H2 Console y la visualización final en la interfaz de usuario.

## 1. Preparación Inicial del Entorno
```bash
mvn spring-boot:run
```

### Base de Datos H2
```
SELECT * FROM usuarios;
SELECT * FROM espacio;
SELECT * FROM tarea; -- Debe estar vacía inicialmente
```

## 2. Demostración del CRUD con Postman (La API REST en Acción)

### Preparación en Postman


### 2.1. C - Crear una Tarea (POST)
**Petición (Ejemplo MIRATE):**
- **Método:** POST
- **URL:** `http://localhost:8082/api/tareas`
- **Headers:** `Content-Type: application/json`
- **Body (raw, JSON):**

```json
{
    "nombre": "Sesión de yoga matutina",
    "descripcion": "Practicar 20 minutos de yoga para comenzar el día con energía y mindfulness",
    "completada": false,
    "categoria": "MIRATE",
    "fechaLimite": "2025-06-21",
    "espacioId": 1,
    "usuarioId": 1
}
```
### 2.2. R - Leer Tareas (GET)

**Petición:**
- **Método:** GET
- **URL:** `http://localhost:8082/api/tareas`

### 2.3. U - Actualizar una Tarea (PUT)

**Petición (Ejemplo: actualizar 'Sesión de yoga matutina' - ID 1):**
- **Método:** PUT
- **URL:** `http://localhost:8082/api/tareas/1` (Reemplazar 1 con el ID real de la tarea)
- **Headers:** `Content-Type: application/json`
- **Body (raw, JSON - ¡Objeto completo con ID y fechaCreacion exacta!):**

```json
{
    "id": 1,
    "nombre": "Sesión de yoga matutina",
    "descripcion": "¡Completada! Realicé 20 minutos de yoga para empezar el día.",
    "completada": true,
    "categoria": "MIRATE",
    "fechaLimite": "2025-06-21",
    "fechaCreacion": "2025-06-20T15:04:30.000",
    "espacioId": 1,
    "usuarioId": 1
}
```

### 2.4. D - Eliminar una Tarea (DELETE)

**Petición (Ejemplo: eliminar la tarea 'Diseñar menú semanal saludable' - ID 2):**
- **Método:** DELETE
- **URL:** `http://localhost:8082/api/tareas/2` (Reemplazar 2 con el ID real de la tarea a eliminar)


## 3. Verificación en H2 Console (La Persistencia de Datos)

> **Contexto:** Se muestra cómo los cambios realizados a través de Postman se reflejan en la base de datos subyacente.

### 3.1. Ver Todas las Tareas (Después del CRUD)


```sql
SELECT
    ID,
    NOMBRE,
    DESCRIPCION,
    CATEGORIA,
    CAST(FECHA_LIMITE AS DATE) AS FECHA_LIMITE,
    CASE WHEN COMPLETADA THEN 'Sí' ELSE 'No' END AS COMPLETADA
FROM tarea
ORDER BY CATEGORIA, NOMBRE;
```

**Acción en Demo:** Ejecutar esta consulta en H2.

```sql
SELECT
    e.NOMBRE AS ESPACIO_MIMO,
    e.COLOR AS COLOR_REPRESENTATIVO,
    COUNT(t.ID) AS TOTAL_TAREAS,
    SUM(CASE WHEN t.COMPLETADA THEN 1 ELSE 0 END) AS TAREAS_COMPLETADAS,
    SUM(CASE WHEN NOT t.COMPLETADA THEN 1 ELSE 0 END) AS TAREAS_PENDIENTES
FROM espacio e
LEFT JOIN tarea t ON e.ID = t.ESPACIO_ID
GROUP BY e.ID, e.NOMBRE, e.COLOR
ORDER BY e.ID;
```

**Acción en Demo:** Ejecutar esta consulta en H2.

### 3.3. Ver Tareas Próximas a Vencer (Urgencia MIMO)

```sql
SELECT
    t.NOMBRE AS TAREA,
    t.CATEGORIA AS CATEGORIA_MIMO,
    CAST(t.FECHA_LIMITE AS DATE) AS FECHA_LIMITE,
    CASE WHEN t.COMPLETADA THEN 'Sí' ELSE 'No' END AS COMPLETADA
FROM tarea t
WHERE t.FECHA_LIMITE <= DATEADD('DAY', 3, CURRENT_DATE())
      AND NOT t.COMPLETADA
ORDER BY t.FECHA_LIMITE, t.CATEGORIA;
```

**Acción en Demo:** Ejecutar esta consulta en H2.

## 4. Ver las Vistas (La Experiencia del Usuario)

**Acción:** Mostrar la interfaz principal de la aplicación.

### Explicación Visual
- **Morado** para Mírate
- **Dorado** para Imagina  
- **Naranja** para Muévete
- **Verde** para Ordena

"Esta organización visual es clave para ayudar al usuario a entender y aplicar el método MIMO."

### Funcionalidades de la Interfaz
"Desde aquí, el usuario puede fácilmente:
- **Crear nuevas tareas** [mostrar el botón de crear]
- **Editarlas** [mostrar un click en editar]
- **Marcarlas como completadas** [mostrar el check]
- **Eliminarlas** [mostrar la opción de eliminar]
---

## Recursos Adicionales

### URLs de Referencia
- **Frontend:** http://localhost:8081/
- **Backend API:** http://localhost:8082/api/tareas
- **H2 Console:** http://localhost:8082/h2-console