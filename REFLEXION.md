# Preguntas de reflexión

## 1. Sensor dedicado vs. acelerómetro

`TYPE_STEP_COUNTER` es un sensor que cuenta los pasos en un chip de bajo consumo del propio celular. Frente a detectar pasos yo mismo con el acelerómetro tiene estas ventajas:

- **Batería:** el conteo lo hace el hardware aunque la app esté cerrada y la pantalla apagada. Con el acelerómetro tendría que mantener la app despierta leyendo datos muchas veces por segundo, lo que gasta mucha más batería.
- **Precisión:** el fabricante ya calibró el algoritmo para filtrar movimientos que no son pasos (ir en coche, agitar el teléfono). Hacerlo bien con el acelerómetro requiere filtrar la señal, detectar picos y ajustar umbrales, y aun así es fácil contar de más o de menos.
- **Simplicidad:** el sensor ya entrega el número; mi código solo tiene que leerlo.
- **Conteo continuo:** sigue sumando pasos aunque la app no esté abierta, así que al abrirla los pasos del día ya están ahí.

**Si el celular no tiene el sensor:** la app ya lo detecta (`getDefaultSensor` devuelve `null`) y muestra un mensaje. Como mejora, usaría el acelerómetro como respaldo (detectar picos en la magnitud de la aceleración) avisando que el conteo es aproximado y que solo funciona con la app abierta, o leería los pasos desde **Health Connect**, donde otras apps o un reloj inteligente pueden estar registrándolos.

## 2. Permiso en tiempo de ejecución

Desde Android 10, `ACTIVITY_RECOGNITION` es un permiso peligroso (sensible) porque revela información personal: cuándo camina, corre o se mueve una persona, sus horarios y rutinas, e indirectamente datos de salud. Por eso Android exige que la persona lo acepte explícitamente mientras usa la app y puede retirarlo en cualquier momento.

**Cómo diseñaría la pantalla:**

- Antes del diálogo del sistema, una pantalla breve que explique: "Para contar tus pasos necesitamos acceso a tu actividad física. Los datos se quedan en tu teléfono." con un botón "Continuar".
- Pedir el permiso en el momento en que se necesita (al querer empezar a contar), no al abrir la app sin contexto.
- **Si lo rechaza:** la app no se cierra ni se rompe; muestra el estado "Se necesita el permiso de actividad física" y un botón "Dar permiso". Si lo rechazó dos veces (Android ya no vuelve a mostrar el diálogo), el botón lleva a los ajustes de la app para activarlo a mano.

## 3. Un contador acumulado

El sensor devuelve el total de pasos desde que se encendió el celular. `StepStore` lo resuelve guardando en `SharedPreferences` un **baseline** (el total del sensor al empezar el día) junto con la **fecha**. Los pasos de hoy son `total actual − baseline`. Si cambia la fecha, toma el total actual como nuevo baseline; si el total es menor que el baseline, supone que el celular se reinició y pone el baseline en 0.

**Casos que no cubre bien:**

- **Reinicio a mitad del día:** al poner el baseline en 0, los pasos de antes del reinicio se pierden. Por ejemplo: llevaba 3,000 pasos, reinicio, camino 500 y la app muestra 500 en vez de 3,500. Además, si después del reinicio el total nuevo supera el baseline viejo antes de abrir la app, el reinicio ni siquiera se detecta y el número sale mal.
- **App cerrada durante horas:** el sensor sigue contando, así que no se pierden pasos, pero el día solo "empieza" cuando la app recibe su primer evento. Si no la abro hasta las 3 p. m., el baseline se toma a esa hora y los pasos de la mañana no cuentan para hoy. Al revés, los pasos que hice anoche después de mi última lectura se van al día siguiente o se pierden.
- **Cambio de huso horario:** la fecha se calcula con la hora local; al viajar, el día puede cambiar antes o después de medianoche "real" y se reinicia el conteo antes de tiempo o se juntan dos días.
- **Botón reiniciar antes del primer evento:** `lastTotal` vale 0 hasta que llega la primera lectura, así que reiniciar en ese momento guarda un baseline de 0 y el contador muestra todos los pasos desde que se encendió el celular.

**Para un historial confiable** usaría una base de datos local con **Room** (una tabla con fecha y pasos por día) en lugar de un solo valor en `SharedPreferences`, guardaría también los pasos acumulados del día antes de cada reinicio, y programaría con **WorkManager** una lectura periódica (por ejemplo, cerca de medianoche y al encender el teléfono con `BOOT_COMPLETED`) para cerrar el día aunque la app no se abra. Otra opción es usar **Health Connect**, que ya guarda un historial de pasos estándar en Android.

## 4. Privacidad y batería

**Ventajas de guardarlos solo en el dispositivo:**

- La persona mantiene el control: nadie más ve sus datos de actividad.
- No hay riesgo de que se filtren por un hackeo a un servidor.
- La app funciona sin internet y no gasta datos ni batería en enviar información.
- Es más fácil cumplir leyes de protección de datos (en México, la Ley Federal de Protección de Datos Personales en Posesión de los Particulares), porque no hay tratamiento de datos en servidores propios.

**Si quisiera sincronizarlos con un servidor:**

- Pedir consentimiento explícito y separado, con un aviso de privacidad claro sobre qué se envía y para qué.
- Enviar solo lo mínimo necesario (total de pasos por día, no cada evento ni la ubicación).
- Cifrar en tránsito (HTTPS) y en reposo, con autenticación de usuario.
- Sincronizar en lotes con **WorkManager**, solo con Wi-Fi o con el celular cargando, para no gastar batería.
- Permitir desactivar la sincronización, exportar los datos y borrar la cuenta y todos sus datos del servidor.

## 5. Mejoras y a quién ayuda

**Funciones que agregaría:**

1. **Meta diaria con barra de progreso** (por ejemplo, 8,000 pasos) y una notificación al cumplirla. Es la mejora con más impacto para motivar.
2. **Historial semanal con gráfica de barras**, usando Room para guardar los datos de cada día.
3. **Distancia y calorías estimadas** a partir de la longitud de zancada (estatura × 0.415 aprox.).
4. **Recordatorios** si la persona lleva mucho tiempo sin moverse.

**A quién podría ayudar más:**

- **Personas con trabajos sedentarios u oficinistas:** recordatorios para levantarse y metas pequeñas.
- **Adultos mayores:** el diseño cambiaría a números y botones más grandes, alto contraste, menos opciones en pantalla y metas más bajas y realistas; incluso la opción de compartir un resumen con un familiar.
- **Personas en rehabilitación o con indicación médica de caminar:** metas que suban poco a poco y un historial fácil de mostrar a su médico.

En todos los casos el principio sería el mismo: mostrar primero el número del día y el progreso hacia la meta, y dejar lo demás en una segunda pantalla.
