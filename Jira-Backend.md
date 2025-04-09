# Organización en Jira Backend📋
En este proyecto utilizamos Jira como herramienta de gestión para planificar, organizar y hacer seguimiento de las tareas. Esta página detalla cómo está estructurado nuestro espacio de trabajo en Jira.

## Estructura general 📊
La organización en Jira sigue una estructura basada en:

1. **Épicas** 📚: Representan grandes componentes o funcionalidades
2. **Historias de usuario** 📝: Detallan requisitos específicos desde la perspectiva del usuario
3. **Tareas** 📋: Actividades concretas y técnicas para implementar las historias
4. **Sprints** ⏰: Períodos de tiempo fijos de una semana para completar un conjunto de tareas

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

### Épica: Interfaz de usuario 🖥️
- Historia: Implementación de TareaViewController
- Historia: Implementación de EspacioViewController
- Historia: Creación de templates Thymeleaf

### Épica: Seguridad 🔒
- Historia: Configuración de Spring Security
- Historia: Implementación de login/logout

## Sprints 📅
El proyecto está organizado en 3 sprints principales:

### Sprint 1: Configuración y entidades (1-7 abril) 📆
- Épicas incluidas: Configuración del proyecto, Desarrollo de entidades
- Entregable: Repositorio configurado con modelo de datos completo

### Sprint 2: Servicios y API (8-14 abril) 📆
- Épicas incluidas: Implementación de servicios, Desarrollo de API
- Entregable: API REST funcional con endpoints para tareas y espacios

### Sprint 3: Interfaz y seguridad (15-27 abril) 📆
- Épicas incluidas: Interfaz de usuario, Seguridad
- Entregable: Aplicación completa y funcional con frontend

## Estados de las tareas 📊
Utilizamos los siguientes estados para hacer seguimiento del progreso:

1. **Por hacer** 📌: Tareas pendientes de iniciar
2. **En progreso** 💪: Tareas actualmente en desarrollo
3. **En revisión** 👀: Tareas completadas pendientes de verificación
4. **Hecho** ✅: Tareas completadas y verificadas

## Etiquetas 🏷️
Utilizamos etiquetas para clasificar las tareas según su naturaleza:

- `frontend` 🖥️: Relacionadas con la interfaz de usuario
- `backend` 💻: Relacionadas con la lógica de servidor
- `database` 📊: Relacionadas con persistencia de datos
- `security` 🔒: Relacionadas con autenticación y autorización
- `testing` 🧪: Relacionadas con pruebas
- `documentation` 📚: Relacionadas con documentación
- `bugfix` 🐛: Correcciones de errores

## Prioridades ⚡
Las tareas se clasifican según su prioridad:

1. **Crítica** 🔴: Bloqueantes, deben resolverse inmediatamente
2. **Alta** 🟠: Importantes para la funcionalidad central
3. **Media** 🟡: Necesarias pero no urgentes
4. **Baja** 🟢: Mejoras o características opcionales