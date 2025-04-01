
Ahora vamos a completar las dos páginas restantes:

## 9. Jira

**Folder**: (dejar en blanco)
**Edit message**: "Documentar organización del proyecto en Jira"

```markdown
# Organización en Jira

En este proyecto utilizamos Jira como herramienta de gestión para planificar, organizar y hacer seguimiento de las tareas. Esta página detalla cómo está estructurado nuestro espacio de trabajo en Jira.

## Estructura general

La organización en Jira sigue una estructura basada en:

1. **Épicas**: Representan grandes componentes o funcionalidades
2. **Historias de usuario**: Detallan requisitos específicos desde la perspectiva del usuario
3. **Tareas**: Actividades concretas y técnicas para implementar las historias
4. **Sprints**: Períodos de tiempo fijos de una semana para completar un conjunto de tareas

## Épicas

Hemos definido 6 épicas principales que abarcan todos los aspectos del proyecto:

### Épica 1: Configuración del proyecto
- Configuración del entorno de desarrollo
- Estructura del proyecto
- Configuración de bases de datos
- Configuración de herramientas

### Épica 2: Entidades y modelo de datos
- Implementación de entidades JPA
- Relaciones entre entidades
- Repositorios para acceso a datos
- Pruebas de persistencia

### Épica 3: Servicios y lógica de negocio
- Implementación de servicios para tareas
- Implementación de servicios para espacios
- Lógica de categorización MIMO
- Reglas de negocio y validaciones

### Épica 4: API REST
- Controladores REST para tareas
- Controladores REST para espacios
- Documentación de API
- Pruebas de integración

### Épica 5: Interfaz de usuario
- Plantillas Thymeleaf
- Estilos y responsividad
- Formularios y validación
- Dashboard y visualizaciones

### Épica 6: Seguridad
- Autenticación de usuarios
- Autorización y roles
- Seguridad de datos
- Protección contra vulnerabilidades

## Sprints

El proyecto está organizado en 3 sprints principales, más un período inicial de configuración:

### Sprint 1: Configuración y entidades (1-7 abril)
- **Objetivo**: Configurar el proyecto y establecer el modelo de datos
- **Épicas incluidas**: Configuración del proyecto, Entidades y modelo de datos
- **Entregable**: Repositorio configurado con modelo de datos completo

### Sprint 2: Servicios y API (8-14 abril)
- **Objetivo**: Implementar la lógica de negocio y la API REST
- **Épicas incluidas**: Servicios y lógica de negocio, API REST
- **Entregable**: API REST funcional con endpoints para tareas y espacios

### Sprint 3: Interfaz y seguridad (15-27 abril)
- **Objetivo**: Desarrollar la interfaz de usuario y seguridad
- **Épicas incluidas**: Interfaz de usuario, Seguridad
- **Entregable**: Aplicación completa y funcional con frontend

## Estados de las tareas

Utilizamos los siguientes estados para hacer seguimiento del progreso:

1. **Por hacer**: Tareas pendientes de iniciar
2. **En progreso**: Tareas actualmente en desarrollo
3. **En revisión**: Tareas completadas pendientes de verificación
4. **Hecho**: Tareas completadas y verificadas

## Etiquetas

Utilizamos etiquetas para clasificar las tareas según su naturaleza:

- `frontend`: Relacionadas con la interfaz de usuario
- `backend`: Relacionadas con la lógica de servidor
- `database`: Relacionadas con persistencia de datos
- `security`: Relacionadas con autenticación y autorización
- `testing`: Relacionadas con pruebas
- `documentation`: Relacionadas con documentación
- `bugfix`: Correcciones de errores

## Prioridades

Las tareas se clasifican según su prioridad:

1. **Crítica**: Bloqueantes, deben resolverse inmediatamente
2. **Alta**: Importantes para la funcionalidad central
3. **Media**: Necesarias pero no urgentes
4. **Baja**: Mejoras o características opcionales

## Paneles de visualización

Hemos configurado los siguientes paneles en Jira:

1. **Panel Scrum**: Visión general de tareas por sprint
2. **Backlog**: Lista completa de tareas pendientes
3. **Tablero Kanban**: Seguimiento visual del flujo de trabajo
4. **Roadmap**: Visión temporal de las épicas y su progreso

## Informes utilizados

Utilizamos los siguientes informes para analizar el progreso:

1. **Burndown Chart**: Seguimiento del trabajo completado vs planificado
2. **Velocity Chart**: Medición de la capacidad del equipo
3. **Sprint Report**: Resumen del trabajo completado en cada sprint
4. **Cumulative Flow Diagram**: Visualización del flujo de trabajo