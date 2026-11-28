# Comida Navidad · Parroquia San Juan Bautista

Web estática (index.html + config.js) que guarda los datos en Firebase (Firestore) y se actualiza en directo.

## 1. Firebase
1. Consola de Firebase → usa el proyecto de Nochevieja o crea uno nuevo.
2. Si es nuevo: Compilación → Firestore Database → Crear base de datos (ubicación europe-west).
3. Firestore → Reglas → añade el bloque `match /comida/navidad` de `firestore.rules` (sin borrar las reglas que ya tengas) → Publicar.
4. ⚙ Configuración del proyecto → Tus apps → app web (</>) → copia el `firebaseConfig` en `config.js`.

La primera vez que se abra la web, crea el documento `comida/navidad` con los datos actuales.

## 2. GitHub
Sube index.html, config.js y README a un repositorio nuevo (p. ej. `saraos-sanjuan`).

## 3. Netlify
Add new site → Import from GitHub → elige el repo. Build command: vacío. Publish directory: `/`.

## Cómo se comporta
- Se guarda solo al segundo de cada cambio.
- Los cambios de otros aparecen al momento (si estás escribiendo, en cuanto sales del campo).
- Si dos personas guardan a la vez, gana la primera y a la otra le avisa para que repita su cambio.
- Cualquiera con el enlace puede ver y editar.
