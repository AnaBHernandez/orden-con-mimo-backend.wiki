# 📚 Estructura del Backend - Orden con MIMO

Este documento describe la estructura y organización del componente backend del proyecto **Orden con MIMO**.

---

## 🌐 Visión General

El backend de **Orden con MIMO** es una aplicación **Spring Boot** que implementa una **API REST** para gestionar tareas y espacios según el método MIMO. Este método, creado por Ana Belén Hernández, se basa en la idea de que _"tu casa es tu mente"_, conectando la organización del espacio físico con el bienestar mental.

---

## 📁 Estructura de Directorios

El backend está organizado por funcionalidades:

- `usuario`: Gestión de usuarios y sus tareas.  
- `espacio`: Gestión de espacios físicos.  
- `seguridad`: Autenticación y autorización.  
- `comun`: Componentes compartidos.  
- `config`: Configuraciones generales.  

---

## 📱 Capas del Backend

### 🎨 Capa de Presentación

- **Endpoints REST**: Donde los usuarios presentan sus peticiones.
- **API REST**: Comunicación entre el cliente y el servidor.

### 💡 Capa de Negocio

- Contiene la lógica de negocio de la aplicación.
- Servicios para la gestión de tareas y espacios.

### 💾 Capa de Persistencia

- **Repositorios** para el acceso a la base de datos.
- **Entidades** que representan las categorías y modelos principales.

---

## 🔄 Comunicación Cliente-Servidor

- 📤 El frontend envía peticiones HTTP al backend.  
- 📥 El backend responde con datos en formato JSON.  
- ⚙️ Los servicios implementan la lógica de negocio.  
- 💽 Los repositorios actualizan la base de datos.

---

## 📊 Diagrama General de Arquitectura
```
┌────────────────────────────┐     ┌────────────────────────────┐     ┌────────────────────────┐
│        FRONTEND            │ <-->|          BACKEND           │<--->│      BASE DE DATOS     │
│           (8081)           │ HTTP│          (8082)            │ JPA │        H2 (memoria)    │
└────────────────────────────┘     └────────────────────────────┘     └────────────────────────┘
```

---

## 📊 Estructura Detallada del Backend

```
┌──────────────────────────────────────────────┐
│                 BACKEND (8082)               │
└──────────────────────────────────────────────┘
               │
               ▼
┌────────────────────────────┐
│ API REST                   │
│  - /tareas                 │
│  - /espacios               │
└────────────┬───────────────┘
             ▼
┌────────────────────────────┐
│ Controladores              │
│  - TareaController         │
│  - EspacioController       │
└────────────┬───────────────┘
             ▼
┌────────────────────────────┐
│ Servicios                  │
│  - TareaService            │
│  - EspacioService          │
└────────────┬───────────────┘
             ▼
┌────────────────────────────┐
│ Repositorios               │
│  - TareaRepository         │
│  - EspacioRepository       │
└────────────┬───────────────┘
             ▼
┌────────────────────────────┐       ┌──────────────────────┐
│ Entidades                  │<----->│ Base de datos H2     │
│  - Tarea                   │       └──────────────────────┘
│  - Espacio                 │
│  - CategoriaMIMO           │
└────────────────────────────┘
```

---

## 🌐 Endpoints de la API

### 📋 Gestión de Tareas

- `GET /api/tareas` – Obtener todas las tareas.
- `GET /api/tareas/{id}` – Consultar una tarea específica por su ID.
- `GET /api/tareas/categoria/{categoria}` – Obtener tareas por categoría MIMO.
- `POST /api/tareas` – Crear una nueva tarea.
- `PUT /api/tareas/{id}` – Actualizar una tarea existente.
- `DELETE /api/tareas/{id}` – Eliminar una tarea.
- `PATCH /api/tareas/{id}/completar` – Marcar una tarea como completada.

### 🏠 Gestión de Espacios

- `GET /api/espacios` – Obtener todos los espacios.
- `GET /api/espacios/{id}` – Consultar un espacio específico.
- `POST /api/espacios` – Crear un nuevo espacio.
- `PUT /api/espacios/{id}` – Modificar un espacio existente.
- `DELETE /api/espacios/{id}` – Eliminar un espacio.
- `GET /api/espacios/{id}/tareas` – Ver tareas asignadas a un espacio.
- `POST /api/espacios/{id}/tareas` – Asignar tarea a un espacio.

---

## 🔄 Flujo de Comunicación


---

## 📊 Implementación actual

- ✅ Gestión completa de tareas (CRUD)
- ✅ Gestión de espacios (CRUD)
- 🔁 Relación bidireccional entre tareas y espacios
- 🛡️ Validación de datos
- ✅ **Cobertura de pruebas:**
  - 76.47% cobertura general del backend
  - 100% cobertura en `TareaRestController`
  - 76.47% cobertura en `EspacioService`

---

## 🔮 Servicios planificados

- 📊 Análisis de distribución MIMO  
- ⚖️ Algoritmos de equilibrio entre dimensiones  
- 🔍 Detección de áreas desatendidas/sobreatendidas  
- 📈 Visualización de patrones  
- 🤖 Recomendaciones personalizadas  
- 📢 Alertas automáticas  

---

## ⚙️ Configuración Técnica

- Puerto: `8082`  
- Base de datos: **H2** (en memoria)  
- Gestión de dependencias: **Maven**  
- Java: **JDK 21**  
- Framework: **Spring Boot 3.x**  
- JPA: **Spring Data JPA**  
- Seguridad: **Spring Security**

---

## 🧩 Componentes Principales

### Entidad `CategoriaMIMO`

Enum que define las 4 dimensiones:

| Dimensión  | Descripción                          | Color            |
|------------|--------------------------------------|------------------|
| Mírate     | Introspección, reflexión             | Morado `#614385` |
| Imagina    | Creatividad, visualización           | Dorado `#F1C40F` |
| Muévete    | Acción, movimiento                   | Naranja `#E67E22`|
| Ordena     | Organización, estructura             | Verde `#27AE60`  |

### Entidad `Tarea`

- `id`
- `nombre`
- `descripcion`
- `categoriaMIMO` (enum)
- `fechaLimite`
- `estado` (pendiente/en progreso/completada)
- `espacio` (relación con Espacio)

### Entidad `Espacio`

- `id`
- `nombre`
- `descripcion`
- `tareas` (lista de tareas asociadas)
- `fechaCreacion`

