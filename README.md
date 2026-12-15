# Portal Legal Público — RESICO Fácil Mx (`mx.resicofacil.app`)

Esta carpeta (`public/`) es completamente autónoma y contiene **únicamente** los documentos legales públicos, soporte, deslinde gubernamental e iconos de marca necesarios para publicar en **GitHub Pages** y completar el trámite de revisión en **Huawei AppGallery Connect**.

> **Seguridad confirmada:** Esta carpeta **NO** incluye código fuente de la aplicación (`web/js/*`), código nativo Android, archivos de firma (`.jks` / `.keystore`), ni configuraciones privadas (`agconnect-services.json`). Es 100% segura para alojarse en un repositorio **público** de GitHub.

---

## Contenido de la carpeta

- `index.html` — Portal Legal Público, Deslinde SAT/Gobierno, Ficha de Transparencia e índice de documentos.
- `privacy_policy.html` — Aviso de Privacidad Integral (LFPDPPP + Huawei AppGallery / HMS Core IAP).
- `terms_of_service.html` — Términos y Condiciones Generales de Uso (20 cláusulas + suscripciones Huawei IAP).
- `data_deletion.html` — Política y Procedimiento de Eliminación de Datos del Usuario.
- `support.html` — Centro de Soporte Técnico, FAQ, Derechos ARCO y Garantía de 30 días.
- `politicas.html` — Vista Legal Unificada con pestañas (`#privacidad`, `#terminos`, `#eliminacion`, `#contacto`).
- `robots.txt` y `.nojekyll` — Configuración estática para rastreadores y GitHub Pages.
- `icons/` — Iconos y favicons públicos de marca.

---

## Cómo subir únicamente `public/` a GitHub y activar GitHub Pages

1. Crea un repositorio **público** nuevo y vacío en GitHub (por ejemplo `resico-facil-legal`).
2. Abre una terminal **dentro de esta carpeta `public/`** y ejecuta:

```bash
cd public
git init
git add .
git commit -m "Publicar portal legal oficial para Huawei AppGallery"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git push -u origin main
```

3. En GitHub, entra a **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` y carpeta `/ (root)`
   - Haz clic en **Save**.

En 1 a 2 minutos tu sitio quedará publicado en:
`https://TU_USUARIO.github.io/TU_REPOSITORIO/`

---

## Mapeo de URLs para Huawei AppGallery Connect

Sustituye `https://TU_USUARIO.github.io/TU_REPOSITORIO` por la URL real que te asigne GitHub Pages (o tu dominio personalizado):

| Campo en Huawei AppGallery Connect | Archivo recomendado | URL resultante |
| :--- | :--- | :--- |
| **URL de Política de Privacidad** | `privacy_policy.html` (o `politicas.html#privacidad`) | `https://TU_USUARIO.github.io/TU_REPOSITORIO/privacy_policy.html` |
| **URL de Términos / Acuerdo de Usuario** | `terms_of_service.html` | `https://TU_USUARIO.github.io/TU_REPOSITORIO/terms_of_service.html` |
| **URL de Eliminación de Datos del Usuario** | `data_deletion.html` | `https://TU_USUARIO.github.io/TU_REPOSITORIO/data_deletion.html` |
| **URL de Sitio Web / Soporte** | `index.html` o `support.html` | `https://TU_USUARIO.github.io/TU_REPOSITORIO/support.html` |
