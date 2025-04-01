# Diario de Desarrollo 📝
Este documento registra el progreso diario, los problemas encontrados y las soluciones aplicadas durante el desarrollo del proyecto.

## 31 de marzo de 2025 📅
### Tareas completadas ✅
- Creación de la estructura de carpetas del proyecto siguiendo una organización por funcionalidad
- Adición de archivos `.gitkeep` para mantener la estructura de directorios vacíos en Git
- Configuración de Jira para la gestión del proyecto con épicas y sprints
- Creación de la estructura de documentación en la carpeta `docs/`

### Problemas y soluciones 🛠️
#### Problema 1: Git no reconoce carpetas vacías
📁 **Descripción:** Git no incluye carpetas vacías en el control de versiones, lo que dificultaba mantener la estructura de directorios.
🔧 **Solución:** Se añadieron archivos `.gitkeep` en cada directorio vacío para que Git los reconociera y mantuviera.

```bash
# Comando utilizado para crear archivos .gitkeep en directorios vacíos
touch src/main/java/com/tudominio/ordenconmimo/common/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/user/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/security/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/tarea/.gitkeep
touch src/main/java/com/tudominio/ordenconmimo/espacio/.gitkeep
```

#### Problema 2: Organización en Jira 📋
📝 **Descripción:** Estructurar correctamente las épicas y historias de usuario en Jira resultaba confuso inicialmente.
✨ **Solución:** Se optó por una organización basada en la arquitectura del sistema, creando épicas para cada componente principal:
```markdown
- Configuración
- Entidades
- Servicios
- API
- UI
- Seguridad
```
Y distribuyendo las historias en tres sprints.

## 1 de abril de 2025 📅
### Tareas completadas ✅
- Migración completa de documentación en formato carpeta a Wiki de GitHub
- Organización detallada de sprints en Jira con fechas y tareas específicas
- Configuración del repositorio Git con estructura base
- Configuración de `application.properties` con la conexión a H2 Database
- Configuración de la clase principal `OrdenConMimoApplication.java`
- Organización y estructuración de la Wiki en secciones específicas:
```markdown
- Visión General
- Método MIMO
- Arquitectura
- Guía de Desarrollo
- Configuración del Entorno
- Planificación
- Jira
- Diario de Desarrollo
- Problemas y Soluciones
```

### Problemas y soluciones 🛠️
#### Problema 1: Migración a Wiki 📁
📄 **Descripción:** La documentación estaba inicialmente en carpetas, pero era difícil navegar y mantener.
✨ **Solución:** Se migró todo el contenido a la Wiki de GitHub, creando una estructura organizada con páginas específicas para cada tema importante.

#### Problema 2: Formato en GitHub Wiki 📋
🖼️ **Descripción:** El formato Markdown en GitHub Wiki no mostraba correctamente los tamaños de títulos

## 2 de abril de 2025
### 📋 Tareas completadas
- Implementación del enum `CategoriaMIMO` para representar las cuatro categorías del método MIMO
- Implementación de la entidad `Tarea` con sus atributos básicos
- Creación de tests unitarios para verificar la funcionalidad básica
- Migración de toda la documentación a la Wiki de GitHub (eliminación de carpeta docs)

### 📝 Detalles de implementación
#### CategoriaMIMO
- Se ha creado el enum con los cuatro valores del método MIMO: Mírate, Imagina, Muévete, Ordena
- Cada valor tiene un `displayName` que incluye la acentuación correcta
- Se ha sobrescrito el método `toString()` para mostrar el nombre formateado

#### Tarea
- Se ha implementado la entidad con anotaciones JPA
- Atributos principales: id, nombre, descripción, fechaCreación, fechaLímite, completada, categoría
- Valores por defecto: fechaCreación = ahora, completada = false
- Se han incluido los métodos `equals()`, `hashCode()` y `toString()`

#### Tests
- Se han creado tests unitarios para verificar la funcionalidad básica de la entidad Tarea
- Se ha verificado la asignación correcta de valores por defecto
- Se ha verificado el funcionamiento correcto del enum CategoriaMIMO

### ✅ Pruebas
- Tests unitarios para la entidad Tarea: ✅ (2 tests, 0 fallos)

### 📊 Progreso del Sprint
- Sprint 1 "Configuración y entidades": 75% completado (9 de 12 puntos)
- Epic "Configuración del proyecto": 100% completado
- Epic "Desarrollo de entidades": 57% completado

