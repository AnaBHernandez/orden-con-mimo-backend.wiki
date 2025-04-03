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

## 3 de abril de 2025 📅
### Tareas completadas ✅
- Resolución de problemas con el entorno de desarrollo VS Code
- Reinstalación completa de VS Code para solucionar problemas con la ejecución de tests
- Configuración del JDK Eclipse Temurin 21.0.6+7 con Hotspot
- Instalación y configuración de extensiones clave para el desarrollo con Spring Boot y Thymeleaf:
  - Extension Pack for Java
  - Spring Boot Extension Pack
  - Thymeleaf y Thymeleaf Snippets
  - Spring Thymeleaf Full
  - Thymeleaf HTML5 Snippets
- Implementación completa de la entidad `Espacio` con todos sus atributos
- Configuración de la relación bidireccional entre `Tarea` y `Espacio`
- Creación de métodos helper para gestionar la relación bidireccional
- Verificación de la creación correcta de tablas en la base de datos H2
- Configuración exitosa de acceso a la consola H2

### Detalles técnicos 🔧
- **Entorno Java**: Eclipse Temurin JDK 21.0.6+7 con Hotspot (LTS)
- **Extensiones instaladas**: 
  - Paquetes esenciales para Java y Spring Boot
  - Complementos específicos para Thymeleaf
  - Herramientas de test para Java
- **Relación bidireccional**: Se implementó relación OneToMany/ManyToOne entre Espacio y Tarea
- **Métodos helper**:
  - `addTarea(Tarea tarea)`: Añade una tarea al espacio y actualiza la referencia en la tarea
  - `removeTarea(Tarea tarea)`: Elimina una tarea del espacio y actualiza la referencia en la tarea
- **Base de datos H2**: Verificación de la creación correcta de tablas y relaciones
- **Tests unitarios**: Implementación exitosa de pruebas para la relación bidireccional

### Verificaciones realizadas 🔍
- Ejecución exitosa de tests unitarios: 6 tests pasados (3 para Espacio, 2 para Tarea, 1 para la aplicación)
- Verificación de la estructura de tablas en la base de datos H2
- Confirmación de la correcta configuración de la clave foránea entre tablas

### Progreso del Sprint 📊
- Sprint 1 "Configuración y entidades": **100% completado** (12 de 12 puntos)
- Preparación para el Sprint 2 "Implementación de repositorios y servicios"

### Aprendizajes 📝
- Importancia de mantener un entorno de desarrollo limpio y configurado correctamente
- Beneficios de utilizar JDK LTS (Long Term Support) para proyectos empresariales
- Impacto de las extensiones adecuadas en el flujo de trabajo y la productividad

### Próximos pasos 📋
- Comenzar con la implementación de `TareaRepository` y `EspacioRepository`
- Ajustar Jira para reflejar el avance y detallar las tareas del Sprint 2
- Documentar el diagrama de entidades actualizado en la Wiki

