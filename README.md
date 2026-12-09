# Plants vs. Zombies Mejorado V7

Esta versión amplía la V6 con guardado exportable/importable, nuevas mejoras de tienda, banco solar, reducción de recarga y un reto final de jefe en la azotea.

# Garden Defense — versión académica 4.0

Recreación académica no oficial de un videojuego de defensa de jardín. Desarrollada a partir del proyecto exportado de Google AI Studio, con recursos gráficos propios y mejoras independientes. No constituye una reproducción exacta del videojuego comercial.

## Ejecutar en Windows

En Visual Studio Code, abre esta carpeta completa. Detén el servidor de la versión anterior con Ctrl+C. Ejecuta en la terminal:

```powershell
npm.cmd install
npm.cmd run dev
```

Abre `http://localhost:3000/`. La versión de esbuild permanece en `^0.28.0` para evitar el conflicto observado anteriormente con Vite. No uses `npm audit fix --force` sin analizar los cambios.

## Cambios de la versión 4

- 11 plantas y 9 zombis definidos e integrados en el motor y almanaque. Se añaden seta solar, nuez gigante, calabaza saltarina y flor de hielo; zombis escudero y gigante. Sus ilustraciones son propias, algunas derivadas de recursos de la versión anterior. Las habilidades son variantes académicas, no una copia exacta de las del juego comercial.
- La seta solar produce soles; la nuez gigante ofrece mayor resistencia; la calabaza actúa cuando un enemigo se acerca por su carril; la flor de hielo ralentiza los enemigos presentes. El escudero pierde su protección gráfica cuando baja su resistencia y el gigante tiene mayor tamaño, resistencia y daño.
- Piscina y tejado usan nuevas texturas WebP locales precargadas. Se conserva el jardín base, que sigue siendo una adaptación del escenario diurno para los otros mundos, no un fondo independiente completo.
- Se conservan los 50 niveles configurados, los cinco mundos, el modo demostración, los modos adicionales iniciales, guardado y tienda.
- Bandeja de semillas compactada para acomodar más plantas.

## Verificaciones realizadas

Se transpilaron los 18 archivos TS/TSX de src y tests sin diagnósticos sintácticos y pasaron 11 pruebas unitarias de reglas, incluyendo configuración de niveles, oleadas, victoria, cortacéspedes y habilidades de las nuevas plantas. Se renderizaron los cinco escenarios con el renderizador del proyecto y sus recursos gráficos, colocando entidades de ejemplo. Esto no equivale a jugar los 50 niveles ni a probar la interfaz completa.

No se realizó instalación completa ni compilación de producción aquí: el entorno no pudo resolver el registro npm. Tampoco se instaló ni probó un APK ni se sincronizó una cuenta externa.

## Pruebas completas en Windows

En una terminal nueva, con dependencias instaladas:

```powershell
npm.cmd test
npm.cmd run lint
npm.cmd run build
npm.cmd run preview
```

La prueba de sintaxis previa no sustituye al chequeo de tipos `lint`. En modo demostración, revisa al menos un nivel de cada mundo (1-1, 2-1, 3-1, 4-1, 5-1), y los últimos niveles donde aparecen los nuevos enemigos. Prueba también una partida normal con victoria y derrota; comprueba que la demostración no modifica monedas ni progreso. Revisa pausa, reinicio, compra, almanaque, recargas, colocación, cortacéspedes, guardado después de cerrar y abrir, modos adicionales, audio y escala de la interfaz. Para verificar todos los niveles, completa cada uno y registra el resultado. Los ajustes de equilibrio todavía están pendientes.

## Conservar Google AI Studio y sincronizar

La documentación oficial de Build mode describe la sincronización de proyectos mediante GitHub: https://ai.google.dev/gemini-api/docs/aistudio-build-mode

1. Conserva el proyecto original de AI Studio y exporta una copia de seguridad externa.
2. Si no lo está, conecta el proyecto a un repositorio privado de GitHub desde la configuración del proyecto. Exporta primero el código original a ese repositorio.
3. Clona el repositorio en tu ordenador y reemplaza los archivos del proyecto por esta revisión. Conserva la carpeta .git. No subas node_modules, dist, .env, claves API ni credenciales. Revisa los cambios antes del commit y push. Usa una rama de revisión si deseas conservar la rama original sin cambios.
4. En el proyecto de AI Studio, abre Settings > GitHub y utiliza Pull changes, si la opción está disponible y la rama seleccionada contiene el commit. Verifica la vista previa y el historial. Alternativamente, Build > + > Import from GitHub permite importar el repositorio como un proyecto distinto, pero eso no conserva el mismo historial de chat.
5. Si los controles no aparecen en tu cuenta, no borres ni reemplaces el proyecto original. Consulta la documentación y presenta la revisión externa por separado hasta verificar la sincronización.

No se ha conectado a tu repositorio ni a tu cuenta. La incorporación real depende de tus permisos y de las funciones disponibles en tu interfaz.

## Android / APK

Requisitos: Android Studio y el JDK/SDK compatibles con Capacitor 8, Node.js compatible y acceso a npm. Documentación: https://capacitorjs.com/docs/v8/getting-started/environment-setup y https://capacitorjs.com/docs/android

En PowerShell, desde la raíz del proyecto, puedes ejecutar los siguientes comandos manualmente (también existe `scripts/preparar-android.ps1` para automatizarlos si tu configuración de PowerShell permite ejecutar el archivo; no necesitas cambiar las políticas de seguridad para usar los comandos manuales):

```powershell
npm.cmd install
npm.cmd install @capacitor/core@8 @capacitor/android@8
npm.cmd install -D @capacitor/cli@8
npm.cmd test
npm.cmd run build
npx.cmd cap add android
npx.cmd cap sync android
npx.cmd cap open android
```

`cap add android` solo se ejecuta si aún no existe la carpeta android. En `android/app/src/main/AndroidManifest.xml`, agrega `android:screenOrientation="landscape"` en la actividad MainActivity. Si ejecutas el script de preparación, este ajuste se aplica al manifiesto automáticamente.

En Android Studio, sincroniza Gradle y usa Build > Generate App Bundles or APKs > Generate APKs (el nombre puede variar por versión). El APK debug suele guardarse en `android/app/build/outputs/apk/debug/app-debug.apk`. Es un instalador de prueba, no un paquete de publicación comercial. Instálalo únicamente en tu dispositivo de pruebas y comprueba toque, orientación, audio, persistencia, pausa al salir y funcionamiento sin conexión. No se ha generado el binario en este entorno.

No uses recursos extraídos de juegos comerciales sin autorización. Conserva los recursos propios y explica el origen y las modificaciones del proyecto durante tu exposición.

## Versión 5.0 — interfaz, selección de semillas y motor

- Menú principal nuevo con título temático, escenario existente, acceso directo al próximo nivel, selector de retos, progreso real de campaña y opciones gráficas/sonido persistentes.
- Selección previa de semillas: siete espacios, ocho con la mejora de tienda, vista de enemigos previstos y validación de cartas ofensivas. Los retos de presupuesto excluyen las productoras.
- Dos retos por categoría (seis en total). Son variantes de las mecánicas existentes, no todos los modos del juego comercial.
- Las nueve variantes de zombis disponen de atlas de ocho fotogramas (72 en total), con diferencias de ritmo; se redibujaron las dos setas y se retocó la nuez gigante. Se conservan los fondos base. No son gráficos idénticos a los de PopCap.
- El motor utiliza un cursor para consumir las oleadas ordenadas sin recorrer las ya generadas, agrupa enemigos y plantas por carril, reduce las actualizaciones del HUD, limita efectos transitorios, suspende la simulación al ocultar la pestaña y ofrece objetivos de dibujo de 30, 45 o 60 FPS sin cambiar la velocidad de simulación. Se limitan sonidos muy frecuentes. No se han medido FPS ni consumo en dispositivos reales.
- Controles de teclado: 1–8 para cartas, espacio para pausa, Escape para cancelar selección o pausar. Se mantiene selección táctil por pulsación.
- 16 pruebas unitarias de reglas superadas y 19 archivos TypeScript/TSX transpilados sin errores sintácticos en esta revisión. Esto no sustituye la instalación de dependencias, comprobación de tipos, compilación y pruebas manuales. No se han ejecutado partidas completas ni generado el APK, ni sincronizado la cuenta de AI Studio.

Prueba especialmente la selección de semillas en niveles nocturnos y de piscina, reinicio, pausa al cambiar de pestaña, los tres perfiles gráficos, acceso a cada reto y progreso después de una victoria. Para comparar rendimiento utiliza el panel Performance del navegador en las mismas condiciones y en Android real.

## V6: retos, tutorial y diagnóstico de rendimiento
- Supervivencia infinita: conserva el jardín al pasar de ronda, reinicia el cursor de oleadas, aumenta la dificultad hasta un límite y concede 100 soles por ronda completada. El calendario de aparición se reemplaza por ronda para no acumular entradas indefinidamente.
- Cinta de semillas simplificada: el mazo seleccionado se ofrece en orden circular, sin coste, con espera de tres segundos entre colocaciones y recarga individual. No es aún la cinta animada del juego comercial.
- Tercer puzle: tejado con presupuesto fijo. Guía paginada de cuatro pasos, cuatro logros según campaña completada, madurez y cosechas persistentes en Jardín Zen.
- FPS de dibujo: contador medido por intervalos de un segundo. No es una certificación de rendimiento; baja durante pausa. Guarda el valor en partidas reales para comparar perfiles. Se conserva el motor y el arte previo; no se declara una renovación integral de sprites ni fondos.
- Verificación local: ejecuta `scripts\verificar-windows.cmd` desde la terminal de Windows (o ejecuta individualmente `npm.cmd install`, `npm.cmd test`, `npm.cmd run lint`, `npm.cmd run build`). No desactives políticas de seguridad. Si falla, registra el error exacto. Prueba los nuevos modos, reinicio tras varias rondas, toque y persistencia antes de sincronizar o empaquetar Android.
- Pendiente: jefe final con comportamiento propio, nuevos personajes y animaciones, fondos independientes, pruebas de navegador de los 50 niveles, sincronización de cuenta y APK real. Se comprobaron sintaxis y pruebas de reglas; no compilación completa.

## V8.0 — arte y renderizado
- Nueve atlas WebP de ataque (8 fotogramas cada uno). El motor selecciona caminar o comer según `isEating`; la animación usa el reloj de simulación y respeta pausa y ralentización.
- Tejado con fondo independiente generado en Canvas (cielo, silueta urbana y superficie de tejas), sin reutilizar el jardín.
- Gradiente de niebla reutilizado hasta cambio de tamaño, caché de escenario invalidada también al cargar textura, orden de dibujo por carril sin ordenar globalmente.
- Se conservan reglas, guardado, niveles y modos de V7. No se afirma equivalencia artística con el original ni rendimiento medido en dispositivos reales.
