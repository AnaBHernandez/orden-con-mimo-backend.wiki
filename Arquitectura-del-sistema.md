# Arquitectura del sistema 🏗️
Este documento describe la estructura y organización del sistema.

## Estructura del proyecto 📁
El proyecto se divide en dos repositorios principales:

### Backend (Spring Boot)
✅ **usuario**: Componentes relacionados con el usuario y tareas
✅ **security**: Configuración y componentes de seguridad
✅ **espacio**: Entidades y lógica para gestión de espacios
✅ **common**: Componentes comunes y utilidades

### Frontend (HTML/CSS/JavaScript)
✅ **pages**: Páginas HTML organizadas por funcionalidad
✅ **assets**: Recursos estáticos (CSS, JS, imágenes)
✅ **components**: Componentes reutilizables

## Capas de la aplicación 📱
1. **Capa de presentación** 🎨
   - Frontend: Interfaz de usuario con HTML, CSS y JavaScript
   - Backend: API REST para comunicación con frontend

2. **Capa de servicio** 💡
   - Implementación de la lógica de negocio
   - Servicios para tareas y espacios
   - Servicios de seguridad

3. **Capa de persistencia** 💾
   - Repositorios para acceso a datos
   - Entidades JPA
   - Configuración de base de datos

## Comunicación entre capas 🔄
- El frontend realiza peticiones HTTP a la API REST del backend
- La API REST procesa las peticiones y devuelve respuestas JSON
- Los servicios implementan la lógica de negocio
- Los repositorios gestionan la persistencia de datos