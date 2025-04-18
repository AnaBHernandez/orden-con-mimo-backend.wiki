# 🚀 Problemas y Soluciones Backend
---
## 🛠️ Organización y Configuración  

### ❌ Problema: Git no reconoce carpetas vacías  
📌 **Contexto:** Git no incluía directorios vacíos en el control de versiones.  
⚠️ **Impacto:** Estructura incompleta al clonar.  

#### ✅ Solución:  
- ✔️ Archivos `.gitkeep` en directorios necesarios
- ✔️ Documentación de la convención

---
### 📉 Problema: Documentación en Confluence
📌 **Contexto:** Limitaciones en versión gratuita de Confluence
⚠️ **Impacto:** Documentación no centralizada

#### ✅ Solución:  
- 🔄 Migración a Wiki de GitHub  
- 📄 Organización por páginas  
- 🔗 Enlaces desde README  

#### 🎯 Resultado:  
- ✔️ Documentación accesible
- ✔️ Mejor integración
- ✔️ Control de versiones

---
### 🗂️ Problema: Organización de Jira  
📌 **Contexto:** Confusión en estructura
⚠️ **Impacto:** Dificultad en seguimiento

#### ✅ Solución:  
- 📌 Organización por arquitectura  
- 🏗️ Épicas por componente  
- 📆 Sprints semanales  
- 🏷️ Etiquetas consistentes  

#### 🎯 Resultado:  
- ✔️ Mejor visualización
- ✔️ Planificación clara
- ✔️ Organización coherente

---
## 🧑‍💻 Implementación de Entidades  

### 🛑 Problema: Acentos en enumerados Java  
📌 **Contexto:** Java no permite acentos en `enum`  
⚠️ **Impacto:** Categorías MIMO incorrectas  

#### ✅ Solución:  
- 📝 Atributo `displayName`  
- ⚙️ Constructor con acentos  
- 🔍 Método `getDisplayName()`  
- ✍️ Override `toString()`  

#### 🎯 Resultado:
- ✔️ Categorías correctas
- ✔️ Fidelidad MIMO
- ✔️ Código compatible

---
## 🖥️ Base de Datos y Persistencia  

### 🔑 Problema: Relación bidireccional  
📌 **Contexto:** Relación Espacio-Tareas  
⚠️ **Impacto:** Posibles inconsistencias  

#### ✅ Solución:  
- @OneToMany con mappedBy
- Métodos helper
- Cascade y orphanRemoval
- FetchType.LAZY

#### 🎯 Resultado:
- ✔️ Integridad mantenida
- ✔️ Persistencia correcta
- ✔️ Tests exitosos

---
### 🔄 Problema: Acceso H2 Console  
📌 **Contexto:** Bloqueo por Spring Security  
⚠️ **Impacto:** Verificación impedida  

#### ✅ Solución:  
- Configuración SecurityConfig
- Desactivación CSRF
- Ajuste frameOptions

#### 🎯 Resultado:
- ✔️ Acceso exitoso
- ✔️ Verificación posible
- ✔️ Mejor desarrollo

---
### 🔄 Problema: Configuración del entorno entre Replit y VS Code
📌 **Contexto:** Necesidad de mantener el proyecto funcionando tanto en Replit como en VS Code.
⚠️ **Impacto:** Diferencias en la configuración y comportamiento entre ambos entornos.

#### ✅ Solución:
- 🔧 Configuración específica en `.replit` para el entorno Replit
- ⚙️ Ajuste de `application.properties` para funcionar en ambos entornos
- 📝 Documentación de las diferencias y configuraciones necesarias

#### 🎯 Resultado:
✔️ Proyecto ejecutándose correctamente en ambos entornos
✔️ Flujo de trabajo consistente
✔️ Tests pasando en ambas plataformas

---
## 🧪 Testing y Calidad de Código
### 🚨 Problema: Stubbing innecesario en tests Mockito
📌 **Contexto:** Al ejecutar tests con Mockito, aparecía `UnnecessaryStubbingException`
⚠️ **Impacto:** Fallos en la ejecución de pruebas y build

#### ✅ Solución:
- 🔍 Identificar stubs no utilizados mediante mensajes de error
- 🗑️ Eliminar configuraciones de mock que no se utilizan
- ✅ Añadir aserciones para variables declaradas pero no verificadas
- 🧙‍♂️ Alternativamente, usar `lenient()` o `@MockitoSettings(strictness = Strictness.LENIENT)`

#### 🎯 Resultado:
- ✔️ Tests más limpios y mantenibles
- ✔️ Mejor detección de código no utilizado
- ✔️ Build exitoso y tests pasando

---
### 📊 Problema: Integración de JaCoCo para cobertura
📌 **Contexto:** Necesidad de verificar cobertura del 70% requerida
⚠️ **Impacto:** Sin métricas objetivas de calidad

#### ✅ Solución:
- 🔧 Configuración de JaCoCo en pom.xml
- 📊 Definición de reglas de cobertura
- 📁 Asegurar estructura correcta sin duplicados
- 🔍 Verificación en /target/site/jacoco/

#### 🎯 Resultado:
- ✔️ Informes detallados de cobertura
- ✔️ Identificación de áreas para mejorar
- ✔️ Cumplimiento del requisito >70%

---
### 🚀 Problemas y Soluciones
- 🔄 Restructuración del Proyecto
- ❌ Problema: Cambio de Arquitectura de Proyecto
- 📌 Contexto: Necesidad de migrar de una arquitectura monolítica con Thymeleaf a una separación frontend-backend.
- ⚠️ Impacto: Estructura del proyecto desorganizada y necesidad de replanificar.

#### ✅ Solución:
- 🔄 Eliminación y recreación del proyecto en Jira
- 🧩 Reorganización de tareas por componentes funcionales
- 📝 Creación de nueva documentación de arquitectura
- 🔍 Revisión de dependencias entre tareas

#### 🎯 Resultado:
- ✔️ Estructura más clara y mantenible
- ✔️ Mejor visibilidad del progreso del proyecto
- ✔️ Adaptación exitosa a los nuevos requisitos arquitectónicos
- ❌ Problema: Renombrado del Repositorio Git
- 📌 Contexto: Necesidad de cambiar el nombre del repositorio para reflejar la nueva estructura.
- ⚠️ Impacto: Problemas con URLs y referencias remotas.

#### ✅ Solución:
- 🔄 Cambio de nombre en la plataforma GitHub
- 🔗 Actualización de URL remota en repositorio local
- 📋 Asegurar la sincronización de cambios locales
- 📝 Actualización de referencias en documentación

#### 🎯 Resultado:
- ✔️ Repositorio correctamente renombrado
- ✔️ Sincronización exitosa de cambios
- ✔️ Coherencia entre nomenclatura y arquitectura
- 📊 Gestión del Proyecto
- ❌ Problema: Pérdida de Cronograma
- 📌 Contexto: Al recrear el proyecto en Jira, se perdió el cronograma original.
- ⚠️ Impacto: Incertidumbre sobre plazos y entregables.

#### ✅ Solución:
- 📅 Creación de una nueva estructura de sprints
- 🔄 Ajuste de fechas considerando el tiempo perdido
- 📋 Replanificación de tareas con nuevas dependencias
- 📊 Documentación del nuevo cronograma

#### 🎯 Resultado:
- ✔️ Cronograma actualizado y realista
- ✔️ Visibilidad clara de los plazos
- ✔️ Mejor seguimiento del progreso
- ❌ Problema: Inconsistencia en la Documentación
- 📌 Contexto: Documentación desactualizada tras los cambios arquitectónicos.
- ⚠️ Impacto: Confusión sobre la estructura y funcionamiento del sistema.

#### ✅ Solución:
- 📝 Actualización completa del README
- 🏗️ Creación de documentación específica de arquitectura
- 🔄 Migración de la documentación a formato Markdown
- 🔗 Enlaces entre documentos para mejor navegación

#### 🎯 Resultado:
- ✔️ Documentación coherente con la arquitectura actual
- ✔️ Mejor comprensión del sistema para nuevos desarrolladores
- ✔️ Mayor facilidad de mantenimiento
- 🖥️ Implementación Técnica
- ❌ Problema: Comunicación Frontend-Backend
- 📌 Contexto: Necesidad de configurar CORS para permitir comunicación entre frontend y backend separados.
- ⚠️ Impacto: Errores de acceso y problemas de integración.

#### ✅ Solución:
- ⚙️ Implementación de CorsConfig en el backend
- 🔐 Configuración específica para orígenes permitidos
- 🧪 Pruebas exhaustivas de comunicación
- 📝 Documentación del mecanismo de comunicación

#### 🎯 Resultado:
- ✔️ Comunicación correcta entre componentes
- ✔️ Seguridad mantenida con configuración adecuada
- ✔️ Base sólida para integración frontend-backend
- ❌ Problema: Transformación de Controladores Thymeleaf a REST
- 📌 Contexto: Necesidad de convertir controladores MVC a controladores REST.
- ⚠️ Impacto: Cambios significativos en la lógica de controladores.

#### ✅ Solución:
- 🔄 Creación de nuevos controladores con anotación @RestController
- 📊 Estructura de respuestas JSON coherente
- 🧪 Tests de integración para validar endpoints
- 📝 Documentación clara de la API

#### 🎯 Resultado:
- ✔️ API REST funcional y bien estructurada
- ✔️ Separación clara entre backend y frontend
- ✔️ Mayor flexibilidad para futuras integraciones

---
#### 📚 Lecciones Aprendidas
#### 📚Planificación arquitectónica anticipada: Definir claramente la arquitectura antes de comenzar el desarrollo para evitar cambios estructurales profundos
#### 📚Control de versiones temprano: Establecer el repositorio Git con la estructura correcta desde el inicio del proyecto
#### 📚Documentación continua: Actualizar la documentación en paralelo a los cambios de código para mantener la coherencia.
#### 📚Gestión ágil del cambio: Adaptar la metodología y herramientas para responder rápidamente a cambios de requisitos
#### 📚Pruebas de integración temprana: Validar la comunicación entre componentes desde las fases iniciales del desarrollo

### 🧪 Problema: Error en tests de EspacioServiceTest
📌 **Contexto:** Al implementar pruebas para EspacioService, aparecían errores porque los métodos getTitulo() y setTitulo() estaban siendo utilizados en lugar de getNombre() y setNombre().
⚠️ **Impacto:** Tests fallando y bloqueando la verificación de funcionalidades clave.

#### ✅ Solución:
- Identificación de inconsistencias entre nombres de métodos en las clases de modelos (Tarea)
- Corrección de los métodos en tests (setTitulo/getTitulo → setNombre/getNombre)
- Estandarización de nomenclatura en todas las pruebas
- Verificación de coherencia con la implementación real

#### 🎯 Resultado:
✔️ Tests ejecutándose correctamente
✔️ Aumento de cobertura de 27% a 76.47%
✔️ Código más mantenible y coherente

### 🧪 Problema: MissingMethodInvocationException en Mockito
📌 **Contexto:** Al intentar configurar mocks en EspacioServiceTest, aparecía el error MissingMethodInvocationException cuando se intentaba hacer when(espacio1.getTareas()).thenReturn(tareas).
⚠️ **Impacto:** Los tests fallaban con mensajes confusos y no se podía aumentar la cobertura.

### ✅ Solución:
- Identificación del problema: espacio1 no era un mock sino un objeto real
- Creación de mock específico para el test en cuestión:
- ✔️ Espacio espacioMock = mock(Espacio.class);
- ✔️ when(espacioRepository.findById(1L)).thenReturn(Optional.of(espacioMock));
- ✔️ when(espacioMock.getTareas()).thenReturn(tareas);

### 🧪 Problema: Reestructuración del enfoque de pruebas para mantener objetos reales y mocks claramente separados
#### Resultado:
- Tests estables y sin excepciones de Mockito
- Mayor claridad en la estructura de pruebas
- Mejor mantenibilidad del código de test
- Problema: Cobertura incompleta en TareaRestController
- Contexto: El controlador TareaRestController solo tenía 24% de cobertura, muy lejos del 70% requerido.
- Impacto: Riesgo de funcionalidades no probadas en APIs críticas.

#### ✅ Solución:
- 📊 Análisis de métodos no cubiertos (PUT, DELETE, toggle-completada)
- 🧪 Implementación de tests para todos los endpoints:
- ✔️ Pruebas de actualización de tareas
- ✔️ Pruebas de eliminación de tareas
- ✔️ Pruebas de toggle-completada
- 🔍 Pruebas de casos de éxito y error (NOT_FOUND)
- 📝 Asegurar que todos los caminos lógicos estén probados

#### 🎯 Resultado:
- Aumento de cobertura del 24% al 100%
- Mayor confianza en la funcionalidad del API
- Documentación implícita del comportamiento esperado
- Problema: Integración entre frontend y backend
- Contexto: Necesidad de conectar las vistas con la API REST en servidores separados (puertos 8080 y 8081).
- Impacto: Imposibilidad de mostrar y manipular datos desde el frontend.

#### ✅ Solución:
- 🔧 Configuración de CORS en el backend para permitir peticiones desde localhost:8081
- 📝 Implementación de servicio JavaScript para comunicación con APIs
- 🎨 Aplicación correcta del tema Reino MIMO en la UI
- 🔄 Gestión de estados de carga y errores en la interfaz

#### 🎯 Resultado:
- ✔️ Comunicación fluida entre frontend y backend
- ✔️ Experiencia de usuario coherente con el tema Reino MIMO
- ✔️ Manejo adecuado de estados y errores

### 🧪 Problema: Mantenimiento de coherencia en nombres de métodos
📌 **Contexto**: Inconsistencia entre nombres de métodos en interfaces (find, obtener) y sus implementaciones.
⚠️ **Impacto**: Confusión, errores y dificultad en el mantenimiento.

#### ✅ Solución:
- 📋 Auditoría completa de interfaces y clases
- 🔄 Estandarización de nomenclatura:
- 📌 Métodos find en repositorios
- 📆 Nombres consistentes entre interfaces e implementaciones
- 📝 Actualización de todos los tests y llamadas
- 🔍 Revisión cruzada para asegurar coherencia
- 🎯 Resultado:
- ✔️ Código más legible y mantenible
- ✔️ Reducción de errores por confusión
- ✔️ Mayor consistencia en toda la base de código

---
#### 📚 Lecciones Aprendidas
#### 📚 Estandarización temprana: Establecer convenciones de nomenclatura al inicio del proyecto para evitar inconsistencias.
#### 📚 Pruebas continuas: Implementar tests desde el principio, no como un paso final, para detectar problemas temprano.
#### 📚 Claridad en mocks: Mantener una clara separación entre objetos reales y mocks en pruebas para evitar confusiones.
#### 📚 Pruebas completas: Asegurar que todos los caminos de código estén cubiertos, considerando tanto éxitos como errores.
#### 📚 Diseño frontend-backend: Planificar la comunicación entre capas desde el principio para evitar problemas de integración.

### 🚨 Problema: Error al crear tareas desde la interfaz websim.ai
📌 **Contexto**: Al implementar la interfaz alternativa con websim.ai, las peticiones para crear tareas fallaban con el error "Failed to fetch".
⚠️ **Impacto**: Imposibilidad de utilizar la funcionalidad principal de creación de tareas desde la versión alternativa.

#### 🎯 Solución:
🔍 **Diagnóstico de comunicación entre componentes**
- ✔️ Identificación de conflicto en WebsimController.java que capturaba solicitudes /api/tareas
- ✔️ Detección de falta de asignación de usuario en tareas nuevas
- ✔️ Corrección de configuración de puertos (8082 en backend, 8081 en frontend)

🔧 **Implementación**:
- ✔️ Modificación de TareaRestController.java para asignar usuario por defecto:
```
@PostMapping
public ResponseEntity<Tarea> createTarea(@RequestBody Tarea tarea) {
    // Si no tiene usuario asignado, asignar el usuario predeterminado (id=1)
    if (tarea.getUsuario() == null) {
        Usuario usuarioPredeterminado = new Usuario();
        usuarioPredeterminado.setId(1L);
        tarea.setUsuario(usuarioPredeterminado);
    }
    
    Tarea nuevaTarea = tareaService.save(tarea);
    return ResponseEntity.status(HttpStatus.CREATED).body(nuevaTarea);
}
```
- ✔️ Corrección de URLs de referencia al backend en ambiente de desarrollo
### 🎯 Resultado:
- ✔️ Creación exitosa de tareas desde websim.ai
- ✔️ Mayor robustez en el manejo de datos incompletos
- ✔️ Comunicación efectiva entre componentes separados (frontend-backend)
- ✔️ Solución que respeta el modelo de datos y relaciones de la aplicación

#### 🛠️ Correcciones Implementadas - 15 de Abril de 2025
🔧 **Problema**: Error de sintaxis en SecurityConfig
📌 **Contexto**: Se encontró un carácter / al final de la línea en el método authorizeHttpRequests() de SecurityConfig.
⚠️ **Impacto**: Compilación fallida de la aplicación.

#### ✅ Solución:
- ✔️ Eliminado el carácter / erróneo después de .permitAll()
- ✔️ Agregado PasswordEncoder como bean en SecurityConfig

#### 🎯 Resultado:
- ✔️ Compilación exitosa
- ✔️ Arranque correcto de la aplicación
- ✔️ Configuración de seguridad funcionando

🔧 **Problema**: Método inválido en EspacioRepositoryTest
📌 **Contexto**: Se encontró una definición de método dentro de otro método en el test testFindByNombre.
⚠️ **Impacto**: Error de sintaxis en Java y compilación fallida.

#### ✅ Solución:
- ✔️ Eliminado método anidado inválido
- ✔️ Reestructurado el test para usar directamente el método findByNombre
- ✔️ Adaptado las aserciones al tipo de retorno correcto (Espacio en lugar de Optional<Espacio>)

#### 🎯 Resultado:
- ✔️ Test compila y ejecuta correctamente
- ✔️ Mayor claridad en el código
- ✔️ Verificación adecuada del comportamiento del repositorio

🔧 **PProblema**: Inconsistencia de tipos entre Espacio y Optional<Espacio>
📌 **Contexto**: Varios errores de tipo al manejar resultados de métodos entre servicios y repositorios.
⚠️ **Impacto**: Tests fallando, verificación incompleta de la funcionalidad.

#### ✅ Solución:
- ✔️ Ajustado los tipos en los tests para coincidir con la implementación real
- ✔️ Corregido métodos mock en EspacioServiceTest
- ✔️ Adaptado todas las aserciones para verificar el tipo correcto

#### 🎯 Resultado:
- ✔️ Coherencia entre implementación y pruebas
- ✔️ Eliminación de errores de tipo
- ✔️ Tests ejecutándose correctamente

#### 📊 Estado actual de cobertura
**SecurityConfig**: 100% (corregido hoy)
**EspacioRepositoryTest**: Funcionando correctamente
**EspacioServiceTest**: Funcionando correctamente tras ajustes de tipos
**Aplicación**: Arrancando correctamente en puerto 8082
**Pendiente**: Mejorar cobertura en EspacioRestController (actualmente 23%)

#### 📝 Lecciones aprendidas:
- ✔️ Importancia de la coherencia de tipos entre interfaces, implementaciones y pruebas
- ✔️ Validar la sintaxis correcta en archivos de configuración críticos
- ✔️ Asegurar la correcta implementación de beans esenciales como PasswordEncoder
- ✔️ Mantener coherencia entre lo que devuelve el repositorio y lo que espera el servicio

### 🧪 Problema: Tests del frontend fallando con errores 404
📌 **Contexto:** Los tests de TareaControllerTest esperaban un controlador REST, pero el controlador real era un controlador MVC con Thymeleaf.
⚠️ **Impacto:** Cobertura de pruebas baja (36.48%) y tests fallando con errores 404.

#### ✅ Solución:
- 🔍 Identificación de la discrepancia entre tipos de controladores
- 🔄 Modificación de tests para probar correctamente un controlador MVC:
  - ✔️ Cambio de rutas REST (/api/tareas) a rutas MVC (/tareas)
  - ✔️ Verificación de vistas devueltas en lugar de respuestas JSON
  - ✔️ Prueba de redirecciones en lugar de códigos HTTP específicos
- 🛠️ Corrección del test de eliminación para usar when() en lugar de doNothing()

#### 🎯 Resultado:
- ✔️ Aumento de cobertura del frontend de 36.48% a 44.64%
- ✔️ Tests pasando correctamente
- ✔️ Mejor comprensión de la estructura de la aplicación

### 🔄 Problema: Comunicación frontend-backend configurada correctamente
📌 **Contexto:** Necesidad de verificar que el frontend (puerto 8081) se comunique adecuadamente con el backend (puerto 8082).
⚠️ **Impacto:** Posibles errores en la creación, listado y gestión de tareas.

#### ✅ Solución:
- 🔧 Configuración de CORS en backend para aceptar peticiones desde localhost:8081
- 🌐 Verificación de URLs correctas en TareaApiService
- 🔄 Implementación de mapeo adecuado entre campos (titulo → nombre)
- 🧪 Pruebas manuales de creación y listado de tareas

#### 🎯 Resultado:
- ✔️ Comunicación exitosa entre frontend y backend
- ✔️ Tareas creadas correctamente desde el frontend
- ✔️ Listado de tareas funcionando adecuadamente



