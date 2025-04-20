# Implementación Técnica del Método MIMO Original

El backend de Reino MIMO implementa técnicamente los principios y conceptos del método MIMO que desarrollé durante mi práctica como organizadora profesional (2018-2021).

## Traducción de Conceptos a Código

### Las Cuatro Dimensiones MIMO

El núcleo del método se representa a través del enum `CategoriaMIMO`:

```java
public enum CategoriaMIMO {
    MIRATE("Mírate", "#614385"),
    IMAGINA("Imagina", "#F1C40F"),
    MUEVETE("Muévete", "#E67E22"),
    ORDENA("Ordena", "#27AE60");

    private final String nombre;
    private final String color;

    // Constructores, getters...
}