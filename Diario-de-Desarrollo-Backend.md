# 📘 Diario de Desarrollo Backend
Este documento registra el progreso diario y los hitos alcanzados durante el desarrollo del proyecto backend.

## 📅 31 de marzo de 2025

### ✨ Logros del Día
```diff
+ Estructura inicial del proyecto
+ Configuración Git
+ Jira configurado
+ Documentación básica
```

### 🛠️ Estructura de carpetas
```
src/
├── main/
│   └── java/
│       └── com/
│           └── ordenconmimo/
│               ├── common/
│               ├── user/
│               ├── security/
│               ├── task/
│               └── space/
```

## 📅 1 de abril de 2025

### ✨ Logros del Día
```diff
+ Wiki GitHub migrada
+ Sprints organizados
+ Git y H2 configurados
```

### 📚 Wiki
- 🎯 Visión General
- 📘 Método MIMO
- 🏛️ Arquitectura
- 📖 Guía Desarrollo
- ⚙️ Configuración

## 📅 2 de abril de 2025

### 🎯 Completado
```diff
+ Enum CategoriaMIMO
+ Entidad Tarea
+ Tests unitarios
+ Wiki completa
```

### 📊 Progreso
```
- Sprint 1: [███████████████░░░░░] 75%
- Config: [████████████████████] 100%
- Entidades: [███████████░░░░░░░] 57%
```

## 📅 3 de abril de 2025

### ✨ Logros del Día
```diff
+ VS Code optimizado
+ JDK 21 configurado
+ Entidad Espacio implementada
+ Relación bidireccional
+ H2 Database configurada
```

### 🧪 Tests
- ✅ OrdenconmimoApplicationTests
- ✅ EspacioTest (3 tests)
- ✅ TareaTest (2 tests)

## 📅 4 de abril de 2025

### 🚀 Completado
```diff
+ Spring Security implementado
+ Login básico funcional
+ Tests en Replit verificados
+ Migración a Replit exitosa
```

### 📊 Estado Sprint 2
```
- [██████░░░░░░░░░░░░░░░░] 25%
```

### 📝 Próximos Pasos
- 👤 UserDetailsService
- 📝 Registro usuarios
- 🔑 Roles y permisos
- 🔄 Sesiones

## 📅 6 de abril de 2025

### ✨ Logros del Día
```diff
+ EspacioRepository implementado
+ Métodos de búsqueda personalizados
+ Documentación JavaDoc completa
+ Wiki actualizada
+ Campo fechaCreacion añadido a Espacio
+ Equals/hashCode mejorados para entidades sin ID
+ Tests unitarios corregidos
+ Aplicación ejecutándose sin errores
+ Conexión a H2 database establecida
+ TareaService y TareaServiceImpl implementados
+ EspacioServiceImpl con validación completa
+ Tests unitarios para servicios (>70% cobertura)
+ JaCoCo integrado para medición de cobertura
+ HomeController con rutas básicas
+ Vistas Thymeleaf con temática Reino MIMO
+ SecurityConfig básico implementado
```

### 🎯 Completado
- SCRUM-22: Implementación de EspacioRepository
- Tests unitarios para repositorio
- Integración con modelo de datos
- SCRUM-24: Corrección del método getFechaCreacion()
- SCRUM-25: Mejora de comparación de entidades Espacio
- Tests para validación de identidad de objetos
- SCRUM-26: Implementación de HomeController
- Creación de plantillas Thymeleaf con estilo Reino de MIMO
- Configuración de rutas básicas de navegación
- Implementación de estilos CSS para elementos MIMO
- SCRUM-13: Implementación de TareaService con operaciones CRUD
- SCRUM-14: Implementación de EspacioService con validación
- SCRUM-15: Tests unitarios para TareaService
- SCRUM-16: Tests unitarios para EspacioService
- SCRUM-17: Configuración de JaCoCo
- SCRUM-18: Mejora de HomeController
- SCRUM-19: Vistas con temática Reino de MIMO

### 📊 Progreso
```
- Sprint 2: [██████████████░░░░░] 75%
- Repositorios: [██████████████████] 100%
- Servicios: [██████████░░░░░░░░░░] 100%
- Vistas básicas: [████████████████] 80%
- Tests unitarios: [████████████████] 80%
- Cobertura de código: ~75%
```

### 📝 Próximos Pasos
- 📦 Implementar controladores REST
- 📦 Completar vistas de gestión de Tareas y Espacios
- 🌐 Implementar manejo de formularios
- 🔐 Finalizar configuración de seguridad

## 📅 8 de abril de 2025

### 📊 Progreso
```
- OCM-12 (TareaRestController): [████████████████████] 100%
- OCM-13 (EspacioRestController): [████████████████████] 100%
- OCM-14 (Configuración CORS): [████████████████████] 100%
- OCM-15 (Estructura Frontend): [████████████████████] 100%
- OCM-16 (Tema Reino MIMO): [█████████░░░░░░░░░░░] 50%
- OCM-17 (Comunicación API): [░░░░░░░░░░░░░░░░░░░░] 0%
```

### 📝 Próximos Pasos
- 🎨 Completar implementación del tema Reino MIMO en frontend (OCM-16)
- 🔄 Implementar comunicación frontend-backend (OCM-17)
- 📱 Desarrollar interfaces de gestión de tareas
- 📱 Desarrollar interfaces de gestión de espacios

## 📅 12 de abril de 2025

### ✨ Logros del Día
```diff
+ Cobertura de pruebas de TareaRestController aumentada de 24% a 100%
+ Cobertura de pruebas de EspacioService aumentada de 27% a 76.47%
+ Implementación completa de TareaService finalizada (OCM-10)
+ Implementación completa de EspacioService finalizada (OCM-11)
+ Configuración de comunicación con API finalizada (OCM-17)
+ Corrección de errores en tests (setTitulo/getNombre)
+ Solución del problema MissingMethodInvocationException en Mockito
+ Documentación de problemas y soluciones actualizada
+ Alcanzada cobertura general del backend >75%
```

### 🧪 Tests Implementados
- Tests para actualización de tareas (PUT)
- Tests para eliminación de tareas (DELETE)
- Tests para toggle-completada de tareas
- Tests para métodos EspacioService (obtenerTareasDeEspacio, agregarTareaAEspacio, etc.)
- Manejo de casos de éxito y error en todos los endpoints

### 🔧 Problemas Resueltos
- Inconsistencia entre nombres de métodos en modelo de Tarea (getTitulo/getNombre)
- Error en Mockito por intentar hacer stub de objetos no mockeados
- Estructura correcta para comunicación frontend-backend
- Configuración CORS para permitir peticiones entre aplicaciones

### 📊 Progreso
```
OCM-10 (TareaService): [████████████████████] 100% (FINALIZADA)
OCM-11 (EspacioService): [████████████████████] 100% (FINALIZADA)
OCM-17 (Comunicación API): [████████████████████] 100% (FINALIZADA)
Cobertura de código backend: ~75.47%
Cobertura de TareaRestController: 100%
Cobertura de EspacioService: 76.47%
```

## 📅 14 de abril de 2025

### 🚨 Problema: Error al crear tareas desde la versión websim.ai
📌 **Contexto:** La interfaz websim.ai no podía crear tareas, mostrando el error "Failed to fetch" al intentar guardar.  
⚠️ **Impacto:** Imposibilidad de agregar nuevas tareas desde la interfaz alternativa.

### ✅ Solución:
- 🔍 Identificación de doble manejo del endpoint /api/tareas (tanto en frontend como en backend)
- 🔧 Localización del conflicto en WebsimController.java que interceptaba solicitudes POST
- ⚙️ Modificación de TareaRestController.java para asignar usuario predeterminado a tareas sin usuario
- 📊 Corrección de URL en comunicación con backend (puerto 8082 en lugar de 8080)

### 🎯 Resultado:
- ✔️ Creación de tareas exitosa desde websim.ai
- ✔️ Manejo adecuado de tareas sin usuario asignado
- ✔️ Mejor comunicación entre componentes frontend-backend

### 📘 Entrada para el Diario de Desarrollo

#### ✨ Logros del Día
```diff
+ Identificación y solución del problema de creación de tareas en websim.ai
+ Mejora en la comunicación entre frontend y backend
+ Corrección de configuración de puertos y referencias
+ Implementación de asignación automática de usuario predeterminado
```

#### 🧪 Cambios Implementados
- Modificación en TareaRestController.java para asignar usuario por defecto
- Corrección de URLs de comunicación con backend (puerto 8082)
- Identificación de problemas en WebsimController.java

#### 🔧 Problemas Resueltos
- Error "Failed to fetch" al crear tareas desde websim.ai
- Conflicto en manejo de endpoint /api/tareas
- Falta de usuario asignado en tareas creadas desde interfaz alternativa

#### 📊 Progreso
```
OCM-17 (Comunicación API): [████████████████████] 100% (FINALIZADA)
OCM-26 (Integración Frontend-Backend): [████████████████████] 100% (FINALIZADA)
```

#### 🔄 Tareas Jira Completadas
- OCM-17: Configuración de comunicación con API (FINALIZADA)
- OCM-26: Pruebas de integración frontend-backend (FINALIZADA)

#### 🗃️ Commit Recomendado
1. Añadir todos los cambios relacionados con el problema específico
```
git add src/main/java/com/ordenconmimo/usuario/controladores/TareaRestController.java
git add src/main/java/com/ordenconmimo/orden_con_mimo_frontend/controllers/WebsimController.java
git add src/main/resources/application.properties
git add src/main/java/com/ordenconmimo/config/CorsConfig.java
```

2. Crear commit con un mensaje descriptivo
```
git commit -m "Fix: Solución al problema de creación de tareas desde websim.ai, añadiendo asignación automática de usuario y corrigiendo configuración de puertos"
```

3. Subir los cambios al repositorio remoto
```
git push origin main
```

## 📅 15 de abril de 2025

### ✨ Logros del Día
```diff
+ Corrección de error de sintaxis en SecurityConfig
+ Solución de errores de tipo en EspacioRepositoryTest
+ Corrección de métodos incompatibles en EspacioServiceTest
+ Configuración exitosa de PasswordEncoder
+ Implementación de tests consistentes con los tipos reales devueltos
+ Aplicación ejecutándose correctamente en puerto 8082
```

### 🧪 Correcciones Implementadas
- ✅ Eliminado carácter / erróneo en SecurityConfig
- ✅ Añadido bean PasswordEncoder en SecurityConfig
- ✅ Corregido método anidado inválido en EspacioRepositoryTest
- ✅ Ajustados tipos en EspacioServiceTest para coincidir con la implementación real
- ✅ Adaptadas todas las aserciones para verificar el tipo correcto
- ✅ Verificada la estructura correcta de pruebas

### 🔧 Problemas Resueltos
#### 🛑 Problema: Error de sintaxis en SecurityConfig
- 📌 **Contexto:** Carácter / erróneo después de .permitAll()
- ⚠️ **Impacto:** Compilación fallida de la aplicación
- ✅ **Solución:** Eliminación del carácter y adición de PasswordEncoder

#### ⚠️ Problema: Método inválido en EspacioRepositoryTest
- 📌 **Contexto:** Definición de método dentro de otro método
- ⚠️ **Impacto:** Error de sintaxis y compilación fallida
- ✅ **Solución:** Reestructuración del test para usar directamente findByNombre

#### 🔄 Problema: Inconsistencia de tipos entre Espacio y Optional<Espacio>
- 📌 **Contexto:** Errores de tipo en varios métodos y tests
- ⚠️ **Impacto:** Tests fallando, verificación incompleta
- ✅ **Solución:** Ajuste de tipos y aserciones en todos los tests afectados

### 📊 Progreso
```
- Cobertura SecurityConfig: [████████████████████] 100%
- Cobertura EspacioRepositoryTest: [████████████████████] 100%
- Cobertura EspacioServiceTest: [███████████████░░░░░] 75%
- Arranque de aplicación: [████████████████████] 100%
```

### 📝 Próximos Pasos
- 📈 Mejorar cobertura en EspacioRestController (actualmente 23%)
- 📈 Revisar cobertura en TareaRestController (76%)
- 📈 Completar cobertura en OrdenconmimoApplication (40%)
- 🔄 Actualizar documentación Wiki con las correcciones implementadas

### 📚 Lecciones Aprendidas
- ✅ Importancia de verificar minuciosamente la sintaxis en archivos de configuración
- ✅ Necesidad de mantener coherencia entre tipos de retorno en interfaces, implementaciones y tests
- ✅ Valor de las pruebas unitarias para identificar errores sutiles
- ✅ Beneficio de separar claramente los tipos de retorno (Entidad vs Optional<Entidad>)

## 📅 17 de abril de 2025

### ✨ Logros del Día
```diff
- ✔️ Corrección de tests en frontend para probar controlador MVC (no REST)
- ✔️ Aumento de cobertura del frontend de 36.48% a 44.64%
- ✔️ Verificación de comunicación correcta entre frontend (8081) y backend (8082)
- ✔️ olución del problema de mapeo entre título y nombre en creación de tareas
- ✔️ Actualización de documentación de problemas y soluciones
```

### 🧪 Tests Corregidos
- TareaControllerTest adaptado para verificar vistas y redirecciones
- Corrección del método testEliminarTarea para usar when() en lugar de doNothing()
- Actualización de URLs en tests para coincidir con implementación real

### 🔧 Problemas Resueltos
- Discrepancia entre el enfoque del controlador (MVC) y los tests (REST)
- Error en mockito con "Only void methods can doNothing()"
- Verificación exitosa de comunicación frontend-backend

### 📊 Progreso
```
- Cobertura frontend: [██████████░░░░░░░░░░] 44.64%
- Comunicación F/B: [████████████████████] 100%
- Frontend tareas CRUD: [██████████████░░░░] 70%
```

### 📝 Próximos Pasos
- 📈 Aumentar cobertura de tests en frontend para alcanzar 70%
- 🎨 Completar implementación del tema Reino MIMO en frontend
- 🔄 Implementar funcionalidad de edición y eliminación de tareas
- 📱 Mejorar interfaz de usuario para mobile

# 📘 Diario de Desarrollo Backend
Este documento registra el progreso diario y los hitos alcanzados durante el desarrollo del proyecto backend.

## 📅 18 de abril de 2025

### ✨ Logros del Día
- ✅ Mejora de la gestión de fechas límite en tareas
- ✅ Implementación de método toggle para completar/descompletar tareas
- ✅ Corrección de pruebas para validar correctamente fechas nulas y vacías
- ✅ Mejora en la comunicación sobre fechas entre frontend y backend
- ✅ Aumento de cobertura en TareaRestController a 87%
- ✅ Documentación detallada del manejo de fechas

### 🧪 Cambios Implementados
- ✔️ Mejora en el método guardarTarea() para validar formato de fechas
- ✔️ Implementación de pruebas para verificar el comportamiento con fechas nulas
- ✔️ Corrección del serializador de LocalDate para manejar casos especiales
- ✔️ Documentación detallada de las convenciones de fechas

### 🔧 Problemas Resueltos
- 🛑 Problema: Inconsistencia en manejo de fechas límite
- 📌 Contexto: Errores al procesar fechas nulas o en formato incorrecto
- ⚠️ Impacto: Tareas no se guardaban correctamente
- ✅ Solución: Implementación de validador de formato de fechas
- ⚠️ Problema: Tests incompletos para fechas límite
- 📌 Contexto: Falta de pruebas para casos límite (nulos, vacíos)
- ⚠️ Impacto: Comportamiento inconsistente no detectado
- ✅ Solución: Ampliación de suite de pruebas para cubrir todos los casos

### 📊 Progreso
```
- Cobertura TareaRestController: [█████████████████░░░] 87%
- Cobertura EspacioServiceTest: [████████████████░░░░] 80%
- Manejo de fechas: [████████████████████] 100%
```
### 📝 Próximos Pasos

- 📈 Mejorar cobertura en EspacioRestController (actualmente 23%)
- 📈 Implementar pruebas específicas para validación de fechas en frontend
- 🔄 Actualizar documentación sobre manejo de fechas

### 📚 Lecciones Aprendidas
- ✅ Importancia de gestionar correctamente tipos de datos complejos como fechas
- ✅ Valor de las pruebas para casos límite y escenarios excepcionales
- ✅ Necesidad de documentar claramente las convenciones de formato
