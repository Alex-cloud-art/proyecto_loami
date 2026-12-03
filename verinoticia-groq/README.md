# Detector de noticias falsas (Práctica 1, versión con la API gratuita de Groq) 

Página web que analiza el texto de una noticia con un modelo de inteligencia artificial
(**Llama 3.3 70B** a través de la **API gratuita de Groq**) y la clasifica como
**posiblemente confiable**, **posiblemente falsa** o **requiere verificación**, con una explicación.

## Archivos

```
verinoticia-groq/
├── index.html        ← la página (Inicio, Análisis, Resultados, Historial, Acerca de)
├── style.css         ← estilos
├── app.js            ← lógica de la página
├── lib/validar.js    ← validación del texto (la usan la página y el servidor)
├── api/analizar.js   ← servidor: llama a Groq con la API key escondida
├── server.js         ← servidor para probar en tu computadora
├── tests/pruebas.js  ← pruebas automáticas
├── PRUEBAS.md        ← pruebas, errores y soluciones (para entregar)
├── .env              ← tu API key (NO lo compartas ni lo subas a GitHub)
└── .env.example      ← plantilla sin key
```

## ¿Por qué hay un servidor?

La API key es como una contraseña. Si la pones en `app.js`, cualquiera que abra la página puede verla (F12)
y gastar tu límite gratuito. Por eso la página llama a `/api/analizar`, y **ese** archivo (que corre en el
servidor) es el único que conoce la key.

```
Navegador (app.js) ──texto──▶ /api/analizar (servidor, tiene la key) ──▶ API de Groq (Llama 3.3)
          ◀──── clasificación + explicación ────
```

## Cómo correrlo en tu computadora

Necesitas **Node.js 18 o superior** (https://nodejs.org, versión LTS). No hay que instalar paquetes.

1. Descomprime el ZIP.
2. Abre una terminal **dentro** de la carpeta `verinoticia-groq`:
   - Windows: abre la carpeta, da clic en la barra de direcciones, escribe `cmd` y da Enter.
   - Mac: clic derecho en la carpeta → *Servicios → Nueva terminal en la carpeta*.
3. Inicia el servidor:
   ```bash
   node server.js
   ```
   Debe decir `VeriNoticia en http://localhost:3000` (sin advertencias de la key).
4. Abre **http://localhost:3000** en el navegador.

El archivo `.env` ya trae tu key. Si algún día creas otra, abre `.env` con el Bloc de notas y reemplázala.

> Abrir `index.html` con doble clic **no funciona**: la página necesita el servidor.

### Pruebas automáticas
```bash
node tests/pruebas.js
```
Simulan la respuesta de la IA (no gastan tu límite).

## Despliegue en Vercel (enlace público gratis)

1. Sube la carpeta a un repositorio de GitHub. El `.gitignore` impide que se suba tu `.env`.
   ```bash
   git init
   git add .
   git commit -m "VeriNoticia - Práctica 1"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/verinoticia.git
   git push -u origin main
   ```
   Antes de hacer `push`, revisa con `git status` que **no** aparezca `.env`.
2. Entra a https://vercel.com, inicia sesión con GitHub y da clic en **Add New → Project**.
3. Importa el repositorio. En *Framework Preset* deja **Other**.
4. Abre **Environment Variables** y agrega:
   - Name: `GROQ_API_KEY`
   - Value: tu key `gsk_…` (la misma que está en tu `.env`)
5. Da clic en **Deploy**. Te dará un enlace como `https://verinoticia.vercel.app`: **ese es el enlace público**.

Si cambias la variable después, ve a *Deployments → Redeploy*.

## Si algo falla

| Mensaje | Solución |
|---|---|
| `⚠ Falta GROQ_API_KEY` al iniciar | Revisa que `.env` esté en la misma carpeta que `server.js` y se llame exactamente `.env`. |
| “La API key no es válida” | Crea otra key en https://console.groq.com/keys y reemplázala en `.env` (y en Vercel). |
| “Demasiadas solicitudes (límite del plan gratis)” | Espera un minuto; el plan gratis limita las solicitudes por minuto y por día. |
| “No se encontró ningún modelo disponible” | El servidor ya intenta cambiar de modelo solo. Si aun así falla, abre https://console.groq.com/docs/models, elige uno de texto y agrega en `.env` la línea `GROQ_MODEL=nombre-del-modelo`. Copia lo que dice la terminal del servidor si necesitas ayuda. |
| `EADDRINUSE` | Ya hay un servidor abierto en otra ventana; ciérrala. |

## Cómo se cumplió cada etapa

| Etapa | Implementación |
|---|---|
| Interfaz HTML/CSS/JS | `index.html`, `style.css`, `app.js`: una sola página con 5 secciones |
| Seleccionar el modelo | Llama 3.3 70B (`llama-3.3-70b-versatile`) en Groq: gratis, muy rápido y bueno en español. Se cambia con `GROQ_MODEL` |
| Integrar mediante API | `api/analizar.js` llama a la API de Groq (compatible con el formato de OpenAI) |
| Procesar el texto | `lib/validar.js`: quita HTML y caracteres invisibles, valida longitud y recorta a 5,000 caracteres |
| Mostrar resultado | Sección *Resultados*: clasificación, confianza, explicación y señales |
| Historial | Últimas 10 consultas en `localStorage` |
| **Medir tiempos** | `performance.now()` mide cada consulta; *Acerca de* muestra promedio, mínimo y máximo |
| **Reducir tiempos** | Groq (hardware especializado, respuestas en menos de 1 s), `max_tokens: 500`, texto recortado a 5,000 caracteres, límite de espera de 25 s |
| **Optimizar archivos** | Sin librerías, sin imágenes y con CSS mínimo; la página completa pesa ~15 KB |
| **Evitar solicitudes innecesarias** | Validación antes de enviar, caché (un texto repetido no se vuelve a enviar) y bloqueo de doble clic |
| Pruebas y depuración | `tests/pruebas.js` (22 pruebas automáticas) y `PRUEBAS.md` |
| Despliegue | Vercel, con la key como variable de entorno |
