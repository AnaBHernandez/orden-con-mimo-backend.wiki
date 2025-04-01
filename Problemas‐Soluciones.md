# Problemas y Soluciones

Esta página documenta los problemas significativos encontrados durante el desarrollo y las soluciones aplicadas. Sirve como referencia para situaciones similares que puedan surgir en el futuro.

## Organización y configuración

### Problema: Git no reconoce carpetas vacías
**Contexto**: Al crear la estructura de carpetas del proyecto, Git no incluía directorios vacíos en el control de versiones.

**Impacto**: Los colaboradores que clonaran el repositorio no tendrían la estructura completa de carpetas.

**Solución**: 
1. Se añadieron archivos `.gitkeep` (archivos vacíos) en cada directorio que debía mantenerse en el repositorio.
2. Se documentó la convención en la guía de desarrollo.

**Comandos ejecutados**:
```bash
touch src/main/java/com/tudominio/ordenconmimo/common/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/user/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/security/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/tarea/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/espacio/.gitkeep


##Problema: Documentación en Confluence inaccesible
** Contexto: Se intentó utilizar Confluence para la documentación, pero la versión gratuita tenía limitaciones importantes.

**Impacto: No se podía mantener una documentación centralizada y accesible para el proyecto.

**Solución**:

Migración a la Wiki de GitHub
Estructuración de la documentación en páginas específicas
Enlazado de la Wiki desde el README principal
Resultado:

Documentación completamente accesible y editable
Mejor integración con el código fuente
Control de versiones para la documentación

## Problema 3: Organización de Jira
**Contexto: Estructurar correctamente las épicas y historias de usuario en Jira resultaba confuso inicialmente.

**Impacto: Dificultad para planificar y hacer seguimiento del progreso.

**Solución** :

Organización basada en la arquitectura del sistema
Creación de épicas para cada componente principal
Distribución de tareas en sprints semanales
Uso consistente de etiquetas y prioridades
Resultado:

Mejor visualización del progreso
Planificación más clara y efectiva
Organización coherente con la estructura del código
Próximos problemas potenciales a documentar
A medida que el proyecto avance, documentaremos aquí los problemas técnicos que surjan en áreas como:

Definición de relaciones entre entidades
Configuración de entornos de prueba
Manejo de validaciones
Implementación de seguridad
Optimización de consultas
Diseño de interfaces
Esta página se actualizará con nuevos problemas y soluciones a medida que avance el desarrollo.