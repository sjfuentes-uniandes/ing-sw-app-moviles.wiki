## Pruebas de reconocimiento y aleatorias

Los dispositivos utilizados son:
* Pixel 9 API 36
* 
* 
* 

### Monkey testing

Para las pruebas Monkey, se utilizó dispositivos físicos conectados a Android Studio, se instaló el APK de la aplicación y se procedio a ejecutar el siguiente comando:

`adb shell monkey -p com.example.vinilos -v 300`

Esto permite generar 300 eventos aleatorios dentro de todo el paquete de la applicación, este procedimiento se realizó en varios dispositivos físicos un total de 10 veces en cada uno, obtiendo un reporte como el que se muestra a continuación:

```
bash arg: -p
  bash arg: com.example.vinilos
  bash arg: -v
  bash arg: 300
args: [-p, com.example.vinilos, -v, 300]
 arg: "-p"
 arg: "com.example.vinilos"
 arg: "-v"
 arg: "300"
data="com.example.vinilos"
:Monkey: seed=1764520207297 count=300
:AllowPackage: com.example.vinilos
:IncludeCategory: android.intent.category.LAUNCHER
:IncludeCategory: android.intent.category.MONKEY
// Event percentages:
//   0: 15.0%
//   1: 10.0%
//   2: 2.0%
//   3: 15.0%
//   4: -0.0%
//   5: -0.0%
//   6: 25.0%
//   7: 15.0%
//   8: 2.0%
//   9: 2.0%
//   10: 1.0%
//   11: 13.0%
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.example.vinilos/.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.example.vinilos/.MainActivity } in package com.example.vinilos
:Sending Trackball (ACTION_MOVE): 0:(2.0,-1.0)
:Sending Trackball (ACTION_MOVE): 0:(-3.0,-4.0)
:Sending Trackball (ACTION_MOVE): 0:(-4.0,1.0)
:Sending Trackball (ACTION_MOVE): 0:(-3.0,2.0)
:Sending Flip keyboardOpen=false
Got IOException performing flipjava.io.FileNotFoundException: /dev/input/event0: open failed: EACCES (Permission denied)
    // Injection Failed
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.example.vinilos/.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.example.vinilos/.MainActivity } in package com.example.vinilos
    //[calendar_time:2025-11-27 10:57:47.038  system_uptime:470503331]
    // Sending event #100
    //[calendar_time:2025-11-27 10:57:47.055  system_uptime:470503333]
    // Sending event #100
:Sending Trackball (ACTION_MOVE): 0:(-4.0,-4.0)
:Sending Trackball (ACTION_MOVE): 0:(-4.0,-4.0)
    // Rejecting start of Intent { act=android.intent.action.DIAL_EMERGENCY pkg=com.google.android.apps.safetyhub cmp=com.google.android.apps.safetyhub/.emergencydialer.ui.EmergencyDialerActivity } in package com.google.android.apps.safetyhub
:Sending Trackball (ACTION_MOVE): 0:(-2.0,-4.0)
:Sending Trackball (ACTION_MOVE): 0:(-4.0,0.0)
:Sending Trackball (ACTION_UP): 0:(0.0,0.0)
:Sending Trackball (ACTION_MOVE): 0:(4.0,1.0)
    //[calendar_time:2025-11-27 10:57:47.295  system_uptime:470503573]
    // Sending event #200
:Sending Trackball (ACTION_MOVE): 0:(-5.0,-3.0)
:Sending Trackball (ACTION_MOVE): 0:(1.0,2.0)
:Sending Trackball (ACTION_MOVE): 0:(1.0,-3.0)
:Sending Trackball (ACTION_MOVE): 0:(-4.0,0.0)
:Sending Trackball (ACTION_MOVE): 0:(4.0,1.0)
Events injected: 300
:Sending rotation degree=0, persist=false
:Dropped: keys=0 pointers=0 trackballs=0 flips=1 rotations=0
## Network stats: elapsed time=556ms (0ms mobile, 0ms wifi, 556ms not connected)
// Monkey finished
```

Durante la ejecución de las pruebas Monkey en el primer dispositivo, no se detecta ningun error en la aplicación

### Pruebas de exploración

Para las pruebas exploratorias, se utilizó Firebase Test Lab, se corrió una prueba Robo en un Pixel 5, nivel de API30 y se obtuvieron los siguientes resultados:

* Duración de la pruebas de 5 minutos
* 110 Acciones realizadas
* 1 Actividad
* 16 Pantallas 

<img width="1144" height="573" alt="image" src="https://github.com/user-attachments/assets/a3c6ece1-b6c9-4dec-8ed6-63118549275a" />

Los artefactos de pruebas generados se pueden encontrar en el siguientes [enlace](https://console.cloud.google.com/storage/browser/test-lab-6xrub9n6f94ws-jwu9quaqv890i/web-build_20251127_9olt/redfin-30-en_US-portrait/artifacts;tab=objects?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&prefix=&forceOnObjectsSortingFiltering=false)

Además la herramienta generó un video con todas las acciones tomadas que se puede encontrar [aquí](https://uniandes-my.sharepoint.com/:v:/g/personal/sj_fuentes_uniandes_edu_co/IQBIl-aOd27iT7jH8hTamxVmAVTSQUV5u06ozhveHpxyPrE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Wqr094)

En cuanto al rendimiento la aplicación tiene lo siguientes resultados:

* Tiempo para la visualización inicial: 373ms

<img width="1235" height="423" alt="image" src="https://github.com/user-attachments/assets/8d702d69-8480-48cd-829e-b5f924a45937" />

Finalmente, en el apartado de accesibilidad se obtienen los siguientes resultados:

<img width="1269" height="436" alt="image" src="https://github.com/user-attachments/assets/bcbaed7a-3281-4e2d-b031-13d804889e1d" />


