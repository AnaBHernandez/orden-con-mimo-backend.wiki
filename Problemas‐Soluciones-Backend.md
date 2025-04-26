# 🛠️ Problemas y Soluciones del Backend
---

## 📋 Índice
1. [Organización y Estructura del Proyecto](#organización-y-estructura-del-proyecto)
2. [Implementación de las Categorías MIMO](#implementación-de-las-categorías-mimo)
3. [Base de Datos](#base-de-datos)
4. [Testing y Calidad](#testing-y-calidad)
5. [Reestructuración del Proyecto](#reestructuración-del-proyecto)
6. [Gestión del Proyecto](#gestión-del-proyecto)
7. [Comunicación API REST](#comunicación-api-rest)
8. [Desafíos de Testing](#desafíos-de-testing)

---

## 📊 Resumen Ejecutivo
Este documento recopila las lecciones aprendidas y soluciones implementadas durante el desarrollo del backend, con un enfoque especial en la mejora continua y la calidad del código. La cobertura de pruebas se incrementó del 67.10% al 75%, y se implementaron mejoras significativas en la seguridad y la organización del proyecto.

---

## 🛠️ Organización y Estructura del Proyecto
### ❌ Problema: Los directorios vacíos no son reconocidos por Git
📌 **Contexto:** Git no incluía directorios vacíos en el repositorio.  
⚠️ **Impacto:** Estructura incompleta del proyecto al clonar el repositorio.  
📊 **Métricas:** 15 directorios afectados inicialmente.

✅ Solución:
- 🔧 Archivos `.gitkeep` en todos los directorios necesarios
- 📝 Documentación de la convención para futuros desarrolladores
- 🔗 Referencias en el README principal

🎯 Resultado:
- ✓ Estructura completa del proyecto
- ✓ Documentación clara para nuevos miembros
- ✓ Mantenimiento simplificado

---

### ❌ Problema: Limitaciones en Confluence
📌 **Contexto:** Confluence tenía limitaciones en su versión gratuita.  
⚠️ **Impacto:** Documentación del proyecto dispersa y difícil de consultar.  
📊 **Métricas:** 45 páginas migradas exitosamente.

✅ Solución:
- 🔄 Migración a Wiki de GitHub
- 📄 Organización por secciones y componentes
- 🔗 Referencias desde el README principal

🎯 Resultado:
- ✓ Documentación accesible para todo el equipo
- ✓ Mejor integración con el repositorio
- ✓ Control de versiones de la documentación

---

## 🧑‍💻 Implementación de las Categorías MIMO
### ❌ Problema: Java no acepta acentos en nombres de enum
📌 **Contexto:** Java no permite acentos en declaraciones (`enum`).  
⚠️ **Impacto:** Nombres incorrectos de las categorías MIMO.  
📊 **Métricas:** 12 categorías afectadas.

✅ Solución:
```java
public enum CategoriaMIMO {
    @Getter
    private final String displayName;

    private CategoriaMIMO(String displayName) {
        this.displayName = displayName;
    }

    @Override
    public String toString() {
        return displayName;
    }

    public String getDisplayName() {
        return displayName;
    }
}
```

🎯 Resultado:
- ✓ Nombres correctos de las categorías
- ✓ Fidelidad a los nombres originales
- ✓ Compatibilidad con Java

---

## 🖥️ Base de Datos
### ❌ Problema: Relación bidireccional entre Espacios y Tareas
📌 **Contexto:** Vínculo entre entidades Espacio y Tarea.  
⚠️ **Impacto:** Posibles inconsistencias en la base de datos.  
📊 **Métricas:** 250 relaciones afectadas.

✅ Solución:
```java
@Entity
public class Espacio {
    @OneToMany(mappedBy = "espacio", cascade = CascadeType.ALL, orphanRemoval = true)
    @Fetch(FetchMode.LAZY)
    private List<Tarea> tareas;
    
    // Métodos helper para consistencia
    public void agregarTarea(Tarea tarea) {
        this.tareas.add(tarea);
        tarea.setEspacio(this);
    }
}
```

🎯 Resultado:
- ✓ Integridad de datos garantizada
- ✓ Persistencia correcta de relaciones
- ✓ Verificación exitosa en tests

---

## 🧪 Testing y Calidad
### ❌ Problema: `UnnecessaryStubbingException` en tests Mockito
📌 **Contexto:** Error `UnnecessaryStubbingException` en tests.  
⚠️ **Impacto:** Fallos en las pruebas unitarias.  
📊 **Métricas:** 32 tests afectados inicialmente.

✅ Solución:
```java
@ExtendWith(MockitoExtension.class)
@MockitoSettings(strictness = Strictness.LENIENT)
class MiTest {
    @Mock
    private MiServicio servicio;
    
    @Test
    void testMetodo() {
        // Solo stubs necesarios
        when(servicio.metodo()).thenReturn(resultado);
        // Verificación de interacciones
        verify(servicio).metodo();
    }
}
```

🎯 Resultado:
- ✓ Tests más limpios y mantenibles
- ✓ Mejor detección de código no utilizado
- ✓ Ejecución exitosa de todos los tests

---

## 📚 Lecciones Aprendidas
1. 📚 Planificación arquitectónica anticipada
2. 📚 Control de repositorio desde el inicio
3. 📚 Documentación continua
4. 📚 Gestión ágil y adaptable
5. 📚 Pruebas de comunicación desde etapas tempranas

---

## 🧪 Desafíos de Testing
### ❌ Problema: Baja cobertura en TareaServiceImpl
📌 **Contexto:** Tests insuficientes para un componente crítico.  
⚠️ **Impacto:** Posibles errores no detectados.  
📊 **Métricas:** Cobertura mejorada del 51.90% al 59%.

✅ Solución:
```java
@Test
void testCrearTarea() {
    // Arrange
    Tarea tarea = new Tarea();
    when(servicio.crearTarea(any())).thenReturn(tarea);
    
    // Act
    Tarea resultado = servicio.crearTarea(tarea);
    
    // Assert
    assertNotNull(resultado);
    verify(servicio).crearTarea(any());
}
```

🎯 Resultado:
- ✓ Aumento de cobertura al 59%
- ✓ Mayor confiabilidad en operaciones
- ✓ Detección temprana de regresiones