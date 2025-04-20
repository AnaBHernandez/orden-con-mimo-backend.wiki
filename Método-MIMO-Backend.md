# 🏰 Torre del Consejo (Backend) - Orden con MIMO

## 📖 Visión General

La Torre del Consejo (backend) de Orden con MIMO es una aplicación Spring Boot que implementa una API REST para gestionar tareas y espacios según el método MIMO. Este método, creado por Ana Belén Hernández durante su práctica como organizadora profesional (2018-2021), se basa en la filosofía de que "tu casa es tu mente", conectando la organización del espacio físico con el bienestar mental.

## 📘 Método MIMO

El método MIMO divide las tareas en cuatro dimensiones esenciales:

- **Mírate** (Morado #614385): Introspección, autoconocimiento, reflexión
- **Imagina** (Dorado #F1C40F): Creatividad, planificación, visualización
- **Muévete** (Naranja #E67E22): Acción, implementación, movimiento
- **Ordena** (Verde #27AE60): Estructura, mantenimiento, organización

## 🏛️ Arquitectura

La Torre del Consejo está estructurada según el patrón de capas:

- **Controladores REST**: Gestionan las peticiones HTTP y definen los endpoints de la API
- **Servicios**: Implementan la lógica de negocio y las reglas del método MIMO
- **Repositorios**: Manejan el acceso a datos y la persistencia
- **Entidades**: Representan los objetos de dominio (Tareas y Espacios)

## 🧩 Componentes Principales

### Entidades

- **Tarea**: Representa una tarea categorizada según las dimensiones MIMO
- **Espacio**: Representa un espacio físico que puede contener tareas
- **CategoriaMIMO**: Enum que define las cuatro dimensiones del método

### Repositorios

- **TareaRepository**: Proporciona métodos para acceder y manipular tareas
- **EspacioRepository**: Proporciona métodos para acceder y manipular espacios

### Servicios

- **TareaService/TareaServiceImpl**: 
  - Gestión completa de tareas categorizadas por dimensiones MIMO
  - Operaciones CRUD para crear, leer, actualizar y eliminar tareas
  - Implementación de métodos para obtener tareas por categoría MIMO
  - Documentación JavaDoc completa

- **EspacioService/EspacioServiceImpl**:
  - Gestión de espacios y su relación con las tareas
  - Métodos para agregar y quitar tareas de espacios específicos 
  - Validación completa de los datos de espacios
  - Implementación de "actualizarEspacio" y "obtenerTareasDeEspacio"
  - Cobertura de pruebas mejorada de 27% a 76.47%

- **Integración Tarea-Espacio**:
  - Relación bidireccional entre tareas y espacios
  - Implementación completa de la relación "tu casa es tu mente" 
  - Corrección de las consultas para obtener tareas por espacio
  - Solución a problemas de integración entre componentes

### Controladores

- **TareaRestController**: Expone endpoints para gestionar tareas
- **EspacioRestController**: Expone endpoints para gestionar espacios

### Configuración

- **CorsConfig**: Permite la comunicación con el frontend (Torre del Salón Real)
- **SecurityConfig**: Configura la seguridad básica de la aplicación

## 🔄 Comunicación con el Frontend

La Torre del Consejo se comunica con la Torre del Salón Real (frontend) a través de su API REST. La configuración CORS permite solicitudes desde el puerto 8081, donde se ejecuta el frontend.

## 📊 Cobertura de Pruebas

La cobertura general del backend es del 76.47%, con una cobertura del 100% para TareaRestController.

## 🔮 Servicios planificados que implementarán la filosofía MIMO

Los siguientes servicios están planificados para futuras iteraciones:

### Análisis de distribución
Se evaluará el equilibrio entre las distintas categorías de tareas (Mírate, Imagina, Muévete, Ordena) para detectar áreas desatendidas o sobreatendidas.

### Generación de recomendaciones
Basado en los resultados del análisis, se sugerirán acciones o ajustes que el usuario puede tomar para mejorar su balance en cada dimensión.

Actualmente, la aplicación ya implementa completamente la gestión de tareas y espacios con sus correspondientes categorizaciones MIMO, sentando las bases para estas funcionalidades avanzadas.

## ⚙️ Configuración Técnica

- **Puerto**: 8082
- **Base de datos**: H2 (en memoria)
- **Gestión de dependencias**: Maven
- **Java**: JDK 21