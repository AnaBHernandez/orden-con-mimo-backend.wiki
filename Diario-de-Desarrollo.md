# Diario de Desarrollo

Este documento registra el progreso diario, los problemas encontrados y las soluciones aplicadas durante el desarrollo del proyecto.

## 31 de marzo de 2025

### Tareas completadas
- Creación de la estructura de carpetas del proyecto siguiendo una organización por funcionalidad
- Adición de archivos .gitkeep para mantener la estructura de directorios vacíos en Git
- Configuración de Jira para la gestión del proyecto con épicas y sprints
- Creación de la estructura de documentación en la carpeta docs/

### Problemas y soluciones

#### Problema 1: Git no reconoce carpetas vacías
**Descripción:** Git no incluye carpetas vacías en el control de versiones, lo que dificultaba mantener la estructura de directorios.

**Solución:** Se añadieron archivos .gitkeep (un archivo vacío con este nombre por convención) en cada directorio vacío para que Git los reconociera y mantuviera.

```bash
# Comando utilizado para crear archivos .gitkeep en directorios vacíos
touch src/main/java/com/tudominio/ordenconmimo/common/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/user/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/security/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/tarea/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/espacio/.gitkeep

Problema 2: Organización en Jira
Descripción: Estructurar correctamente las épicas y historias de usuario en Jira resultaba confuso inicialmente.

Solución: Se optó por una organización basada en la arquitectura del sistema, creando épicas para cada componente principal (Configuración, Entidades, Servicios, API, UI, Seguridad) y distribuyendo las historias en tres sprints.

Problema 3: Documentación del proyecto
Descripción: No se podía acceder a Confluence para documentación debido a limitaciones de la versión gratuita.

Solución: Se implementó una estructura de documentación basada en archivos Markdown dentro de la Wiki de GitHub.

1 de abril de 2025
Tareas completadas
Migración completa de documentación en formato carpeta a Wiki de GitHub
Organización detallada de sprints en Jira con fechas y tareas específicas
Configuración del repositorio Git con estructura base
Configuración de application.properties con la conexión a H2 Database
Configuración de la clase principal OrdenConMimoApplication.java
Organización y estructuración de la Wiki en secciones específicas:
Visión General
Método MIMO
Arquitectura
Guía de Desarrollo
Configuración del Entorno
Planificación
Jira
Diario de Desarrollo
Problemas y Soluciones
Problemas y soluciones
Problema 1: Migración a Wiki
Descripción: La documentación estaba inicialmente en carpetas, pero era difícil navegar y mantener.

Solución: Se migró todo el contenido a la Wiki de GitHub, creando una estructura organizada con páginas específicas para cada tema importante.

Problema 2: Formato en GitHub Wiki
Descripción: El formato Markdown en GitHub Wiki no mostraba correctamente los tamaños de títulos y encabezados.

Solución: Se ajustó el formato utilizando HTML directo y se mejoró la estructura visual con elementos de negrita y mejor organización.

Próximos pasos
Implementación del enum CategoriaMIMO
Creación de la entidad Tarea