# Frutiger Aero Blogspot Theme

Tema completo estilo **Windows 7 Aero Glass / Frutiger Aero** listo para importar en **Blogger (Blogspot)** en un solo archivo XML, además de los widgets modulares y vista previa local.

## Estructura del repositorio

- `tema_frutiger_blogger.xml` — Tema completo de Blogger (3 columnas + CSS Aero Glass + los 6 gadgets configurados).
- `assets/` — Imágenes y GIFs optimizados con nombres limpios para servir vía CDN (`jsDelivr`) desde GitHub.
- `01_tema_base_aero.css` a `07_redes_sociales.html` — Versión separada de cada bloque (por si deseas editarlos o usarlos individualmente).
- `preview_local.html` — Vista previa local a 3 columnas.

## Cómo subir a GitHub e importar en Blogger

1. **Sube este repositorio como público a GitHub** con el nombre `frutiger-aero-blogspot` en tu cuenta `tempMufld28`:
   ```bash
   gh repo create frutiger-aero-blogspot --public --source=. --remote=origin --push
   ```
   *(Las URLs de `tema_frutiger_blogger.xml` ya apuntan automáticamente a `https://cdn.jsdelivr.net/gh/tempMufld28/frutiger-aero-blogspot@main/assets/...`).*

2. **Importa el tema en Blogger:**
   - Entra a tu panel de **Blogger → Tema**.
   - Haz clic en la flecha junto a **Personalizar** → **Restaurar**.
   - Sube el archivo **`tema_frutiger_blogger.xml`**.
   - *(Opcional)* En **Tema → Configuración para móviles**, selecciona **Escritorio** para que las barras laterales se vean igual en móvil.

3. **Edita tus textos cuando quieras:**
   - **Barra superior (título y descripción):** en **Blogger → Diseño → Cabecera → Editar**.
   - **Perfil, Reproductor, Redes y GIFs:** en **Blogger → Diseño**, haz clic en **Editar** en cada gadget (busca los comentarios `<!-- EDITAR AQUÍ -->`).

## Vista previa local

```bash
python3 -m http.server 8080
```
Abre `http://localhost:8080/preview_local.html` en tu navegador.
