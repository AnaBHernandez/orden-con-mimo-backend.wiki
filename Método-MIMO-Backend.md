# Bienvenido a la Wiki del Backend de Reino MIMO

## El método MIMO: Una solución para el orden exterior e interior

El backend de Reino MIMO implementa técnicamente el método MIMO, un sistema original de organización que desarrollé durante mi práctica como organizadora profesional de espacios. Este método nació al observar que el desorden exterior es frecuentemente un reflejo del desorden interior, y viceversa: "tu casa es tu mente".

### Origen del método

Durante mi trabajo como organizadora profesional (2018-2021), observé patrones recurrentes: muchas personas luchaban con el desorden físico que a menudo era reflejo de un desorden mental o emocional. Desarrollé el método MIMO como respuesta a esta necesidad de abordar la organización de manera holística, trabajando tanto en el espacio exterior como en el interior.

### Las cuatro dimensiones del método MIMO

El método MIMO divide la organización en cuatro dimensiones fundamentales, cada una representada con un color distintivo:

#### 1. 👁️ Mírate (Morado #614385)
**Concepto**: Introspección y autoconocimiento  
**Aplicación original**: Ayudaba a mis clientes a reflexionar sobre sus necesidades reales, sus patrones de comportamiento y lo que realmente querían de sus espacios.  
**En la aplicación**: Tareas de reflexión, evaluación y análisis personal.

#### 2. 💡 Imagina (Dorado #F1C40F)
**Concepto**: Creatividad y visualización  
**Aplicación original**: Guiaba a mis clientes para visualizar sus espacios ideales y desarrollar planes de organización adaptados a sus necesidades.  
**En la aplicación**: Tareas de planificación, diseño y generación de ideas.

#### 3. 🏃‍♂️ Muévete (Naranja #E67E22)
**Concepto**: Acción e implementación  
**Aplicación original**: Implementaba con mis clientes los planes de organización, tomando medidas concretas para transformar sus espacios.  
**En la aplicación**: Tareas que requieren acción, implementación y movimiento.

#### 4. 🗂️ Ordena (Verde #27AE60)
**Concepto**: Estructura y mantenimiento  
**Aplicación original**: Creaba sistemas de organización sostenibles y enseñaba hábitos de mantenimiento a largo plazo.  
**En la aplicación**: Tareas de organización, clasificación y sistemas de mantenimiento.

## Implementación técnica del método MIMO

El backend implementa estas cuatro dimensiones a través de un modelo de datos que refleja fielmente los principios del método.

### Modelo de datos

El modelo de datos incluye las entidades principales que reflejan las cuatro dimensiones de MIMO, tales como la categorización de las tareas y su relación con los espacios donde se realizan.

1. **Categoría MIMO**: Las tareas se dividen en las cuatro categorías: Mírate, Imagina, Muévete, y Ordena, cada una con su color asociado para facilitar la identificación visual.
2. **Tarea**: Las tareas tienen un nombre, una descripción, una categoría asociada, una fecha límite y están vinculadas a un espacio específico.
3. **Espacio**: Cada espacio tiene un nombre, una descripción y una lista de tareas asociadas, lo que refleja cómo el método organiza las tareas en el contexto físico.

### Servicios que implementan la filosofía MIMO

Los servicios dentro de la aplicación permiten analizar la distribución de las tareas a lo largo de las dimensiones MIMO y generar recomendaciones personalizadas para el usuario.

- **Análisis de distribución**: Se evalúa el equilibrio entre las distintas categorías de tareas (Mírate, Imagina, Muévete, Ordena).
- **Generación de recomendaciones**: Basado en los resultados del análisis, se sugieren acciones o ajustes que el usuario puede tomar para mejorar su balance en cada dimensión.

## API REST para la aplicación del método

La aplicación proporciona una serie de endpoints para acceder y gestionar las tareas, tales como:

- Consultar tareas por categoría.
- Obtener un análisis de distribución de las tareas entre las cuatro dimensiones.
- Recibir recomendaciones basadas en el análisis de la distribución de tareas.

## De la práctica profesional a la aplicación digital

Al convertirme en desarrolladora, he podido transformar mi método de organización en una aplicación digital, permitiendo que llegue a más personas. La implementación backend traduce fielmente los principios que apliqué como organizadora profesional:

- **Categorización por dimensiones MIMO**: Ayuda a los usuarios a distribuir sus tareas de manera equilibrada.
- **Análisis de equilibrio**: Proporciona una visión clara de cómo se distribuyen las actividades.
- **Recomendaciones personalizadas**: Ofrece consejos basados en mi experiencia profesional.
- **Integración de espacios y tareas**: Refleja mi filosofía de que "tu casa es tu mente".

## Métricas del proyecto

- **Cobertura de pruebas**: >70%
- **Documentación**: Completa en Java Docs y Wiki
- **Calidad de código**: Implementada con Checkstyle
- **Estructura**: Arquitectura en capas (controladores, servicios, repositorios)

## Visión para profesionales y particulares

Mi objetivo es que esta aplicación sirva tanto a particulares que quieren organizar su vida como a profesionales del orden (organizadores, consultores) que podrían implementar mi método MIMO en su práctica profesional.