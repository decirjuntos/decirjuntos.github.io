# decirjuntos.github.io

## 1. Actualizar la app en Apps Script
- Reemplazá `Código.gs` por el nuevo (permite mostrar la landing dentro de otra página; el panel admin sigue bloqueado).
- **Implementar → Gestionar implementaciones → ✏️ → Versión: Nueva versión → Implementar.**
- Copiá la URL que termina en `/exec`.

## 2. Pegar la URL
En `index.html`, reemplazá `PEGAR_ACA_LA_URL_QUE_TERMINA_EN_/exec` por tu URL `/exec`.

## 3. Crear el sitio en GitHub (gratis)
1. Creá una cuenta en https://github.com con el usuario **`decirjuntos`**
   (el usuario define la dirección: `<usuario>.github.io`).
2. **New repository** → nombre exacto: **`decirjuntos.github.io`** → Public → Create.
3. **Add file → Upload files** → subí `index.html`, `icono.png` y `preview.jpg` → **Commit changes**.
4. Esperá 1–2 minutos y entrá a **https://decirjuntos.github.io** 🎉

> Si el usuario `decirjuntos` ya existe, elegí otro (ej. `decir-juntos`), nombrá el repositorio igual que el usuario + `.github.io`
> y cambiá `decirjuntos.github.io` en las dos líneas `og:` de `index.html`.

## Notas
- El panel admin se sigue abriendo con el enlace largo de Apps Script (`...exec?page=admin&key=...`).
- WhatsApp guarda la vista previa en caché: si la compartiste antes de subir `preview.jpg`, puede tardar en actualizarse.
- Si cambiás la URL `/exec` (nueva implementación en vez de nueva versión), actualizala en `index.html`.
