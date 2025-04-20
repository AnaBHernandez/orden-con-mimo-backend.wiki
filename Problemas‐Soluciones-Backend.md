<dfii>

# 🛠️ Problemas y Soluciones del Backend
---

## 🛠️ Organización y Estructura del Proyecto
### ❌ Problema: Los directorios vacíos no son reconocidos por Git
📌 **Contexto:** Git no incluía directorios vacíos en el repositorio.  
⚠️ **Impacto:** Estructura incompleta del proyecto al clonar el repositorio.  
#### ✅ Solución:  
- ✔️ Archivos `.gitkeep` en todos los directorios necesarios  
- ✔️ Documentación de la convención para futuros desarrolladores  

---

### ❌ Problema: Limitaciones en Confluence
📌 **Contexto:** Confluence tenía limitaciones en su versión gratuita  
⚠️ **Impacto:** Documentación del proyecto dispersa y difícil de consultar  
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
📌 **Contexto:** Confusión en la asignación de tareas  
⚠️ **Impacto:** Dificultad para seguir el progreso del proyecto  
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
📌 **Contexto:** Java no permite acentos en declaraciones (`enum`)  
⚠️ **Impacto:** Nombres incorrectos de las categorías MIMO  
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
📌 **Contexto:** Vínculo entre entidades Espacio y Tarea  
⚠️ **Impacto:** Posibles inconsistencias en la base de datos  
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
📌 **Contexto:** Spring Security bloqueaba el acceso a la consola H2  
⚠️ **Impacto:** Imposible verificar el contenido de la base de datos  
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
📌 **Contexto:** Necesidad de mantener el backend funcionando en diferentes entornos  
⚠️ **Impacto:** Incompatibilidades entre Replit y VS Code  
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
📌 **Contexto:** Error `UnnecessaryStubbingException` en tests  
⚠️ **Impacto:** Fallos en las pruebas unitarias  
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
📌 **Contexto:** Necesidad de verificar que al menos el 70% del código está cubierto  
⚠️ **Impacto:** Sin forma de medir la cobertura  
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
📌 **Contexto:** Separar backend del frontend  
⚠️ **Impacto:** Requiere rediseñar la estructura  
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
📌 **Contexto:** Cambio de nombre del repositorio para reflejar la nueva estructura  
⚠️ **Impacto:** Confusión en rutas y referencias  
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
📌 **Contexto:** Al reconstruir Jira, se perdió el calendario  
⚠️ **Impacto:** Incertidumbre sobre plazos  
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
📌 **Contexto:** Documentación desactualizada tras cambios  
⚠️ **Impacto:** Confusión sobre estructura y funcionamiento  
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
📌 **Contexto:** Establecer comunicación segura  
⚠️ **Impacto:** Peticiones rechazadas  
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
📌 **Contexto:** Migración de MVC a REST  
⚠️ **Impacto:** Cambios en interfaces  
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

## 📚 Lecciones Aprendidas
- 📚 Planificación arquitectónica anticipada  
- 📚 Control de repositorio desde el inicio  
- 📚 Documentación continua  
- 📚 Gestión ágil y adaptable  
- 📚 Pruebas de comunicación desde etapas tempranas  

---

## 🧪 Desafíos de Testing
### ❌ Problema: Error en los tests de `EspacioService`
📌 **Contexto:** Inconsistencias en nombres de métodos (`getTitulo/setTitulo` vs `getNombre/setNombre`)  
⚠️ **Impacto:** Fallos en tests  
#### ✅ Solución:
- ✔️ Identificar inconsistencias  
- ✔️ Estandarizar a `setNombre/getNombre`  
- ✔️ Coherencia con entidades  
- ✔️ Cobertura aumentada de 27% a 76.47%  

---

### ❌ Problema: `MissingMethodInvocationException` en Mockito
📌 **Contexto:** Configuración incorrecta de mocks  
⚠️ **Impacto:** Tests fallidos  
#### ✅ Solución:
- ✔️ Identificar el problema: objeto no era mock  
- ✔️ Usar mock correcto:  
```java
Espacio espacioMock = mock(Espacio.class);
when(espacioRepository.findById(1L)).thenReturn(Optional.of(espacioMock));
when(espacioMock.getTareas()).thenReturn(tareas);
