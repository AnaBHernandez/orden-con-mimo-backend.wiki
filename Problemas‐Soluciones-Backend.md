# 🏰 Problemas y Soluciones de la Torre del Consejo (Backend)
---
## 🛠️ Organización de los Archivos Reales
### ❌ Problema: Los pergaminos vacíos no son reconocidos por los registros reales (Git)
📌 **Contexto:** Los registros reales (Git) no incluían cámaras vacías (directorios) en el archivo histórico.  
⚠️ **Impacto:** Estructura incompleta del palacio al clonar los archivos.  
#### ✅ Solución:  
- ✔️ Pergaminos en blanco (`.gitkeep`) en todas las cámaras necesarias
- ✔️ Documentación de la convención real para futuros escribas
---
### ❌ Problema: Limitaciones en los Anales del Reino (Confluence)
📌 **Contexto:** Los anales oficiales tenían limitaciones en su versión gratuita
⚠️ **Impacto:** Conocimientos del reino dispersos y difíciles de consultar
#### ✅ Solución:  
- 🔄 Migración a la Biblioteca Real (Wiki de GitHub)  
- 📄 Organización por secciones y provincias  
- 🔗 Referencias desde el Decreto Principal (README)  
#### 🎯 Resultado:  
- ✔️ Sabiduría del reino accesible a todos los habitantes
- ✔️ Mejor integración con los registros históricos
- ✔️ Control de versiones de los documentos sagrados
---
### ❌ Problema: Desorganización en las Tareas Reales (Jira)  
📌 **Contexto:** Confusión en la asignación de misiones
⚠️ **Impacto:** Dificultad para seguir el progreso del reino
#### ✅ Solución:  
- 📌 Organización por provincias MIMO  
- 🏗️ Misiones principales por componente del reino  
- 📆 Ciclos lunares de planificación (sprints semanales)  
- 🏷️ Sellos reales consistentes (etiquetas)  
#### 🎯 Resultado:  
- ✔️ Mejor visualización de las tareas del reino
- ✔️ Planificación clara para todos los habitantes
- ✔️ Organización coherente de las misiones reales
---
## 🧑‍💻 Las Cuatro Provincias del Reino (Implementación MIMO)  
### ❌ Problema: La lengua antigua no acepta acentos en nombres oficiales  
📌 **Contexto:** El lenguaje real (Java) no permite acentos en declaraciones oficiales (`enum`)  
⚠️ **Impacto:** Nombres incorrectos de las provincias MIMO  
#### ✅ Solución:  
- 📝 Pergamino auxiliar con el nombre verdadero (`displayName`)  
- ⚙️ Ceremonia de nombramiento con acentos (constructor)  
- 🔍 Método de proclamación (`getDisplayName()`)  
- ✍️ Decreto oficial para la representación (`toString()`)  
#### 🎯 Resultado:
- ✔️ Nombres correctos de las provincias
- ✔️ Fidelidad a la tradición MIMO
- ✔️ Compatibilidad con las leyes del reino
---
## 🖥️ El Gran Archivo del Reino (Base de Datos)  
### ❌ Problema: Alianza entre Territorios y Misiones (Relación bidireccional)  
📌 **Contexto:** Vínculo entre Espacios y Tareas  
⚠️ **Impacto:** Posibles contradicciones en los registros reales  
#### ✅ Solución:  
- ✔️ Pacto de jurisdicción (@OneToMany con mappedBy)
- ✔️ Métodos de ayuda para mantener el orden
- ✔️ Decreto de unión (Cascade) y limpieza (orphanRemoval)
- ✔️ Invocación diferida de aliados (FetchType.LAZY)
#### 🎯 Resultado:
- ✔️ Integridad de los registros reales
- ✔️ Persistencia correcta de alianzas
- ✔️ Verificación exitosa de los pactos
---
### ❌ Problema: Acceso a las Bóvedas del Reino (H2 Console)  
📌 **Contexto:** Los guardias reales (Spring Security) bloqueaban el acceso  
⚠️ **Impacto:** Imposible verificar el contenido de los archivos  
#### ✅ Solución:  
- ✔️ Decreto real de acceso (SecurityConfig)
- ✔️ Suspensión temporal de la protección ante ataques (CSRF)
- ✔️ Permisos especiales para ventanas mágicas (frameOptions)
#### 🎯 Resultado:
- ✔️ Acceso controlado a las bóvedas
- ✔️ Verificación de registros posible
- ✔️ Mejor desarrollo de los sistemas del reino
---
### ❌ Problema: Diferentes Territorios del Reino (Replit vs VS Code)
📌 **Contexto:** Necesidad de mantener la Torre del Consejo funcionando en diferentes territorios.
⚠️ **Impacto:** Incompatibilidades entre las tierras de Replit y las tierras de VS Code.
#### ✅ Solución:
- 🔧 Pergamino especial (`.replit`) para las tierras de Replit
- ⚙️ Decreto adaptable (`application.properties`) para funcionar en ambos territorios
- 📝 Registro de diferencias entre reinos y ajustes necesarios
#### 🎯 Resultado:
- ✔️ La Torre del Consejo se mantiene firme en ambos territorios
- ✔️ Los mensajeros reales trabajan de forma consistente
- ✔️ Las pruebas mágicas funcionan en ambas tierras
---
## 🧪 La Orden de los Magos (Testing y Calidad)
### ❌ Problema: Hechizos innecesarios en rituales mágicos (Stubbing en tests Mockito)
📌 **Contexto:** Al ejecutar rituales mágicos, aparecía el error `UnnecessaryStubbingException`
⚠️ **Impacto:** Fallos en los rituales de verificación y construcción
#### ✅ Solución:
- 🔍 Identificar encantamientos no usados mediante mensajes en cristales mágicos
- 🗑️ Eliminar hechizos no utilizados en los rituales
- ✅ Añadir versos de confirmación para elementos declarados pero no verificados
- 🧙‍♂️ Alternativamente, usar hechizos de indulgencia (`lenient()` o `@MockitoSettings(strictness = Strictness.LENIENT)`)
#### 🎯 Resultado:
- ✔️ Rituales mágicos más limpios y mantenibles
- ✔️ Mejor detección de encantamientos en desuso
- ✔️ Ceremonias exitosas con todos los rituales aprobados
---
### ❌ Problema: Medición de la magia del reino (JaCoCo)
📌 **Contexto:** Necesidad de verificar que al menos el 70% del reino está protegido por magia
⚠️ **Impacto:** Sin forma de medir la fuerza mágica
#### ✅ Solución:
- 🔧 Configuración del Orbe JaCoCo en el grimorio principal (pom.xml)
- 📊 Definición de reglas de protección mágica
- 📁 Asegurar estructura correcta sin duplicados de hechizos
- 🔍 Consulta del mapa mágico en /target/site/jacoco/
#### 🎯 Resultado:
- ✔️ Mapas detallados de la protección mágica
- ✔️ Identificación de áreas para reforzar
- ✔️ Cumplimiento del requisito >70% de cobertura mágica
---
## 🔄 Reconstrucción de las Torres
### ❌ Problema: Cambio en la Gran Arquitectura del Reino
📌 **Contexto:** Necesidad de separar la Torre del Consejo (backend) de la Torre del Salón Real (frontend).
⚠️ **Impacto:** Estructura del reino alterada, requiriendo nuevo plan.
#### ✅ Solución:
- 🔄 Rediseño del mapa de misiones reales (Jira)
- 🧩 Reorganización de tareas por provincias MIMO
- 📝 Creación de nuevos planos arquitectónicos
- 🔍 Revisión de dependencias entre torres
#### 🎯 Resultado:
- ✔️ Estructura más clara y mantenible del reino
- ✔️ Mejor visibilidad del progreso de construcción
- ✔️ Adaptación exitosa a los nuevos requisitos reales
---
### ❌ Problema: Renombramiento de los Registros Reales (Repositorio Git)
📌 **Contexto:** Necesidad de cambiar el nombre de los archivos históricos para reflejar la nueva estructura.
⚠️ **Impacto:** Confusión en rutas y referencias a los documentos antiguos.
#### ✅ Solución:
- 🔄 Cambio de nombre en la Biblioteca Central (GitHub)
- 🔗 Actualización de referencias en pergaminos locales
- 📋 Asegurar la sincronización de registros locales y centrales
- 📝 Actualización de referencias en todos los documentos oficiales
#### 🎯 Resultado:
- ✔️ Registros históricos correctamente renombrados
- ✔️ Sincronización exitosa de todos los archivos
- ✔️ Coherencia entre la nueva estructura y los nombres
---
## 📊 Administración del Reino
### ❌ Problema: Pérdida del Calendario Real
📌 **Contexto:** Al reconstruir las misiones en Jira, se perdió el calendario original.
⚠️ **Impacto:** Incertidumbre sobre los plazos de construcción del reino.
#### ✅ Solución:
- 📅 Creación de nuevos ciclos lunares (sprints)
- 🔄 Ajuste de fechas considerando el tiempo transcurrido
- 📋 Replanificación de misiones con nuevas dependencias
- 📊 Documentación del nuevo calendario real
#### 🎯 Resultado:
- ✔️ Calendario real actualizado y realista
- ✔️ Visibilidad clara de los plazos de construcción
- ✔️ Mejor seguimiento del progreso de las torres
---
### ❌ Problema: Inconsistencia en los Pergaminos Reales (Documentación)
📌 **Contexto:** Pergaminos desactualizados tras los cambios arquitectónicos.
⚠️ **Impacto:** Confusión sobre la estructura y funcionamiento del reino.
#### ✅ Solución:
- 📝 Actualización completa del Decreto Principal (README)
- 🏗️ Creación de pergaminos específicos de arquitectura
- 🔄 Migración de la documentación al lenguaje de los sabios (Markdown)
- 🔗 Referencias cruzadas entre pergaminos para mejor navegación
#### 🎯 Resultado:
- ✔️ Documentación coherente con la nueva estructura del reino
- ✔️ Mejor comprensión para nuevos habitantes
- ✔️ Mayor facilidad de mantenimiento de las crónicas
---
## 🖥️ Los Mensajeros Reales (Implementación Técnica)
### ❌ Problema: Comunicación Entre Torres
📌 **Contexto:** Necesidad de establecer rutas seguras entre la Torre del Consejo y la Torre del Salón Real.
⚠️ **Impacto:** Mensajeros rechazados y comunicación interrumpida.
#### ✅ Solución:
- ⚙️ Decreto real para mensajeros (CorsConfig) en la Torre del Consejo
- 🔐 Rutas específicas para mensajeros autorizados
- 🧪 Pruebas exhaustivas de envío de mensajes
- 📝 Registro de protocolos de comunicación
#### 🎯 Resultado:
- ✔️ Comunicación fluida entre ambas torres
- ✔️ Seguridad mantenida en todo el reino
- ✔️ Base sólida para la unidad del Reino MIMO
---
### ❌ Problema: Transformación de los Heraldos del Reino (Controladores Thymeleaf a REST)
📌 **Contexto:** Necesidad de convertir heraldos tradicionales en mensajeros modernos.
⚠️ **Impacto:** Cambios significativos en los protocolos de comunicación.
#### ✅ Solución:
- 🔄 Creación de una nueva orden de mensajeros (@RestController)
- 📊 Estructura de pergaminos (JSON) coherente y legible
- 🧪 Pruebas de los nuevos protocolos de mensajería
- 📝 Documentación clara de las rutas de comunicación
#### 🎯 Resultado:
- ✔️ Sistema de mensajería moderno y eficiente
- ✔️ Separación clara entre las torres del reino
- ✔️ Mayor flexibilidad para futuras alianzas
---
## 📚 Enseñanzas del Consejo Real
- 📚 Planificación arquitectónica anticipada: Diseñar los planos del reino antes de comenzar la construcción
- 📚 Control de registros históricos: Establecer los archivos con la estructura correcta desde los cimientos
- 📚 Documentación continua: Actualizar los pergaminos en paralelo a la construcción de las torres
- 📚 Administración ágil del cambio: Adaptar los métodos de construcción para responder a cambios en los deseos reales
- 📚 Pruebas de comunicación temprana: Verificar el funcionamiento de los mensajeros desde las primeras etapas
---
## 🧪 Desafíos de la Orden de los Magos (Testing)
### ❌ Problema: Error en los rituales de verificación (EspacioServiceTest)
📌 **Contexto:** Al realizar pruebas para el Registro de Territorios, aparecían errores porque se invocaban hechizos incorrectos (getTitulo/setTitulo en vez de getNombre/setNombre).
⚠️ **Impacto:** Rituales de verificación fallidos, impidiendo la confirmación de los territorios.
#### ✅ Solución:
- ✔️ Identificación de inconsistencias en los nombres de hechizos
- ✔️ Corrección de los encantamientos en los rituales (setTitulo/getTitulo → setNombre/getNombre)
- ✔️ Estandarización de la lengua mágica en todas las pruebas
- ✔️ Verificación de coherencia con los pergaminos reales
#### 🎯 Resultado:
- ✔️ Rituales ejecutándose correctamente
- ✔️ Aumento de la protección mágica de 27% a 76.47%
- ✔️ Hechizos más mantenibles y coherentes
---
### ❌ Problema: Invocación Fallida (MissingMethodInvocationException en Mockito)
📌 **Contexto:** Al configurar ilusiones mágicas en EspacioServiceTest, fallaba el hechizo when(espacio1.getTareas()).thenReturn(tareas).
⚠️ **Impacto:** Rituales fallidos con mensajes crípticos y protección mágica insuficiente.
#### ✅ Solución:
- ✔️ Identificación del problema: el territorio no era una ilusión sino un objeto real
- ✔️ Creación de una verdadera ilusión mágica para el ritual:
  - Espacio espacioMock = mock(Espacio.class);
  - when(espacioRepository.findById(1L)).thenReturn(Optional.of(espacioMock));
  - when(espacioMock.getTareas()).thenReturn(tareas);
- ✔️ Reestructuración de los rituales para separar claramente objetos reales e ilusiones
#### 🎯 Resultado:
- ✔️ Rituales estables y sin invocaciones fallidas
- ✔️ Mayor claridad en la estructura mágica
- ✔️ Mejor mantenimiento de los hechizos de protección
---
### ❌ Problema: Protección insuficiente en el Portal Real (TareaRestController)
📌 **Contexto:** El portal de comunicación de misiones solo tenía 24% de protección mágica, muy por debajo del 70% requerido por el Reino.
⚠️ **Impacto:** Riesgo de mensajes perdidos en rutas críticas.
#### ✅ Solución:
- 📊 Análisis de rutas desprotegidas (PUT, DELETE, toggle-completada)
- 🧪 Implementación de hechizos para todas las rutas:
  - ✔️ Protección para la actualización de misiones
  - ✔️ Protección para la eliminación de misiones
  - ✔️ Protección para cambios de estado
- 🔍 Rituales para casos de éxito y fracaso (NOT_FOUND)
- 📝 Asegurar que todos los senderos mágicos estén protegidos
#### 🎯 Resultado:
- ✔️ Aumento de la protección del 24% al 100%
- ✔️ Mayor confianza en los mensajeros reales
- ✔️ Documentación implícita de los protocolos de comunicación
---
### ❌ Problema: Unificación de las Torres del Reino
📌 **Contexto:** Necesidad de establecer comunicación entre las Salas Reales y los Consejeros en torres separadas (puertos 8082 y 8081).
⚠️ **Impacto:** Imposibilidad de mostrar el estado del reino en los Salones Reales.
#### ✅ Solución:
- 🔧 Decreto real para mensajeros (CORS) permitiendo el paso entre torres
- 📝 Creación de mensajeros personales (JavaScript) para la comunicación
- 🎨 Aplicación del emblema real (MIMO) en todos los salones
- 🔄 Gestión de situaciones de espera y errores en los mensajes
#### 🎯 Resultado:
- ✔️ Comunicación fluida entre todas las torres del reino
- ✔️ Experiencia de los ciudadanos coherente con la tradición MIMO
- ✔️ Manejo adecuado de situaciones imprevistas
---
## 🛠️ Problemas Específicos de la Torre del Consejo
### ❌ Problema: Misiones sin territorios asignados
📌 **Contexto:** Métodos incompletos para asignar misiones a territorios del reino.  
⚠️ **Impacto:** Misiones perdidas sin lugar en el mapa del reino.
#### ✅ Solución:  
- 🔄 Implementación del decreto para asignar misiones a territorios
- 🛠️ Corrección del censo de misiones por territorio
- 📝 Validación de la existencia de territorios antes de asignar misiones
- 💾 Registro adecuado de todas las asignaciones
#### 🎯 Resultado:
- ✔️ Misiones correctamente asignadas a sus territorios
- ✔️ Censo completo de misiones por territorio
- ✔️ Validación para evitar asignaciones incorrectas