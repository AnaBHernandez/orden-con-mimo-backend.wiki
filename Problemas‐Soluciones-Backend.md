# 🛠️ Problemas y Soluciones del Backend
---

## 📋 Índice
1. [Organización y Estructura del Proyecto](#organización-y-estructura-del-proyecto)
2. [Implementación de las Categorías MIMO](#implementación-de-las-categorías-mimo)
3. [Base de Datos](#base-de-datos)
4. [Testing y Calidad](#testing-y-calidad)
   - [Problemas con Mockito](#problema-unnecessarystubbingexception-en-tests-mockito)
   - [Configuración de JaCoCo](#problema-configuración-de-jacoco)
   - [Mejora de Cobertura](#mejora-de-cobertura-de-tests)
5. [Reestructuración del Proyecto](#reestructuración-del-proyecto)
6. [Gestión del Proyecto](#gestión-del-proyecto)
7. [Comunicación API REST](#comunicación-api-rest)

---

## 📊 Resumen Ejecutivo
Este documento recopila las lecciones aprendidas y soluciones implementadas durante el desarrollo del backend, con un enfoque especial en la mejora continua y la calidad del código. La cobertura de pruebas se incrementó del 67.10% al 76.31%, superando así el requisito mínimo del 70%. Se implementaron mejoras significativas en la estructura del proyecto, la seguridad, y la integración entre los diferentes componentes.

---

## 🛠️ Organización y Estructura del Proyecto
### ❌ Problema: Los directorios vacíos no son reconocidos por Git
📌 **Contexto:** Git no incluía directorios vacíos en el repositorio.  
⚠️ **Impacto:** Estructura incompleta del proyecto al clonar el repositorio.  
#### ✅ Solución:  
- ✔️ Archivos `.gitkeep` en todos los directorios necesarios  
- ✔️ Documentación de la convención para futuros desarrolladores  
#### 🎯 Resultado:
- ✔️ Estructura completa del proyecto
- ✔️ Documentación clara para nuevos miembros
- ✔️ Mantenimiento simplificado

---

### ❌ Problema: Limitaciones en Confluence
📌 **Contexto:** Confluence tenía limitaciones en su versión gratuita.  
⚠️ **Impacto:** Documentación del proyecto dispersa y difícil de consultar.  
#### ✅ Solución:  
- 🔄 Migración a Wiki de GitHub  
- 📄 Organización por secciones y componentes  
- 🔗 Referencias desde el README principal  
#### 🎯 Resultado:  
- ✔️ Documentación accesible para todo el equipo  
- ✔️ Mejor integración con el repositorio  
- ✔️ Control de versiones de la documentación  

---

### ❌ Problema: Desorganización en Jira
📌 **Contexto:** Confusión en la asignación de tareas.  
⚠️ **Impacto:** Dificultad para seguir el progreso del proyecto.  
#### ✅ Solución:  
- 📌 Organización por categorías MIMO  
- 🏗️ Tareas principales por componente  
- 📆 Sprints semanales  
- 🏷️ Etiquetas consistentes  
#### 🎯 Resultado:  
- ✔️ Mejor visualización de las tareas  
- ✔️ Planificación clara para todo el equipo  
- ✔️ Organización coherente de las tareas  

---

## 🧑‍💻 Implementación de las Categorías MIMO
### ❌ Problema: Java no acepta acentos en nombres de enum
📌 **Contexto:** Java no permite acentos en declaraciones (`enum`).  
⚠️ **Impacto:** Nombres incorrectos de las categorías MIMO.  
#### ✅ Solución:  
- 📝 Campo adicional con el nombre correcto (`displayName`)  
- ⚙️ Constructor con acentos  
- 🔍 Método de acceso (`getDisplayName()`)  
- ✍️ Sobreescritura de representación (`toString()`)  
#### 🎯 Resultado:
- ✔️ Nombres correctos de las categorías  
- ✔️ Fidelidad a los nombres originales  
- ✔️ Compatibilidad con Java  

---

## 🖥️ Base de Datos
### ❌ Problema: Relación bidireccional entre Espacios y Tareas
📌 **Contexto:** Vínculo entre entidades Espacio y Tarea.  
⚠️ **Impacto:** Posibles inconsistencias en la base de datos.  
#### ✅ Solución:  
- ✔️ Configuración @OneToMany con `mappedBy`  
- ✔️ Métodos helper para mantener la consistencia  
- ✔️ Configuración `cascade` y `orphanRemoval`  
- ✔️ Configuración lazy loading (`FetchType.LAZY`)  
#### 🎯 Resultado:
- ✔️ Integridad de datos garantizada  
- ✔️ Persistencia correcta de relaciones  
- ✔️ Verificación exitosa en tests  

---

### ❌ Problema: Acceso a la consola H2
📌 **Contexto:** Spring Security bloqueaba el acceso a la consola H2.  
⚠️ **Impacto:** Imposible verificar el contenido de la base de datos.  
#### ✅ Solución:  
- ✔️ Configuración personalizada en `SecurityConfig`  
- ✔️ Deshabilitación temporal de `CSRF`  
- ✔️ Configuración de `frameOptions`  
#### 🎯 Resultado:
- ✔️ Acceso controlado a la consola H2  
- ✔️ Verificación de datos posible  
- ✔️ Mejor experiencia de desarrollo  

---

### ❌ Problema: Compatibilidad entre Replit y VS Code
📌 **Contexto:** Necesidad de mantener el backend funcionando en diferentes entornos.  
⚠️ **Impacto:** Incompatibilidades entre Replit y VS Code.  
#### ✅ Solución:
- 🔧 Archivo de configuración (`.replit`) para Replit  
- ⚙️ Propiedades configurables (`application.properties`)  
- 📝 Documentación de diferencias entre entornos  
#### 🎯 Resultado:
- ✔️ Funcionamiento consistente en ambos entornos  
- ✔️ API accesible desde cualquier entorno  
- ✔️ Tests funcionales en ambos entornos  

---

## 🧪 Testing y Calidad
### ❌ Problema: `UnnecessaryStubbingException` en tests Mockito
📌 **Contexto:** Error `UnnecessaryStubbingException` en tests.  
⚠️ **Impacto:** Fallos en las pruebas unitarias.  
#### ✅ Solución:
- 🔍 Identificar stubs no utilizados  
- 🗑️ Eliminar stubs innecesarios  
- ✅ Añadir verificaciones cuando sea necesario  
- 🧙‍♂️ Alternativamente, usar `lenient()` o `@MockitoSettings(strictness = Strictness.LENIENT)`  
#### 🎯 Resultado:
- ✔️ Tests más limpios y mantenibles  
- ✔️ Mejor detección de código no utilizado  
- ✔️ Ejecución exitosa de todos los tests  

---

### ❌ Problema: Configuración de JaCoCo
📌 **Contexto:** Necesidad de verificar que al menos el 70% del código está cubierto.  
⚠️ **Impacto:** Sin forma de medir la cobertura.  
#### ✅ Solución:
- 🔧 Configuración de JaCoCo en `pom.xml`  
- 📊 Definición de reglas de cobertura  
- 📁 Estructura correcta sin duplicados  
- 🔍 Acceso a reportes en `/target/site/jacoco/`  
#### 🎯 Resultado:
- ✔️ Reportes detallados de cobertura  
- ✔️ Identificación de áreas a mejorar  
- ✔️ Cobertura mayor al 70%  

---

## 🔄 Reestructuración del Proyecto
### ❌ Problema: Cambio en la arquitectura del proyecto
📌 **Contexto:** Separar backend del frontend.  
⚠️ **Impacto:** Requiere rediseñar la estructura.  
#### ✅ Solución:
- 🔄 Rediseño de tareas en Jira  
- 🧩 Organización por categorías MIMO  
- 📝 Nuevos diagramas de arquitectura  
- 🔍 Revisión de dependencias  
#### 🎯 Resultado:
- ✔️ Estructura clara y mantenible  
- ✔️ Visibilidad del progreso  
- ✔️ Adaptación exitosa a nuevos requisitos  

---

### ❌ Problema: Renombramiento del repositorio Git
📌 **Contexto:** Cambio de nombre del repositorio para reflejar la nueva estructura.  
⚠️ **Impacto:** Confusión en rutas y referencias.  
#### ✅ Solución:
- 🔄 Cambio de nombre en GitHub  
- 🔗 Actualización de rutas locales  
- 📋 Sincronización de repositorios  
- 📝 Actualización de la documentación  
#### 🎯 Resultado:
- ✔️ Repositorio correctamente renombrado  
- ✔️ Sincronización de código  
- ✔️ Coherencia en estructura y nombres  

---

## 📊 Gestión del Proyecto
### ❌ Problema: Pérdida del calendario de sprints
📌 **Contexto:** Al reconstruir Jira, se perdió el calendario.  
⚠️ **Impacto:** Incertidumbre sobre plazos.  
#### ✅ Solución:
- 📅 Nuevos sprints  
- 🔄 Ajuste de fechas  
- 📋 Replanificación con dependencias  
- 📊 Documentación del nuevo calendario  
#### 🎯 Resultado:
- ✔️ Calendario actualizado  
- ✔️ Visibilidad clara de los plazos  
- ✔️ Mejor seguimiento del progreso  

---

### ❌ Problema: Inconsistencia en la documentación
📌 **Contexto:** Documentación desactualizada tras cambios.  
⚠️ **Impacto:** Confusión sobre estructura y funcionamiento.  
#### ✅ Solución:
- 📝 Actualización completa del `README`  
- 🏗️ Documentos específicos de arquitectura  
- 🔄 Migración a Markdown  
- 🔗 Referencias cruzadas  
#### 🎯 Resultado:
- ✔️ Documentación coherente  
- ✔️ Mejor comprensión para nuevos miembros  
- ✔️ Mantenimiento más fácil  

---

## 🖥️ Comunicación API REST
### ❌ Problema: Comunicación entre frontend y backend
📌 **Contexto:** Establecer comunicación segura.  
⚠️ **Impacto:** Peticiones rechazadas.  
#### ✅ Solución:
- ⚙️ Configuración CORS  
- 🔐 Rutas seguras  
- 🧪 Pruebas de comunicación  
- 📝 Documentación de protocolos  
#### 🎯 Resultado:
- ✔️ Comunicación fluida  
- ✔️ Seguridad mantenida  
- ✔️ Base para integración futura  

---

### ❌ Problema: Conversión de controladores Thymeleaf a REST
📌 **Contexto:** Migración de MVC a REST.  
⚠️ **Impacto:** Cambios en interfaces.  
#### ✅ Solución:
- 🔄 Controladores REST (`@RestController`)  
- 📊 Estructura JSON clara  
- 🧪 Pruebas de endpoints  
- 📝 Documentación de rutas API  
#### 🎯 Resultado:
- ✔️ API REST moderna  
- ✔️ Separación frontend-backend  
- ✔️ Flexibilidad para integraciones  

---

## 🧪 Mejora de Cobertura de Tests
### ❌ Problema: Baja cobertura general del proyecto (67.10%)
📌 **Contexto:** La cobertura de tests estaba por debajo del requisito mínimo del 70%.  
⚠️ **Impacto:** Riesgo de no aprobar la evaluación del proyecto.  
📊 **Métricas:** 67.10% de cobertura inicial.
#### ✅ Solución:
- 🔍 Análisis detallado de componentes con baja cobertura
- 🧪 Implementación prioritaria de tests para clases críticas
- 📊 Monitoreo constante del progreso con JaCoCo
- 🔄 Corrección de errores en tests existentes
#### 🎯 Resultado:
- ✔️ Aumento de la cobertura general al 76.31%
- ✔️ Superación del requisito mínimo del 70%
- ✔️ Mejor calidad y robustez del código

---

### ❌ Problema: Cobertura extremadamente baja en EspacioService (20%)
📌 **Contexto:** La clase `EspacioService` apenas tenía tests.  
⚠️ **Impacto:** Componente crítico sin verificación adecuada.  
📊 **Métricas:** Cobertura inicial del 20%.
#### ✅ Solución:
- 🧪 Implementación de tests para todos los métodos CRUD
- 🔄 Inclusión de casos de éxito y error
- 🔍 Verificación de relaciones entre entidades
- ⚙️ Configuración correcta de mocks y dependency injection
#### 🎯 Resultado:
- ✔️ Aumento de cobertura del 20% al 60%
- ✔️ Mayor confiabilidad en las operaciones de espacios
- ✔️ Detección temprana de posibles regresiones

---

### ❌ Problema: Baja cobertura en OrdenconmimoApplication (40%)
📌 **Contexto:** La clase principal de la aplicación apenas se probaba.  
⚠️ **Impacto:** Posibles problemas en el arranque de la aplicación.  
📊 **Métricas:** Cobertura inicial del 40%.
#### ✅ Solución:
- 🧪 Test de carga del contexto de Spring
- 🔄 Prueba directa del método `main()`
- 🔍 Verificación de beans esenciales
- ⚙️ Comprobación del arranque sin excepciones
#### 🎯 Resultado:
- ✔️ Aumento de cobertura al 100%
- ✔️ Garantía de funcionamiento correcto de la clase principal
- ✔️ Detección temprana de problemas de configuración

---

### ❌ Problema: Baja cobertura en PasswordEncoder (28.57%)
📌 **Contexto:** Implementación crítica de seguridad sin tests adecuados.  
⚠️ **Impacto:** Posibles vulnerabilidades no detectadas.  
📊 **Métricas:** Cobertura inicial del 28.57%.
#### ✅ Solución:
- 🧪 Tests para codificación de contraseñas
- 🔍 Verificación de coincidencia correcta
- 🔄 Pruebas con diferentes tipos de entrada
- ⚙️ Manejo de casos especiales y excepciones
#### 🎯 Resultado:
- ✔️ Aumento de cobertura al 100%
- ✔️ Verificación completa del comportamiento
- ✔️ Sistema de seguridad probado exhaustivamente

---

### ❌ Problema: Baja cobertura en TareaServiceImpl (51.90%)
📌 **Contexto:** Tests insuficientes para un componente crítico del sistema.  
⚠️ **Impacto:** Posibles errores no detectados en la gestión de tareas.  
📊 **Métricas:** Cobertura inicial del 51.90%.
#### ✅ Solución:
- 🧪 Tests para operaciones CRUD completas
- 🔍 Pruebas específicas para las categorías MIMO
- 🔄 Tests para gestión de relaciones
- ⚙️ Verificación de actualizaciones parciales
#### 🎯 Resultado:
- ✔️ Aumento de cobertura al 58.75%
- ✔️ Mayor confiabilidad en operaciones de tareas
- ✔️ Detección temprana de regresiones

---

### ❌ Problema: Confusión entre interfaz y clase concreta en EspacioService
📌 **Contexto:** Los tests asumían que `EspacioService` era una interfaz, cuando era una clase concreta.  
⚠️ **Impacto:** Errores de compilación y fallos en tests.  
📊 **Métricas:** 5 tests afectados.
#### ✅ Solución:
- 🔧 Adaptación de tests para tratar `EspacioService` como clase concreta
- 🔄 Uso de `@InjectMocks` en lugar de mockear la interfaz
- 📝 Documentación clara de la estructura del servicio
- ⚙️ Corrección de inyección de dependencias
#### 🎯 Resultado:
- ✔️ Tests consistentes con la implementación real
- ✔️ Eliminación de errores de compilación
- ✔️ Mayor claridad en la arquitectura del sistema

---

### ❌ Problema: Método setUsuarioId inexistente en Espacio
📌 **Contexto:** Los tests intentaban llamar a `espacio.setUsuarioId()` pero este método no existía.  
⚠️ **Impacto:** Errores de compilación y fallos en tests.  
📊 **Métricas:** 8 tests afectados.
#### ✅ Solución:
- 🔧 Creación de objetos Usuario en los tests
- 🔄 Uso del método `setUsuario(usuario)` existente
- 🔍 Adaptación de verificaciones para relaciones correctas
- ⚙️ Uso del modelo de dominio real en los tests
#### 🎯 Resultado:
- ✔️ Tests alineados con el modelo de dominio real
- ✔️ Verificación adecuada de relaciones entre entidades
- ✔️ Eliminación de errores de compilación

---

### ❌ Problema: Errores en la carga del contexto de Spring en tests
📌 **Contexto:** `UnsatisfiedDependencyException` al intentar inyectar beans.  
⚠️ **Impacto:** Tests fallidos o lentos.  
📊 **Métricas:** 6 clases de test afectadas.
#### ✅ Solución:
- 🔧 Eliminación de dependencia del contexto de Spring donde no era necesario
- 🔄 Instanciación directa de objetos para tests unitarios
- 🔍 Uso de `@ExtendWith(MockitoExtension.class)` para gestionar mocks
- ⚙️ Implementación de `@BeforeEach` para inicializar objetos
#### 🎯 Resultado:
- ✔️ Tests más rápidos sin dependencia del contexto
- ✔️ Ejecución exitosa de todos los tests
- ✔️ Mayor aislamiento de componentes en testing

---

### ❌ Problema: Errores de verificación en Mockito
📌 **Contexto:** Fallos con `UnnecessaryStubbingException` y `MissingMethodInvocationException`.  
⚠️ **Impacto:** Tests inestables y difíciles de mantener.  
📊 **Métricas:** 12 tests afectados.
#### ✅ Solución:
- 🔧 Uso correcto de `verify()` para confirmar interacciones
- 🗑️ Eliminación de stubs innecesarios
- 🔍 Uso de `@MockitoSettings(strictness = Strictness.LENIENT)` cuando era apropiado
- ⚙️ Configuración correcta de mocks antes de su uso
#### 🎯 Resultado:
- ✔️ Tests más robustos y mantenibles
- ✔️ Mejor detección de problemas reales
- ✔️ Reducción de falsos positivos

---

### ❌ Problema: Dificultad para probar relaciones entre entidades
📌 **Contexto:** Relaciones bidireccionales complejas entre `Espacio`, `Tarea` y `Usuario`.  
⚠️ **Impacto:** Tests frágiles y propensos a fallos.  
📊 **Métricas:** 10 tests afectados.
#### ✅ Solución:
- 🔧 Creación de objetos relacionados en el método `setUp()`
- 🔄 Establecimiento correcto de relaciones bidireccionales
- 🔍 Inicialización de colecciones para evitar NullPointerException
- ⚙️ Verificación explícita de la integridad de relaciones
#### 🎯 Resultado:
- ✔️ Tests más estables y confiables
- ✔️ Mejor verificación de la integridad del modelo
- ✔️ Detección temprana de problemas en relaciones

---

## 📊 Resumen Final de Cobertura
- Cobertura general inicial: 67.10%
- Cobertura general final: 76.31%
- PasswordEncoder.java: 100% (desde 28.57%)
- OrdenconmimoApplication.java: 100% (desde 40%)
- EspacioService.java: 60% (desde 20%)
- TareaServiceImpl.java: 58.75% (desde 51.90%)
- Usuario.java: 55.38%

---

## 📚 Lecciones Aprendidas
1. 📚 Planificación arquitectónica anticipada
2. 📚 Control de repositorio desde el inicio
3. 📚 Documentación continua
4. 📚 Gestión ágil y adaptable
5. 📚 Pruebas de comunicación desde etapas tempranas
6. 📚 Diseñar tests considerando la estructura real de clases
7. 📚 Establecer correctamente relaciones en tests
8. 📚 Evitar dependencias innecesarias del contexto de Spring
9. 📚 Usar correctamente Mockito para evitar falsos positivos
10. 📚 Monitorear continuamente la cobertura de tests