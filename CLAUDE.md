# Notas para Claude

## Vídeo y animación (skills en `.claude/skills/`)

- **Remotion** (`remotion-*`): vídeo con React. Crear proyecto: `npx create-video@latest --yes --hello-world <dir>`.
- **HyperFrames** (`hyperframes*`, `slideshow`, `media-use`, `style-sampling`, `reverse-any-video`, `remotion-to-hyperframes`): HTML → MP4. `npx hyperframes init <dir> --non-interactive`.
- **Lemo-Opuscar** (`lemo-opuscar`): películas en 66 estilos; la skill clona la librería en `~/lemo-opuscar`.
- **Claude Animation Base** (`claude-animation-base`): dibujos animados pintados a mano (p5.brush); clona el kit en `~/ClaudeAnimationBase`.
- **Paper Shaders** (`paper-shaders`): fondos animados WebGL (`@paper-design/shaders-react`).

Los proyectos de vídeo NO van dentro de este repo: créalos fuera (o en una carpeta ignorada) y entrega solo el MP4.

### En sesiones cloud (contenedor sin GPU, red restringida)

- Remotion no puede descargar su Chrome (remotion.media bloqueado): renderiza con
  `npx remotion render <Comp> out/x.mp4 --browser-executable=/opt/pw-browsers/chromium`
  (o `Config.setBrowserExecutable('/opt/pw-browsers/chromium')` en `remotion.config.ts`).
- HyperFrames y Animation Base renderizan con GL por software: funciona, pero es lento con shaders/acuarelas.
