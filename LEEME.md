# Regalos de Reyes: app para el móvil

Es una app web que se instala en el móvil como una app más, con su propio icono.
Tu mujer no necesita cuenta de nada: abre el enlace que le mandes y ya está.
Los datos se guardan en Firebase, el servicio gratuito de base de datos de Google, y los dos veis los cambios al instante.

Tienes que hacer dos cosas, unos 20 minutos en total, mejor desde el ordenador:
1. **Firebase**: crear la base de datos.
2. **GitHub**: publicar la app.

---

## 1. Firebase: la base de datos (10 minutos)

1. Entra en **https://console.firebase.google.com** con tu Gmail.
2. Pulsa **Crear un proyecto** y llámalo `regalos-reyes`. Google Analytics no hace falta: desactívalo. Pulsa **Crear proyecto**.
3. **Activa el acceso anónimo.** En el menú de la izquierda ve a **Compilación → Authentication → Comenzar → Método de inicio de sesión**. Elige **Anónimo**, actívalo y guarda.
4. **Crea la base de datos.** Ve a **Compilación → Firestore Database → Crear base de datos**.
   - Ubicación: `eur3 (Europe)`.
   - Elige **Iniciar en modo de producción** y pulsa **Crear**.
5. **Pon las reglas.** En Firestore, abre la pestaña **Reglas**, borra lo que haya y pega el contenido del archivo `firestore.rules`. Pulsa **Publicar**.
6. **Saca la configuración.**
   - Pulsa el engranaje ⚙ → **Configuración del proyecto**.
   - Abajo, en «Tus apps», pulsa el icono **</>** (Web). Ponle de nombre `Reyes` y pulsa **Registrar app**. No marques Hosting.
   - Copia los valores que salen dentro de `firebaseConfig`: `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId` y `appId`.
   - Pégalos en el archivo **`config.js`**, cada uno entre sus comillas.

   Estos valores no son una contraseña. Google los pensó para que vayan dentro de la app. Lo que protege vuestros datos son las reglas del paso 5 y el enlace secreto de vuestra familia.

## 2. GitHub: publicar la app (10 minutos)

1. Crea una cuenta en **https://github.com** si no tienes.
2. Arriba a la derecha pulsa **+ → New repository**.
   - Nombre: `regalos-reyes`.
   - Marca **Public**, porque GitHub Pages es gratis con repositorios públicos. Tus datos no estarán ahí: van en Firebase.
   - Pulsa **Create repository**.
3. Pulsa **uploading an existing file** y arrastra **todos los archivos de esta carpeta**: `index.html`, `config.js` (ya con tus datos), `manifest.webmanifest`, `sw.js`, `icon-192.png` e `icon-512.png`. Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En «Branch» elige `main` y `/ (root)` y pulsa **Save**.
5. Espera uno o dos minutos. Tu app estará en **`https://TU-USUARIO.github.io/regalos-reyes/`**.

## 3. Empezar a usarla

1. Abre esa dirección en **tu móvil** y pulsa **«Crear nuestra lista»**. Se cargan solos Julia, Lorién, Izarbe, las 5 casas y las 23 ideas.
2. Pulsa **«Compartir»**, arriba a la derecha, y manda el enlace a tu mujer por WhatsApp.
3. Para instalarla en la pantalla de inicio:
   - **iPhone (Safari):** botón Compartir → **«Añadir a pantalla de inicio»**.
   - **Android (Chrome):** pulsa **«Instalar»** en la app, o menú ⋮ → **«Instalar aplicación»**.

**Importante:** solo una persona pulsa «Crear nuestra lista». Si cada uno crea la suya, tendréis dos listas distintas. El resto entra siempre por el enlace de «Compartir». Ese enlace es la llave de vuestra lista: no lo publiquéis en ningún sitio.

## Coste

Gratis. El plan gratuito de Firebase (Spark) y GitHub Pages cubren de sobra el uso de una familia.
