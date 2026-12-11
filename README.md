# Step Counter

App de Android escrita en Kotlin que cuenta los pasos del día usando el sensor de pasos del celular (`Sensor.TYPE_STEP_COUNTER`).

La app:

- Obtiene el `SensorManager` desde el contexto (`getSystemService(Context.SENSOR_SERVICE)`) y le pide un sensor específico con `getDefaultSensor(Sensor.TYPE_STEP_COUNTER)`.
- Pide el permiso de actividad física (`ACTIVITY_RECOGNITION`) en tiempo de ejecución (Android 10 o superior).
- Guarda un punto de partida (baseline) por día en `SharedPreferences` para mostrar solo los pasos de hoy.
- Permite reiniciar el conteo con un botón.

## Estructura

```
StepCounter/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/example/stepcounter/
        │   ├── MainActivity.kt   # Pantalla, permiso y lectura del sensor
        │   └── StepStore.kt      # Cálculo de los pasos de hoy (baseline diario)
        └── res/
            ├── layout/activity_main.xml
            └── values/strings.xml, themes.xml
```

## Requisitos

- Android Studio (Koala o más reciente) con JDK 17.
- Un celular Android real con sensor de pasos (Android 7.0 / API 24 o superior). El emulador normalmente no trae este sensor.

## Cómo ejecutarlo

1. Clona el repositorio o descárgalo como ZIP.
2. Abre la carpeta `StepCounter` en Android Studio (**File → Open**) y espera a que Gradle sincronice.
3. Activa la **depuración USB** en el celular y conéctalo a la computadora.
4. Presiona **Run** y acepta el permiso de actividad física.
5. Camina con el teléfono en la mano o en el bolsillo y observa cómo sube el contador.

> Los primeros pasos pueden tardar unos segundos en aparecer, porque el sensor agrupa los eventos para ahorrar batería.

## Preguntas de reflexión

Las respuestas están en [REFLEXION.md](REFLEXION.md).
