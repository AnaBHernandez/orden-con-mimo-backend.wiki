## Problemas y Soluciones

Esta página documenta los problemas significativos encontrados durante el desarrollo y las soluciones aplicadas. Sirve como referencia para situaciones similares que puedan surgir en el futuro.

## 🛠️ Organización y configuración

### ❌ Problema: Git no reconoce carpetas vacías

- **Contexto:** Al crear la estructura de carpetas del proyecto, Git no incluía directorios vacíos en el control de versiones.
- **Impacto:** Los colaboradores que clonaran el repositorio no tendrían la estructura completa de carpetas.

**Solución:**
- Se añadieron archivos `.gitkeep` (archivos vacíos) en cada directorio que debía mantenerse en el repositorio.
- Se documentó la convención en la guía de desarrollo.

### 📉 Problema: Documentación en Confluence inaccesible

Contexto: Se intentó utilizar Confluence para la documentación, pero la versión gratuita tenía limitaciones importantes.

Impacto: No se podía mantener una documentación centralizada y accesible para el proyecto.

**Solución:**
- Migración a la Wiki de GitHub.
- Estructuración de la documentación en páginas específicas.
- Enlazado de la Wiki desde el README principal.

Resultado:
- Documentación completamente accesible y editable.
- Mejor integración con el código fuente.
- Control de versiones para la documentación.

### 🗂️ Problema: Organización de Jira

Contexto: Estructurar correctamente las épicas y historias de usuario en Jira resultaba confuso inicialmente.

Impacto: Dificultad para planificar y hacer seguimiento del progreso.

**Solución:**
- Organización basada en la arquitectura del sistema.
- Creación de épicas para cada componente principal.
- Distribución de tareas en sprints semanales.
- Uso consistente de etiquetas y prioridades.

Resultado:
- Mejor visualización del progreso.
- Planificación más clara y efectiva.
- Organización coherente con la estructura del código.

## 🧑‍💻 Implementación de entidades

### 🛑 Problema: Representación de acentos en enumerados Java

Contexto: Necesitábamos representar las categorías MIMO (Mírate, Imagina, Muévete, Ordena) manteniendo la acentuación correcta, pero Java no permite acentos en los nombres de constantes enum.

Impacto: Las categorías se mostrarían incorrectamente en la interfaz de usuario y podrían confundir a los usuarios.

**Solución:**
- Implementación de un atributo displayName en el enum.
- Creación de un constructor que reciba el nombre con acentos.
- Implementación del método getDisplayName() para acceder al valor formateado.
- Sobrescritura del método toString() para que devuelva el nombre con acentuación.

Código implementado:
```java
public enum CategoriaMIMO {
    MIRATE("Mírate"),
    IMAGINA("Imagina"),
    MUEVETE("Muévete"),
    ORDENA("Ordena");
    
    private final String displayName;
    
    CategoriaMIMO(String displayName) {
        this.displayName = displayName;
    }
    
    public String getDisplayName() {
        return displayName;
    }
    
    @Override
    public String toString() {
        return displayName;
    }
}
```

Resultado:
- Las categorías se muestran correctamente con sus acentos.
- La interfaz mantiene la fidelidad a la metodología MIMO.
- El código sigue siendo compatible con las convenciones de Java.

### 🔧 Problema: Asignación de valores por defecto en entidades JPA

Contexto: Necesitábamos que ciertos campos de la entidad Tarea se inicializaran automáticamente (como la fecha de creación).

Impacto: Sin valores por defecto, habría que asignarlos manualmente en cada creación, aumentando la posibilidad de errores.

**Solución:**
- Implementación de un constructor adecuado.
- Inicialización de fechaCreacion con LocalDateTime.now().
- Inicialización de completada como false por defecto.
- Diseño de tests unitarios para verificar la correcta inicialización.

Código implementado:
```java
public Tarea(String nombre, String descripcion, CategoriaMIMO categoria) {
    this.nombre = nombre;
    this.descripcion = descripcion;
    this.categoria = categoria;
    this.fechaCreacion = LocalDateTime.now();
    this.completada = false;
}
```

Resultado:
- Todas las tareas tienen valores consistentes para los campos por defecto.
- Se reduce el código necesario para crear nuevas tareas.
- Mejora la integridad de los datos almacenados.

## 🧪 Pruebas y validación

✅ Problema: Verificación de inicialización de entidades

Contexto: Necesitábamos verificar que los valores por defecto de las entidades se asignaran correctamente al instanciar objetos.

Impacto: Sin pruebas adecuadas, podríamos tener comportamientos inesperados en la aplicación.

**Solución:**
- Implementación de pruebas unitarias específicas para verificar la inicialización.
- Uso de JUnit 5 para las pruebas.
- Verificación de todos los campos con valores por defecto.

Código implementado:
```java
@Test
public void testCreacionTareaConValoresPorDefecto() {
    Tarea tarea = new Tarea("Tarea de prueba", "Descripción de prueba", CategoriaMIMO.MIRATE);
    
    assertNotNull(tarea.getFechaCreacion(), "La fecha de creación debe inicializarse automáticamente");
    assertFalse(tarea.isCompletada(), "La tarea debe crearse como no completada por defecto");
    assertEquals("Tarea de prueba", tarea.getNombre(), "El nombre debe asignarse correctamente");
    assertEquals(CategoriaMIMO.MIRATE, tarea.getCategoria(), "La categoría debe asignarse correctamente");
    assertEquals("Mírate", tarea.getCategoria().toString(), "La categoría debe mostrar el nombre con acento");
}
```

Resultado:
- Confirmación del comportamiento esperado de las entidades.
- Mayor confianza en la integridad de los datos.
- Documentación ejecutable del comportamiento de las entidades.

## 🛠️ Entorno de desarrollo

### ❌ Problema: VS Code no ejecutaba correctamente los tests de Java

**Contexto:** El entorno de desarrollo VS Code presentaba problemas para ejecutar los tests unitarios de JUnit. No aparecían los iconos de ejecución de tests ni era posible ejecutar los tests desde la interfaz.

**Impacto:** 
- Imposibilidad de verificar la correcta implementación de las entidades mediante la UI
- Necesidad de recurrir a la ejecución por terminal usando Maven
- Ralentización del flujo de trabajo de desarrollo

**Solución:**
1. Desinstalación completa de VS Code:
   - Desinstalación desde Panel de Control/Configuración
   - Eliminación de carpetas residuales:
     - `%APPDATA%\Code` (AppData\Roaming\Code)
     - `%USERPROFILE%\.vscode`
     - Carpeta `vscode-java-installer`

2. Reinstalación limpia de VS Code:
   - Instalación como administrador
   - Marcado de la opción "Añadir a PATH"

3. Instalación de JDK actualizado:
   - Eclipse Temurin JDK 21.0.6+7 con Hotspot (LTS)
   - Instalación integrada desde VS Code

4. Instalación de extensiones específicas:
   - Extension Pack for Java
   - Spring Boot Extension Pack
   - Java Test Runner
   - Thymeleaf y Thymeleaf Snippets
   - Spring Thymeleaf Full

**Resultado:**
- Correcto funcionamiento de la ejecución de tests desde la UI
- Mejora en la experiencia de desarrollo
- Entorno más estable para el desarrollo de la aplicación
- Soporte completo para las tecnologías utilizadas en el proyecto

## 🖥️ Base de datos y persistencia

### 🔑 Problema: Configuración de relación bidireccional entre entidades

**Contexto:** Necesitábamos implementar una relación bidireccional entre las entidades `Espacio` y `Tarea`, donde un espacio puede contener múltiples tareas y cada tarea pertenece a un solo espacio.

**Impacto:** 
- Sin una implementación correcta, podría haber inconsistencias en la base de datos
- Posibles referencias circulares en la serialización
- Dificultad para mantener la integridad referencial

**Solución:**
1. Implementación de anotaciones JPA adecuadas:
   - `@OneToMany(mappedBy = "espacio", cascade = CascadeType.ALL, orphanRemoval = true)` en Espacio
   - `@ManyToOne(fetch = FetchType.LAZY)` en Tarea

2. Creación de métodos helper para mantener la consistencia:
```java
// En la clase Espacio
public void addTarea(Tarea tarea) {
    tareas.add(tarea);
    tarea.setEspacio(this);
}

public void removeTarea(Tarea tarea) {
    tareas.remove(tarea);
    tarea.setEspacio(null);
}
