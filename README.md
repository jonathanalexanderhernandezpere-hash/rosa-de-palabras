# Rosa de palabras

Una rosa interactiva formada por frases de amor en 26 idiomas. Es un sitio estático, adaptable a móvil y escritorio, sin dependencias externas.

## Controles

- Pulsa o enfoca un pétalo y presiona Enter para descubrir su frase.
- Usa **Descubrir otra frase** para recorrer los idiomas.
- Ajusta la cantidad de pétalos con el control deslizante.
- **Girar la rosa** cambia su orientación.

## Publicar en GitHub Pages

El flujo de trabajo `.github/workflows/pages.yml` publica automáticamente el sitio al actualizar `main`. Para la primera publicación, abre **Settings → Pages**, elige **GitHub Actions** como origen y vuelve a ejecutar el flujo fallido desde **Actions**; después, las actualizaciones de `main` se publican automáticamente. La URL estará disponible en **Settings → Pages**.
