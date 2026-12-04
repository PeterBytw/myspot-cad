# MySpot — Sistema Inteligente de Control de Estacionamientos (CAD + IoT Cloud)

Plataforma demostrativa en tiempo real para el proyecto final de **Herramientas CAD** (Prof. Aaron Solis), integrada con **Firebase Cloud Firestore** y diseño de hardware en **Wokwi + EasyEDA** adaptado al ecosistema de **Panamá (PanaPass / ENA)**.

## Características en Vivo
- **App Móvil (Usuario):** Registro/edición de conductor, placa y Tag PanaPass, reserva de Bahía #14 en radio < 1 km, filtro de validación en entrada y salida sin taquilla.
- **Nodo Hardware PCB (Bahía #14):** Simulación del microcontrolador (`D3–D13`) con sensor ultrasónico cenital (`S1`), sensor de piso (`S2`), validación temporal anti-rebote (`3 s`) para **Fail-Proof (`e.a`, `e.b`, `e.c`)**, y ventana de gracia de `5 s` antes de aplicar penalización.
- **Base de Datos Cloud Firestore:** Sincronización instantánea multi-dispositivo (abre `?view=app` en tu celular y la vista PCB en tu laptop).

## Integrantes
- Henry Solis (`8-1044-1600`)
- Erick Gómez (`8-1942-1921`)
- Daniel Samaniego (`8-1054-1923`)
- María Daguerre (`8-1041-440`)
