# Taller 3 – Computación Móvil

App Android en la que los usuarios se registran, comparten su ubicación en tiempo real y ven en un mapa a los demás usuarios que están disponibles. Cuando alguien se marca como disponible, el resto recibe una notificación.

## Funcionalidades

- Registro e inicio de sesión con Firebase Auth, con foto de perfil en Firebase Storage.
- Puntos de interés cargados desde `res/raw/locations.json` y mostrados en el mapa.
- Cambio de estado a **disponible / desconectado**.
- Lista de usuarios disponibles y seguimiento de su ubicación en el mapa.
- Notificación push cuando un usuario se pone disponible.

## Arquitectura

```mermaid
flowchart LR
    subgraph App["App Android · Kotlin + Compose"]
        UI[Login · Register · Home<br/>AvailableUsers · MapAvailableUsers]
    end
    UI --> AUTH[Firebase Auth]
    UI --> RTDB[(Realtime Database)]
    UI --> ST[Firebase Storage]
    UI --> MAPS[Google Maps + ubicación]
    RTDB -->|cambio de estado| CF[Cloud Function<br/>notifyUserAvailable]
    CF --> FCM[Firebase Cloud Messaging]
    FCM -->|notificación| UI
```

## Estructura

```
taller-3-cm/
├── app/src/main/java/com/example/taller3_sophiemejia_estebanblanco/
│   ├── screens/      Login, Register, Home, AvailableUsers, MapAvailableUsers
│   ├── navigation/   Rutas entre pantallas
│   ├── model/        Usuario
│   ├── shared/       Componentes y utilidades comunes
│   ├── util/         Lectura de ubicaciones y servicio de notificaciones
│   └── theme/        Colores y tipografía
└── functions/        Cloud Function en TypeScript que envía las notificaciones
```

## Ejecución

1. Abrir el proyecto en Android Studio.
2. Ejecutar la configuración `app` en un emulador o dispositivo con Google Play Services.

Para desplegar la función:

```bash
cd functions
npm install
npm run deploy
```

---

Taller de Computación Móvil, Pontificia Universidad Javeriana.
**Integrantes:** Sophie Mejía · Esteban Blanco
