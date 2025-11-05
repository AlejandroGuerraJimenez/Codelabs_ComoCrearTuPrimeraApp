# Greeting Card App

Aplicación Android desarrollada con **Kotlin** y **Jetpack Compose** que muestra un mensaje personalizado de saludo en pantalla.

---

## Características

- Creada con **Jetpack Compose**
- Saludo personalizado usando parámetros
- Uso del sistema de temas de Compose (`GreetingCardTheme`)
- Vista previa habilitada con `@Preview`

---

## ¿Cómo funciona?

La aplicación está compuesta por tres elementos principales:

### `MainActivity`
- Inicia la aplicación y define el contenido mediante `setContent`
- Aplica el tema `GreetingCardTheme` a toda la UI
- Usa un `Surface` que ocupa toda la pantalla y establece el color de fondo
- Presenta el saludo llamando al composable `Greeting("Android")`

### `Greeting(name)`
- Muestra un texto de saludo utilizando el nombre recibido como parámetro
- Envuelve el mensaje dentro de un `Surface` verde para resaltar el contenido
- Aplica `padding(24.dp)` al texto para mejorar su legibilidad

### `GreetingPreview()`
- Permite ver el diseño directamente desde Android Studio sin ejecutar la app
- Utiliza como ejemplo el nombre `"Meghan"`

---

#### Captura de Pantalla

<img width="397" height="183" alt="image" src="https://github.com/user-attachments/assets/82478de1-baff-483e-8543-40bd2f279a85" />


## Personalización

Puedes personalizar el nombre que aparece en la tarjeta editando este parámetro:

```kotlin
Greeting("Tu Nombre")
```

## Autor

**Alejandro Guerra Jimenez** 

📧 Email: alejandroguerraj013@gmail.com

🔗 GitHub: [Alejandro-Guerra-Jimenez](https://github.com/Alejandro-Guerra-Jimenez)

🔗 GitHub: [AlejandroGuerraJimenez](https://github.com/AlejandroGuerraJimenez)
