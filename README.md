# Sitio web de Picao (GitHub Pages)

Sitio estático con la página de soporte y la política de privacidad que exigen
App Store Connect y Google Play Console. No forma parte de la app.

- `index.html` → URL de soporte
- `privacy/` → URL de la política de privacidad

## Publicar

1. Crea un repo **público** nuevo (p. ej. `felixartiles/picao`) y copia el
   contenido de esta carpeta en su raíz.
2. En el repo: Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
3. URLs resultantes:
   - Soporte: `https://felixartiles.github.io/picao/`
   - Privacidad: `https://felixartiles.github.io/picao/privacy/`

Si cambia cómo la app maneja datos (red, analítica, SDK de terceros), actualiza
`privacy/index.html` y su fecha junto con `app/legal.tsx` y las declaraciones
de las tiendas.
