# 🏰 Planos de la Torre del Consejo (Backend)

Este pergamino real describe la estructura y organización de la **Torre del Consejo**, el centro de sabiduría del Reino MIMO.


## 🌐 El Gran Mapa del Reino

El Reino MIMO se divide en dos grandes torres:

- **Torre del Consejo (Backend)** 🔙: Centro de sabiduría que proporciona decretos y servicios a través de **mensajeros reales** (API REST).
- **Torre del Salón Real (Frontend)** 🖼️: La fachada visible del reino donde los ciudadanos interactúan con los servicios reales, decorada con el emblema de las cuatro provincias MIMO.


## 📁 Planos de las Torres

### Torre del Consejo (Backend)

Organización por provincias y servicios:

- `usuario`: Registros de ciudadanos y sus misiones.
- `espacio`: Territorios y jurisdicciones del reino.
- `seguridad`: Guardia real y protocolos de acceso.
- `comun`: Recursos compartidos por todas las provincias.
- `config`: Decretos generales del reino.

### Torre del Salón Real (Frontend)

Estructura del frontend:

- `pages`: Salones reales según función (misiones, territorios, etc.).
- `assets/css`: Tapices y decoraciones visuales (tema Reino MIMO).
- `assets/js`: Pergaminos mágicos (scripts) organizados por provincia.
- `assets/img`: Emblemas, estandartes y otros símbolos del reino.


## 📱 Niveles de la Torre del Consejo

### Nivel Superior - Atrio de Mensajeros 🎨

- **Torre del Salón Real**: Donde los ciudadanos presentan sus peticiones.
- **Mensajeros Reales**: Sistema de comunicación (API REST) que transmite decretos y respuestas.

### Nivel Medio - Cámara del Consejo 💡

- Contiene la sabiduría del reino (lógica de negocio).
- Implementa servicios para gestionar misiones y territorios.

### Nivel Inferior - Archivos Reales 💾

- Archiveros (repositorios) para acceder a los grandes libros del reino.
- Pergaminos oficiales (entidades) que representan provincias y misiones.


## 🔄 Los Mensajeros Reales (Comunicación)

- 📤 La Torre del Salón Real envía **mensajeros** (peticiones HTTP) a la Torre del Consejo.
- 📥 La Torre del Consejo responde con **pergaminos reales** (respuestas JSON).
- ⚙️ Los **Consejeros Reales** (servicios) implementan la sabiduría del reino para cada petición.
- 💽 Los **Grandes Archiveros** (repositorios) mantienen actualizado el **Gran Libro del Reino**.



## 📊 Mapa General del Reino

```plaintext
┌────────────────────────────┐     ┌────────────────────────────┐     ┌────────────────────────┐
│    TORRE DEL SALÓN REAL    │ <-->|     TORRE DEL CONSEJO      │<--->│      GRAN ARCHIVO      │
│           (8081)           │ HTTP│          (8082)            │ JPA │                        │
├────────────────────────────┤     ├────────────────────────────┤     ├────────────────────────┤
│ Tapices Mágicos (Thymeleaf)│     │ Mensajeros Reales (REST)   │     │ Libro Mágico H2        │
│ Decoraciones (HTML/CSS)    │     │ Heraldos Reales            │     │                        │
│ Pergaminos (JavaScript)    │     │ Consejeros Reales          │     │                        │
└────────────────────────────┘     └────────────────────────────┘     └────────────────────────┘

┌──────────────────────────────────────────────┐
│            TORRE DEL CONSEJO (8082)          │
└──────────────────────────────────────────────┘
               │
               ▼
┌────────────────────────────┐
│ Mensajeros Reales (API REST)│
│  ┌──────────────────────┐  │
│  │ Rutas Reales         │  │
│  │  - /tareas           │  │
│  │  - /espacios         │  │
│  └──────────────────────┘  │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│ Heraldos Reales            │
│ (Controladores)            │
│  - TareaController         │
│  - EspacioController       │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│ Consejeros Reales          │
│ (Servicios)                │
│  - TareaService            │
│  - EspacioService          │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│ Grandes Archiveros         │
│ (Repositorios)             │
│  - TareaRepository         │
│  - EspacioRepository       │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐       ┌──────────────────────┐
│ Pergaminos Oficiales       │<----->│ Gran Libro Mágico H2 │
│ (Entidades)                │       │ (Base de datos)      │
│  - Tarea                   │       └──────────────────────┘
│  - Espacio                 │
│  - CategoriaMIMO           │
└────────────────────────────┘



## 🌐 Rutas Reales de los Mensajeros (Endpoints)

### 📋 Misiones Reales (Tareas)

- `GET /api/tareas`  
  Obtener todas las misiones del reino.

- `GET /api/tareas/{id}`  
  Consultar una misión específica por su sello real.

- `GET /api/tareas/categoria/{categoria}`  
  Obtener misiones por provincia MIMO.

- `POST /api/tareas`  
  Crear una nueva misión real.

- `PUT /api/tareas/{id}`  
  Actualizar los detalles de una misión existente.

- `DELETE /api/tareas/{id}`  
  Retirar una misión del registro real.

- `PATCH /api/tareas/{id}/completar`  
  Marcar una misión como cumplida.



### 🏠 Territorios del Reino (Espacios)

- `GET /api/espacios`  
  Obtener un mapa de todos los territorios.

- `GET /api/espacios/{id}`  
  Consultar un territorio específico por su sello real.

- `POST /api/espacios`  
  Establecer un nuevo territorio en el reino.

- `PUT /api/espacios/{id}`  
  Modificar los límites o características de un territorio.

- `DELETE /api/espacios/{id}`  
  Retirar un territorio del mapa oficial.

- `GET /api/espacios/{id}/tareas`  
  Consultar todas las misiones asignadas a un territorio.

- `POST /api/espacios/{id}/tareas`  
  Asignar una nueva misión a un territorio.

---

## 🧙‍♂️ Metáfora del Reino MIMO (Resumen de Términos)

| 🏰 Elemento del Reino        | ⚙️ Término Técnico          |
|-----------------------------|-----------------------------|
| Torre del Consejo           | Backend (Spring Boot)       |
| Torre del Salón Real        | Frontend (Thymeleaf, HTML)  |
| Mensajeros Reales           | API REST                    |
| Heraldos Reales             | Controladores               |
| Consejeros Reales           | Servicios                   |
| Grandes Archiveros          | Repositorios                |
| Pergaminos Oficiales        | Entidades (JPA)             |
| Gran Libro Mágico           | Base de Datos H2            |
| Decreto Real de Paso        | Configuración CORS          |
| Misiones Reales             | Tareas                      |
| Territorios del Reino       | Espacios                    |
| Provincias MIMO             | Categorías                  |


```
```
TORRE DEL SALÓN REAL (8081)
        |
        | Mensajeros Reales (HTTP)
        ▼
TORRE DEL CONSEJO (8082)
        |
        | Decreto Real de Paso (CORS)
        ▼
     Usuarios Externos
```


