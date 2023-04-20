Requerimientos funcionales.

* Ubicación de las unidades de transporte público en tiempo real.
* Estimación de tiempos en puntos partida.
* Visualización de las diferentes rutas de las unidades de transporte público.
* Transmisión de ubicación en tiempo real por parte del conductor o usuarios.

La aplicación cuenta con la interfaz principal que mostrará un render de un mapa interactivo de la 
ciudad de Chihuahua. En ella se pueden ver las rutas que se hayan seleccionado con anterioridad.

En la parte superior derecha estará el apartado para las diferentes opciones de interacción con la 
aplicación:
1. Iniciar sesión
2. Configuración 
* > General
* > > Mantener la pantalla encendida
* > > Mover la cámara
* > > Mantener la sesión
3. Apariencia
* > Tema
* > Color de la ruta
4. Acerca de

La aplicación utiliza un servidor en TypeScript para poder funcionar y almacenar información 
acerca de la aplicación, de momento la aplicación está desarrollada en Kotlin y React, y por medio de Google Cloud tenemos acceso a la API de Google Maps para poder realizar el render del mapa