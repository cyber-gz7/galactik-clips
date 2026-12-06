# Galactik Clips

Clips listos para las alertas de **Galactik Live**. La app los muestra en **Alertas y croma → Galería** y los descarga con un botón.

## Cómo se publica un pack

Cada pack es un **release** de este repo. Los videos van como archivos adjuntos del release, **nunca como archivos del repo**.

1. Entra a **Releases → Draft a new release**.
2. Pon una etiqueta sin espacios, por ejemplo `navidad-2026` o `memes`.
3. Arrastra los videos y, si quieres, sus miniaturas.
4. Adjunta un archivo `clips.json` como este:

```json
{
  "name": "Navidad 2026",
  "description": "Animaciones navideñas de Galactik.",
  "clips": [
    { "file": "corazon.mp4", "name": "Corazón", "gift": "Rosa", "thumb": "corazon.jpg" }
  ]
}
```

5. Publica el release. La app lo muestra la próxima vez que alguien abra la Galería.

Para sumar un clip a un pack que ya existe, edita su release, adjunta el video y reemplaza el `clips.json` por uno con la línea nueva.

## Reglas

| Qué | Regla |
|-----|-------|
| Nombres de archivo | Letras sin tilde, números, `.`, `_` y `-`; sin espacios; hasta 120 caracteres |
| Videos | `.mp4` o `.webm`, vertical 9:16, ideal 1080×1920, hasta 300 MB |
| Miniaturas | `.jpg`, `.png` o `.webp`, opcionales |
| `name` | El nombre que ve el streamer en la Galería |
| `gift` | Regalo sugerido, opcional |
| `thumb` | Nombre de la miniatura, opcional |

La app solo muestra los clips del `clips.json` que también están adjuntos en el release. Los borradores (*drafts*) no aparecen.

> No renombres videos desde la web del repo: el editor los guarda vacíos.
