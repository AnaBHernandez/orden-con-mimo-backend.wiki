⚙️ BACKEND - IMPLEMENTACIÓN DE ELIMINACIÓN DE TAREAS EN REINO MIMO
================================================================

🔍 ANÁLISIS DE LA SITUACIÓN ACTUAL
----------------------------------

📋 Archivos existentes:
- TareaRestController.java → Controlador REST con endpoint DELETE ya implementado
- TareaService.java → Servicio con método deleteById ya implementado
- TareaRepository.java → Repositorio que extiende JpaRepository (incluye método deleteById)

✅ Componentes ya implementados:
-------------------------------

🌐 En TareaRestController.java - Endpoint DELETE:

@DeleteMapping("/{id}")
public ResponseEntity<Void> eliminarTarea(@PathVariable Long id) {
    return tareaService.findById(id)
            .map(tarea -> {
                tareaService.deleteById(id);
                return new ResponseEntity<Void>(HttpStatus.NO_CONTENT);
            })
            .orElse(ResponseEntity.notFound().build());
}

🔄 En TareaService.java - Método para eliminar:

@Transactional
public void deleteById(Long id) {
    tareaRepository.deleteById(id);
}

public Optional<Tarea> findById(Long id) {
    return tareaRepository.findById(id);
}

📊 En TareaRepository.java - Extiende JpaRepository:

@Repository
public interface TareaRepository extends JpaRepository<Tarea, Long> {
    // El método deleteById viene incluido en JpaRepository
}

🔄 FLUJO DE ELIMINACIÓN EN EL BACKEND
------------------------------------

📥 Backend recibe petición DELETE a /api/tareas/{id}  
🎮 TareaRestController maneja la petición  
📋 Controlador verifica si la tarea existe con tareaService.findById(id)  
✅ Si existe:
    🗑️ Llama a tareaService.deleteById(id)  
    📤 Responde con código 204 (No Content)  
❌ Si no existe:
    📤 Responde con código 404 (Not Found)

📊 RESPUESTAS DEL API
----------------------

Código          | Significado         | Escenario  
----------------|---------------------|-------------------------------------------------
204             | No Content          | Tarea eliminada exitosamente  
404             | Not Found           | La tarea no existe  
500             | Internal Server Error| Error en el servidor  

📝 TAREAS PENDIENTES
--------------------

Tarea                                                            | Estado
-----------------------------------------------------------------|---------
Verificar endpoint DELETE en entorno de prueba                   | ⏳ Pendiente
Validar manejo de errores                                        | ⏳ Pendiente

🎯 CRITERIOS DE ÉXITO (BACKEND)
-------------------------------

✅ Endpoint DELETE implementado correctamente  
✅ Verificación de existencia de la tarea  
✅ Eliminación de tarea de la base de datos  
✅ Manejo adecuado de casos de error
