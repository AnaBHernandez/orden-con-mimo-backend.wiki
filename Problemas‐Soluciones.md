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


