# Arquitectura del sistema 🏗️
Este documento describe la estructura y organización del sistema tras la separación del frontend y backend.

## Estructura global 🌐
El proyecto se divide en dos repositorios principales:

1. **Backend (Spring Boot)**: API REST para la gestión de tareas y espacios
2. **Frontend (HTML/CSS/JS)**: Interfaz de usuario con tema Reino MIMO

## Backend: Estructura del proyecto 📁
El backend sigue una organización por funcionalidad:

✅ **usuario**: Componentes relacionados con el usuario y tareas
✅ **espacio**: Entidades y lógica para gestión de espacios
✅ **seguridad**: Configuración y componentes de seguridad
✅ **comun**: Componentes comunes y utilidades
✅ **config**: Configuraciones generales

## Frontend: Estructura del proyecto 📁
El frontend se organiza de la siguiente manera:

✅ **pages**: Páginas HTML por funcionalidad (tareas, espacios)
✅ **assets/css**: Estilos y tema del Reino MIMO
✅ **assets/js**: Lógica JavaScript organizada por funcionalidad
✅ **assets/img**: Recursos gráficos e iconos

## Capas de la aplicación 📱
1. **Capa de presentación** 🎨
   - Frontend: Interfaz de usuario con HTML, CSS y JavaScript
   - Backend: API REST para comunicación con frontend

2. **Capa de servicio** 💡
   - Implementación de la lógica de negocio
   - Servicios para tareas y espacios

3. **Capa de persistencia** 💾
   - Repositorios para acceso a datos
   - Entidades JPA

## Comunicación entre componentes 🔄
- El frontend realiza peticiones HTTP a los endpoints de la API REST
- La API REST procesa las peticiones y devuelve respuestas JSON
- Los servicios implementan la lógica de negocio
- Los repositorios gestionan la persistencia

## Diagrama de la arquitectura 📊
Frontend Backend Base de datos
+-------------+ +---------------+ +------------+
| | | | | |
| HTML/CSS/JS |<------>| API REST |<------>| H2 |
| Bootstrap 5 | HTTP | Spring Boot | JPA | (en memoria)|
| | | | | |
+-------------+ +---------------+ +------------+


## Endpoints API 🌐
El backend expone los siguientes endpoints principales:

### Tareas
- `GET /api/tareas`: Obtener todas las tareas
- `GET /api/tareas/{id}`: Obtener una tarea por ID
- `GET /api/tareas/categoria/{categoria}`: Obtener tareas por categoría MIMO
- `POST /api/tareas`: Crear una nueva tarea
- `PUT /api/tareas/{id}`: Actualizar una tarea
- `DELETE /api/tareas/{id}`: Eliminar una tarea
- `PATCH /api/tareas/{id}/completar`: Marcar una tarea como completada

### Espacios
- `GET /api/espacios`: Obtener todos los espacios
- `GET /api/espacios/{id}`: Obtener un espacio por ID
- `POST /api/espacios`: Crear un nuevo espacio
- `PUT /api/espacios/{id}`: Actualizar un espacio
- `DELETE /api/espacios/{id}`: Eliminar un espacio
- `GET /api/espacios/{id}/tareas`: Obtener tareas de un espacio
- `POST /api/espacios/{id}/tareas`: Agregar una tarea a un espacio

