# 👋 Proyecto Android - Hola Mundo

Este es un proyecto Android básico que muestra un mensaje de **Hola Mundo** acompañado de una imagen estilo **TV Banner** con el logotipo de Android.

---

## 🛠️ Pasos realizados

### 1. Creación del proyecto
- Proyecto **vacío** creado en Android Studio.
- Configuración mínima sin Activity inicial.

### 2. Añadir una `Activity`
- Se creó una nueva **Empty Activity** manualmente.
- Se configuró como pantalla principal (`MainActivity`).

### 3. Inserción de un `TextView`
- En el archivo `activity_main.xml` se insertó un `TextView` con el texto:

### 4. Inserción de un ImageView (TV Banner)
- Se añadió un ImageView en el archivo activity_hola_mundo.xml para mostrar el logotipo de Android.

### ⚠️ Dificultades encontradas
Durante la inserción del banner, el texto del mismo no se mostraba inicialmente. Esto causó algo de confusión al verificar que la imagen se generaba correctamente, pero el texto no aparecía.

### 🔍 Ajustes realizados
Se inspeccionó el archivo ic_banner.xml generado automáticamente por Android Studio. Tras varias pruebas, se realizó lo siguiente:

Se modificaron los atributos de las siguientes propiedades en el archivo XML generado:

- translateX: Ajuste para mover la posición horizontal del texto.
- scaleX: Ajuste para la escala horizontal del texto.

Estos ajustes permitieron que el texto se posicionara correctamente y apareciera como se esperaba en el diseño.

### ❓ Causa del error
Aunque el ajuste solucionó el problema, las causas exactas del comportamiento errático siguen sin estar claras.
