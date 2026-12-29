<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/portada-oscuro.svg">
  <img src=".github/readme/portada-claro.svg" alt="Turings" width="100%">
</picture>
</p>

Plataforma donde los estudiantes ganan una moneda virtual por participar en clase y la canjean por beneficios académicos.

<p>
<picture>
  <source media="(max-width: 600px)" srcset=".github/readme/tecnologias-movil.svg">
  <img src=".github/readme/tecnologias.svg" alt="React, Firebase, Tailwind CSS">
</picture>
</p>

[Ver la plataforma](https://turings-theta.vercel.app) · [Cómo correrlo](#como-correrlo) · [Reportar un problema](https://github.com/ErickinSegura/Turings/issues)

![Inicio de un estudiante, con sus actividades completadas y sus Turings disponibles](.github/readme/captura.png)

## <img src=".github/readme/icono-monedas.svg" alt="" width="30" align="top"> Qué es

El Turing (τ) es la moneda virtual de un curso. Los estudiantes la ganan al completar actividades y la gastan en beneficios como más tiempo para un proyecto o puntos en una calificación. La plataforma lleva las cuentas por el profesor. La desarrollé como servicio becario en el semestre agosto-diciembre de 2024.

## <img src=".github/readme/icono-estrella.svg" alt="" width="30" align="top"> Qué hace

| <img src=".github/readme/icono-monedas.svg" alt="" width="40"> | Estudiantes | Profesores |
|---|---|---|
| **Ganar** | Registran una actividad al escanear su código QR | Crean actividades y generan su código QR |
| **Gastar** | Canjean sus Turings en la tienda del grupo | Deciden qué se vende y cuánto cuesta |
| **Seguir** | Ven su saldo, su historial y la tabla de puntajes | Crean grupos desde Excel o CSV y revisan el avance de cada estudiante |

## <img src=".github/readme/icono-grupo.svg" alt="" width="30" align="top"> Cómo funciona

Es una aplicación de React sin servidor propio. Firebase se encarga de las cuentas y de los datos, y cada ruta comprueba si quien entra es estudiante o profesor.

<a name="como-correrlo"></a>

## <img src=".github/readme/icono-terminal.svg" alt="" width="30" align="top"> Cómo correrlo

Necesitas Node.js 16 o superior y un proyecto de Firebase con Authentication y Firestore activados.

```bash
git clone https://github.com/ErickinSegura/Turings.git
cd Turings
npm install
```

Crea un archivo `.env` con los datos de tu proyecto de Firebase:

```env
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
```

Y arranca la aplicación:

```bash
npm start
```

Para instalarla en un servidor con Arch, Debian o Ubuntu, usa `install.sh`. Después, `start.sh` la inicia con HTTPS en el puerto 8081 y `stop.sh` la detiene.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pie-oscuro.svg">
  <img src=".github/readme/pie-claro.svg" alt="" width="100%">
</picture>
</p>
