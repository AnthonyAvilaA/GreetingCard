## Estructura Fundamental de la Aplicación

### Activity principal

Se utiliza `setContent {}` para establecer el contenido Compose de la interfaz. Además, utiliza `enableEdgeToEdge()` para un diseño moderno acorde a Material.

### Componentes principales

* **Composable Functions:** Construye la UI declarativa.
* **Modifiers:** permiten aplicar estilo.
* **Surface:** contenedor visual para establecer color, sombra o forma.
* **Scaffold:** Facilita implementar barras superiores, contenido, botones flotantes, entre otros.

---

## Diseño y Composición Visual

El proyecto implementa componentes básicos como:

* **Text** para mostrar texto.
* **Surface** para delimitar áreas con color.
* **Layout Composables:** `Box`, `Row`, `Column` para organizar contenido.

Ejemplo de un texto con padding:

```kotlin
Text(
    text = "Hi, my name is $name!",
    modifier = modifier.padding(24.dp)
)
```

---

## Previsualización

El uso de `@Preview` permite observar el diseño sin compilar la aplicación completa.

Ejemplo:

```kotlin
@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    GreetingCardTheme {
        Greeting("Android")
    }
}
```

---

## Conceptos Esenciales de Compose

### Estado y recomposición

* La UI se actualiza automáticamente cuando el estado cambia.
* Se recomienda utilizar `remember` y `mutableStateOf` para almacenar estados locales.
* Pasar `Modifier` desde el exterior para mejorar flexibilidad.

---

## Ejemplos de interés

Cambiar color de fondo:

```kotlin
Surface(color = Color.Cyan) { ... }
```

Estructura base con Scaffold:

```kotlin
Scaffold { innerPadding ->
    Modifier.padding(innerPadding)
}
```

Uso de tipografía Material:

```kotlin
Text(
    text = "Hola mundo",
    style = MaterialTheme.typography.titleLarge
)
```

### Recursos recomendados

* **Modificadores de Compose:** [https://developer.android.com/jetpack/compose/modifiers](https://developer.android.com/jetpack/compose/modifiers)
* **Material 3 Components:** [https://m3.material.io/](https://m3.material.io/)
* **Jetpack Compose Pathway:** [https://developer.android.com/courses/pathways/compose](https://developer.android.com/courses/pathways/compose)

---

