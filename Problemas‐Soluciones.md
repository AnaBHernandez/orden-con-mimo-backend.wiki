# 🚀 Problemas y Soluciones  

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

🎯 Resultado:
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

🎯 Resultado:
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

🎯 Resultado:
- ✔️ Acceso exitoso
- ✔️ Verificación posible
- ✔️ Mejor desarrollo

### 🔄 Problema: Configuración del entorno entre Replit y VS Code
📌 **Contexto:** Necesidad de mantener el proyecto funcionando tanto en Replit como en VS Code.
⚠️ **Impacto:** Diferencias en la configuración y comportamiento entre ambos entornos.

#### ✅ Solución:
- 🔧 Configuración específica en `.replit` para el entorno Replit
- ⚙️ Ajuste de `application.properties` para funcionar en ambos entornos
- 📝 Documentación de las diferencias y configuraciones necesarias

🎯 Resultado:
✔️ Proyecto ejecutándose correctamente en ambos entornos
✔️ Flujo de trabajo consistente
✔️ Tests pasando en ambas plataformas

## 🧪 Testing y Calidad de Código
### 🚨 Problema: Stubbing innecesario en tests Mockito
📌 **Contexto:** Al ejecutar tests con Mockito, aparecía `UnnecessaryStubbingException`
⚠️ **Impacto:** Fallos en la ejecución de pruebas y build
#### ✅ Solución:
- 🔍 Identificar stubs no utilizados mediante mensajes de error
- 🗑️ Eliminar configuraciones de mock que no se utilizan
- ✅ Añadir aserciones para variables declaradas pero no verificadas
- 🧙‍♂️ Alternativamente, usar `lenient()` o `@MockitoSettings(strictness = Strictness.LENIENT)`
🎯 Resultado:
- ✔️ Tests más limpios y mantenibles
- ✔️ Mejor detección de código no utilizado
- ✔️ Build exitoso y tests pasando
---
### 📊 Problema: Integración de JaCoCo para cobertura
🔍 Problema: JaCoCo configuración duplicada
📌 Contexto: Etiqueta <build> duplicada en pom.xml
⚠️ Impacto: Error en la construcción del proyecto

✅ Solución:
🔧 Eliminar etiqueta duplicada
⚙️ Configurar correctamente en sección plugins
📊 Verificar generación de informes
🎯 Resultado:

✔️ JaCoCo integrado correctamente
✔️ Informes de cobertura disponibles
✔️ 75% de cobertura alcanzada
🧪 Problema: UnnecessaryStubbingException en tests
📌 Contexto: Error en tests de EspacioServiceImplTest
⚠️ Impacto: Tests fallando con error de Mockito

✅ Solución:
🔍 Eliminación de stubbing innecesario
✅ Adición de aserciones para variables no utilizadas
🧹 Limpieza general de código de pruebas
🎯 Resultado:

✔️ Todos los tests pasando
✔️ Mejor calidad de código
✔️ Validación correcta de funcionalidad

### 🖥️ Problema: Visualización de vistas Thymeleaf
📌 Contexto: Dificultad para acceder a las vistas HTML
⚠️ Impacto: No se podían verificar las plantillas creadas

✅ Solución:
🔄 Verificación de la ubicación de archivos HTML
🛠️ Corrección de HomeController con anotaciones adecuadas
🔓 Configuración de SecurityConfig para permitir acceso
🎯 Resultado:

✔️ Vistas accesibles desde navegador
✔️ Diseño de Reino MIMO funcionando
✔️ Navegación básica implementada


