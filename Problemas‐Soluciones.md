# 🚀 Problemas y Soluciones  
Esta página documenta los problemas significativos encontrados durante el desarrollo y las soluciones aplicadas. Sirve como referencia para situaciones similares en el futuro.  

---

## 🛠️ Organización y Configuración  

### ❌ Problema: Git no reconoce carpetas vacías  
📌 **Contexto:** Al crear la estructura de carpetas del proyecto, Git no incluía directorios vacíos en el control de versiones.  
⚠️ **Impacto:** Los colaboradores que clonaran el repositorio no tendrían la estructura completa de carpetas.  

#### ✅ Solución:  
- ✔️ Se añadieron archivos `.gitkeep` en cada directorio necesario.  
- ✔️ Se documentó esta convención en la guía de desarrollo.  

---

### 📉 Problema: Documentación en Confluence inaccesible  
📌 **Contexto:** Se intentó usar Confluence, pero su versión gratuita tenía muchas limitaciones.  
⚠️ **Impacto:** No se podía mantener una documentación centralizada y accesible.  

#### ✅ Solución:  
- 🔄 Migración a la Wiki de GitHub.  
- 📄 Organización en páginas específicas.  
- 🔗 Enlace de la Wiki desde el README principal.  

#### 🎯 Resultado:  
- ✔️ Documentación completamente accesible y editable.  
- ✔️ Mejor integración con el código fuente.  
- ✔️ Control de versiones para la documentación.  

---

### 🗂️ Problema: Organización de Jira  
📌 **Contexto:** Estructurar épicas e historias en Jira era confuso.  
⚠️ **Impacto:** Dificultad para planificar y hacer seguimiento del progreso.  

#### ✅ Solución:  
- 📌 Organización basada en la arquitectura del sistema.  
- 🏗️ Creación de épicas para cada componente.  
- 📆 Distribución de tareas en sprints semanales.  
- 🏷️ Uso consistente de etiquetas y prioridades.  

#### 🎯 Resultado:  
- ✔️ Mejor visualización del progreso.  
- ✔️ Planificación más clara y efectiva.  
- ✔️ Organización coherente con la estructura del código.  

---

## 🧑‍💻 Implementación de Entidades  

### 🛑 Problema: Representación de acentos en enumerados Java  
📌 **Contexto:** Java no permite acentos en nombres de constantes `enum`, afectando las categorías **MIMO (Mírate, Imagina, Muévete, Ordena)**.  
⚠️ **Impacto:** Las categorías aparecerían incorrectamente en la interfaz y podrían generar confusión.  

#### ✅ Solución:  
- 📝 Implementación de un atributo `displayName` en el `enum`.  
- ⚙️ Creación de un constructor para recibir el nombre con acentos.  
- 🔍 Método `getDisplayName()` para acceder al valor correcto.  
- ✍️ Sobrescritura de `toString()` para devolver el nombre con acentos.  

#### 🖥 Código Implementado:  

***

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
***

🎯 Resultado:
✔️ Las categorías se muestran correctamente con sus acentos.

✔️ Se mantiene la fidelidad a la metodología MIMO.

✔️ Código compatible con las convenciones de Java.

## 🖥️ Base de Datos y Persistencia  

### 🔑 Problema: Configuración de relación bidireccional entre entidades  
📌 **Contexto:**  
🔹 Un **Espacio** puede contener múltiples **Tareas**, y cada **Tarea** pertenece a un solo **Espacio**.  

⚠️ **Impacto:**  
❌ Posibles inconsistencias en la base de datos.  
❌ Referencias circulares en la serialización.  
❌ Dificultad para mantener la integridad referencial.  

#### ✅ Solución: 

***@Entity
public class Espacio {
    @OneToMany(mappedBy = "espacio", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Tarea> tareas = new ArrayList<>();
    
    public void addTarea(Tarea tarea) {
        tareas.add(tarea);
        tarea.setEspacio(this);
    }
    
    public void removeTarea(Tarea tarea) {
        tareas.remove(tarea);
        tarea.setEspacio(null);
    }
}

@Entity
public class Tarea {
    @ManyToOne(fetch = FetchType.LAZY)
    private Espacio espacio;
}
***




🎯 Resultado:
✔️ Integridad referencial mantenida.
✔️ Correcta persistencia en la base de datos (clave foránea espacio_id en la tabla tarea).
✔️ Relación navegable en ambas direcciones.
✔️ Tests unitarios confirmando el correcto funcionamiento.

🔄 Problema: Acceso a la consola H2 con Spring Security habilitado
📌 Contexto:
🔹 Al intentar acceder a http://localhost:8080/h2-console, Spring Security bloqueaba el acceso con una pantalla de login.

⚠️ Impacto:
❌ Imposibilidad de verificar la estructura de la base de datos.
❌ Dificultad para realizar pruebas y consultas manuales.
❌ Obstáculo en el proceso de desarrollo y depuración.

✅ Solución:



*** @Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/h2-console/**").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .defaultSuccessUrl("/", true)
                .permitAll()
            )
            .csrf(csrf -> csrf.ignoringRequestMatchers("/h2-console/**"))
            .headers(headers -> headers.frameOptions().sameOrigin());
        
        return http.build();
    }
}
***


🎯 Resultado:
✔️ Acceso exitoso a la consola H2.
✔️ Verificación de la estructura de la base de datos.
✔️ Posibilidad de realizar consultas y modificaciones manuales.
✔️ Mejor entorno para pruebas y desarrollo.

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

