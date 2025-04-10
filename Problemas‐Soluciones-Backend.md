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