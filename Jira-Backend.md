# Organización en Jira Backend 📋
En este proyecto utilizamos Jira como herramienta de gestión para planificar, organizar y hacer seguimiento de las tareas. Esta página detalla cómo está estructurado nuestro espacio de trabajo en Jira.

## Estructura general 📊
La organización en Jira sigue una estructura basada en:

1. **Épicas** 📚: Representan grandes componentes o funcionalidades
2. **Historias de usuario** 📝: Detallan requisitos específicos desde la perspectiva del usuario
3. **Tareas** 📋: Actividades concretas y técnicas para implementar las historias
4. **Sprints** ⏰: Períodos de tiempo fijos para completar un conjunto de tareas

## Épicas e Historias de Usuario 📚

### Épica: Configuración del proyecto 🛠️
- Historia: Configuración inicial del repositorio
- Historia: Configuración de Spring Boot
- Historia: Estructura de paquetes por funcionalidad

### Épica: Desarrollo de entidades 📁
- Historia: Creación del enum CategoriaMIMO
- Historia: Implementación de entidad Tarea
- Historia: Implementación de entidad Espacio

### Épica: Implementación de servicios 💡
- Historia: Implementación de TareaService
- Historia: Implementación de EspacioService

### Épica: Desarrollo de API 🌐
- Historia: Implementación de TareaRestController
- Historia: Implementación de EspacioRestController
- Historia: Configuración de CORS para la API

### Épica: Seguridad 🔒
- Historia: Implementación inicial de seguridad
- Historia: Implementación avanzada de seguridad
- Historia: Gestión de roles y permisos

### Épica: Integración y Optimización ⚙️
- Historia: Pruebas de integración
- Historia: Optimización y rendimiento
- Historia: Documentación final

## Sprints y Progreso 📅
El proyecto está organizado en 3 sprints principales:

### Sprint 1: Configuración y Entidades (Completado ✅)
**Tareas completadas:**
- OCM-4: Configuración inicial del proyecto [BACK]
- OCM-5: Configuración de entorno y documentación [BACK]
- OCM-6: Implementación inicial de modelos [BACK]
- OCM-7: Configuración avanzada y entidades [BACK]
- OCM-8: Implementación inicial de seguridad [BACK]
- OCM-9: Repositorios y servicio básicos [BACK]

**Entregable:** Repositorio configurado con modelo de datos completo y servicios básicos.

### Sprint 2: Servicios y API (Completado ✅)
**Tareas completadas:**
- OCM-10: Implementación completa de TareaService [BACK]
- OCM-11: Implementación completa de EspacioService [BACK]
- OCM-12: Implementación de TareaRestController [BACK]
- OCM-13: Implementación de EspacioRestController [BACK]
- OCM-14: Configuración de CORS para la API [BACK]
- OCM-15: Estructura inicial del frontend [FRONT]
- OCM-16: Implementación del tema Reino MIMO [FRONT]
- OCM-17: Configuración de comunicación con API [FRONT]

**Entregable:** API REST funcional con endpoints para tareas y espacios e integración inicial con frontend.

### Sprint 3: Funcionalidades Avanzadas e Integración (En progreso 🔄)
**Tareas completadas:**
- OCM-26: Pruebas de integración [BACK/FRONT]
- OCM-27: Optimización y rendimiento [BACK/FRONT]

**Tareas en progreso:**
- OCM-18: Implementación avanzada de seguridad [BACK]
- OCM-19: Gestión de roles y permisos [BACK]
- OCM-20: Implementación del dashboard principal [FRONT]
- OCM-21: Implementación de gestión de tareas [FRONT]
- OCM-22: Implementación de gestión de espacios [FRONT]
- OCM-23: Implementación de vista detallada de espacios [FRONT]
- OCM-24: Implementación de formularios con validación [FRONT]
- OCM-25: Implementación de login/registro [FRONT]
- OCM-28: Documentación final [BACK/FRONT]

**Entregable previsto:** Aplicación completa con funcionalidades avanzadas, seguridad implementada y documentación final.

## Estados de las tareas 📊
Utilizamos los siguientes estados para hacer seguimiento del progreso:

1. **Por hacer** 📌: Tareas pendientes de iniciar
2. **En progreso** 💪: Tareas actualmente en desarrollo
3. **En revisión** 👀: Tareas completadas pendientes de verificación
4. **Finalizada** ✅: Tareas completadas y verificadas

## Etiquetas 🏷️
Utilizamos etiquetas para clasificar las tareas según su naturaleza:

- `frontend` 🖥️: Relacionadas con la interfaz de usuario
- `backend` 💻: Relacionadas con la lógica de servidor
- `database` 📊: Relacionadas con persistencia de datos
- `security` 🔒: Relacionadas con autenticación y autorización
- `testing` 🧪: Relacionadas con pruebas
- `documentation` 📚: Relacionadas con documentación
- `integration` 🔄: Relacionadas con la integración frontend-backend

## Prioridades ⚡
Las tareas se clasifican según su prioridad:

1. **Crítica** 🔴: Bloqueantes, deben resolverse inmediatamente
2. **Alta** 🟠: Importantes para la funcionalidad central
3. **Media** 🟡: Necesarias pero no urgentes
4. **Baja**