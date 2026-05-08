<div align="center">

<img width="140" src="https://github.com/isairey.png" />

# 🎵 Firebase Music Streaming

### Streaming musical en tiempo real con Firebase 🚀

<p align="center">
  Aplicación Android desarrollada para reproducir música en tiempo real utilizando <b>Firebase Storage</b> y <b>Firebase Realtime Database</b>, permitiendo almacenar, gestionar y escuchar canciones desde la nube.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-Supported-success?style=for-the-badge&logo=android">
  <img src="https://img.shields.io/badge/Firebase-Integrated-orange?style=for-the-badge&logo=firebase">
  <img src="https://img.shields.io/badge/minSdkVersion-16-blue?style=for-the-badge">
  <img src="https://img.shields.io/github/stars/isairey/Firebase-Music-Streaming?style=for-the-badge">
  <img src="https://img.shields.io/github/forks/isairey/Firebase-Music-Streaming?style=for-the-badge">
  <img src="https://img.shields.io/github/license/isairey/Firebase-Music-Streaming?style=for-the-badge">
</p>

<p align="center">
  <a href="#-preview">Preview</a> •
  <a href="#-características">Características</a> •
  <a href="#-tecnologías-utilizadas">Tecnologías</a> •
  <a href="#-instalación">Instalación</a> •
  <a href="#-firebase">Firebase</a>
</p>

</div>

---

# 🌊 Acerca del Proyecto

**Firebase Music Streaming** es una aplicación Android enfocada en el streaming musical desde la nube utilizando Firebase como backend principal.

La aplicación permite subir canciones al almacenamiento en la nube y reproducirlas en tiempo real mediante una interfaz simple y moderna.

Gracias a Firebase, el proyecto ofrece sincronización rápida, almacenamiento multimedia y acceso remoto a las canciones desde cualquier dispositivo Android compatible.

---

# 📸 Preview

<div align="center">

<img src="https://github.com/Fut1le/Firebase-Music-Streaming/blob/main/images/1.jpg" width="30%"/>
<img src="https://github.com/Fut1le/Firebase-Music-Streaming/blob/main/images/2.jpg" width="30%"/>
<img src="https://github.com/Fut1le/Firebase-Music-Streaming/blob/main/images/3.jpg" width="30%"/>

</div>

---

# ✨ Características

## 🎧 Streaming Musical

- ▶️ Reproducción de música en tiempo real
- ☁️ Streaming desde Firebase Storage
- 🎵 Gestión de canciones online
- 📀 Portadas de álbumes
- 🔊 Reproductor multimedia integrado
- 📱 Interfaz optimizada para Android

---

## 🔥 Integración Firebase

- ☁️ Firebase Storage
- 📡 Firebase Realtime Database
- 🔔 Sistema de notificaciones
- ⚡ Sincronización en tiempo real

---

## 🛠️ Fácil Personalización

- 🧩 Código fácil de modificar
- 🎨 Estructura simple y escalable
- 🚀 Ideal para proyectos educativos o personales

---

# 🛠️ Tecnologías Utilizadas

## 📱 Desarrollo Android

<p>
  <img src="https://skillicons.dev/icons?i=java,androidstudio" />
</p>

- Java
- Android SDK
- Android Studio

---

## ☁️ Backend & Cloud

<p>
  <img src="https://skillicons.dev/icons?i=firebase" />
</p>

- Firebase Storage
- Firebase Realtime Database
- Firebase Authentication

---

## 🧰 Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=git,github,gradle" />
</p>

- Git & GitHub
- Gradle
- Firebase Console

---

# 📂 Estructura del Proyecto

```bash
Firebase-Music-Streaming/
│
├── app/                 # Aplicación principal Android
├── images/              # Capturas del proyecto
├── gradle/              # Configuración Gradle
├── build.gradle
├── settings.gradle
└── README.md
```

---

# ⚡ Instalación

## 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/isairey/Firebase-Music-Streaming.git
cd Firebase-Music-Streaming
```

---

## 2️⃣ Abrir en Android Studio

Selecciona la carpeta del proyecto y espera a que Gradle sincronice.

---

## 3️⃣ Crear Proyecto Firebase

1. Crear un nuevo proyecto en Firebase Console
2. Agregar aplicación Android
3. Descargar:

```bash
google-services.json
```

4. Colocarlo dentro de:

```bash
/app
```

---

# 🔥 Configuración Firebase

## ☁️ Activar Servicios

Desde Firebase Console habilitar:

- Firebase Storage
- Firebase Realtime Database

---

# 🔐 Firebase Storage Rules

```js
service firebase.storage {
    match /b/YOUR_APP_ID.appspot.com/o {
        match /{allPaths=**} {
            allow read, write: if true;
        }
    }
}
```

---

# 📡 Firebase Realtime Database Rules

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

---

# ▶️ Ejecutar Proyecto

Conectar un dispositivo Android o iniciar un emulador y ejecutar:

```bash
Run app
```

Desde Android Studio 🚀

---

# 🚀 Funcionalidades Completadas

## ✅ Implementado

- 🎵 Streaming online
- ☁️ Integración Firebase
- 📀 Portadas de canciones
- 🔔 Notificaciones multimedia
- 📡 Base de datos en tiempo real
- 📱 UI Android funcional

---

# 📊 Roadmap

## 🚧 Próximamente

- ❤️ Sistema de favoritos
- 🎶 Playlists personalizadas
- 🔎 Buscador de canciones
- 🌙 Modo oscuro
- 📱 Diseño Material You
- 🎧 Reproducción en segundo plano
- 📂 Categorías musicales

---

# 🤝 Contribuciones

Las contribuciones son bienvenidas ❤️

## Pasos para contribuir

1. Haz Fork del proyecto
2. Crea una rama

```bash
git checkout -b feature/nueva-funcion
```

3. Realiza tus cambios
4. Haz commit

```bash
git commit -m "✨ Nueva funcionalidad"
```

5. Haz push

```bash
git push origin feature/nueva-funcion
```

6. Abre un Pull Request 🚀

---

# 👨‍💻 Autor

<div align="center">

<img src="https://github.com/isairey.png" width="120" style="border-radius:50%" />

## Isai Reyes

Desarrollador Full Stack apasionado por aplicaciones móviles, sistemas multimedia y tecnologías cloud.

</div>

---

# 🌟 Apoya el Proyecto

Si te gusta este proyecto:

⭐ Dale una estrella al repositorio  
🍴 Haz Fork del proyecto  
📢 Compártelo con otros desarrolladores

---

# 📜 Licencia

Este proyecto está bajo la licencia **MIT**.

---

<div align="center">

### 🎶 Firebase Music Streaming — Música en tiempo real desde la nube.

</div>
