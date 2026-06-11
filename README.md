# Pokédex API - Flutter Application

Una aplicación móvil moderna e interactiva desarrollada en **Flutter** que consume la [PokéAPI](https://pokeapi.co/) para mostrar información detallada sobre los Pokémon. 

---

## 🚀 Características Clave

La aplicación está dividida en dos secciones principales (Tabs):

### 1. Pestaña de Búsqueda (Buscar)
* Permite buscar cualquier Pokémon por su **nombre** o su **número de ID de la Pokédex**.
* Caja de búsqueda de diseño premium tipo cápsula con sombreado y botón flotante de acción rápida.
* Muestra la tarjeta del Pokémon con toda su información cargada en tiempo real.

### 2. Pestaña de Lista con Scroll Infinito (Lista)
* Carga la lista global de Pokémon de **5 en 5**.
* Implementa un scroll infinito automático: a medida que el usuario se desplaza hacia abajo, se solicitan más personajes.
* Para optimizar el rendimiento y la velocidad de renderizado, las consultas de detalles de cada lote se ejecutan en **paralelo** utilizando `Future.wait`.

---

## 📊 Información Detallada (10 Elementos del Pokémon)

Cada tarjeta del Pokémon (`PokemonCard`) muestra exactamente **10 atributos** clave estructurados estéticamente:

1. **ID**: Número correlativo de la Pokédex formateado (ej: `#025`).
2. **Nombre**: Nombre oficial en mayúsculas.
3. **Imagen de Alta Resolución**: Muestra el *Official Artwork* original con respaldo al sprite clásico de frente.
4. **Tipos (Badges)**: Píldoras de colores y bordes dinámicos que se adaptan al tipo elemental (ej: Fuego, Agua, Planta, Eléctrico, etc.).
5. **Altura**: Convertida de decímetros a **metros** (ej: `0.4 m`).
6. **Peso**: Convertido de hectogramos a **kilogramos** (ej: `6.0 kg`).
7. **Experiencia Base**: Puntos de experiencia del Pokémon (`XP`).
8. **Movimientos Totales**: Cantidad de movimientos únicos que puede aprender en los videojuegos.
9. **Habilidades con Íconos**: Distingue las habilidades normales (ícono de destello ⚡) de las habilidades ocultas (ícono de ojo tachado 👁️‍عون).
10. **Estadísticas Base Gráficas**: Barras de progreso de color interactivo según el atributo: Vida (HP), Ataque, Defensa, Ataque Especial, Defensa Especial y Velocidad.

---

## 🛠️ Requisitos de Instalación

1. Tener instalado el SDK de **[Flutter](https://docs.flutter.dev/get-started/install)** (versión compatible con Dart 3.x).
2. Conectividad a internet en tu ordenador, emulador o dispositivo móvil físico.

---

## ⚙️ Cómo Ejecutar el Proyecto

Sigue estos pasos en tu terminal dentro de la carpeta raíz del proyecto:

1. **Descargar las dependencias**:
   ```bash
   flutter pub get
   ```

2. **Analizar el código** (opcional, para verificar que no haya advertencias):
   ```bash
   flutter analyze
   ```

3. **Ejecutar en tu dispositivo o emulador**:
   ```bash
   flutter run
   ```

---

## 📱 Notas sobre Dispositivos Móviles
Se ha habilitado explícitamente el permiso de Internet en el archivo `android/app/src/main/AndroidManifest.xml` mediante la etiqueta:
```xml
<uses-permission android:name="android.permission.INTERNET" />
```
Esto garantiza que la aplicación pueda realizar peticiones HTTP para descargar datos e imágenes oficiales de los servidores de PokéAPI en compilaciones finales (Release).
