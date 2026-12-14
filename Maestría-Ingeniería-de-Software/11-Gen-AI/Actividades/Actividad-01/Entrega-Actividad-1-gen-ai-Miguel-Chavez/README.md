# Actividad 1. Editor Markdown

## Probar la demo

Abre el [editor Markdown en Railway](https://editor-markdown-production.up.railway.app/) e introduce estos datos en el cuadro de acceso del navegador.

- Usuario: `demo`
- Contraseña: `unir2026mc`

Para una prueba rápida, crea una nota con un título de ejemplo, escribe un encabezado y una lista en Markdown y revisa la vista previa. Guarda dos versiones, abre el historial y exporta la nota en HTML. La biblioteca de la demo es compartida. Usa datos ficticios.

## Ejecutar la versión del informe en local

El [repositorio es público](https://github.com/toonchavez8/unir-gen-ai-actividad). En Windows, con Git, Node.js 24.22.3 y npm 11.19.1, ejecuta estos comandos en PowerShell. El commit indicado corresponde a la versión local documentada en el informe.

```powershell
git clone https://github.com/toonchavez8/unir-gen-ai-actividad.git
Set-Location -LiteralPath '.\unir-gen-ai-actividad'
git switch --detach 401d3bcefca8d6dffe00152a9ea3607b103567dc
npm ci
npx drizzle-kit migrate
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) o la dirección que indique la terminal. En este modo local, el editor arranca sin las credenciales de Railway.