# Landing Page Template — Psicóloga / Consultorio

Template production-ready para consultorios. Incluye CMS para que el cliente edite sin tocar código.

---

## Stack

- **Astro 4** — generación estática, carga ultrarrápida
- **Decap CMS** — panel visual en `/admin` para que el cliente edite
- **Netlify** — hosting gratuito con deploy automático desde GitHub
- **CSS Vanilla** — sin dependencias, fácil de mantener

---

## Setup rápido (primera vez)

```bash
npm install
npm run dev
# → http://localhost:4321
```

---

## Estructura de archivos

```
src/
  content/          ← acá el cliente edita (a través del CMS)
    general.json    ← nombre, WhatsApp, email, colores
    hero.json       ← título y subtítulo principal
    sobre.json      ← texto "sobre mí"
    servicios.json  ← tarjetas de servicios
    testimonios.json← testimonios de pacientes

  layouts/
    Layout.astro    ← navbar + footer + WhatsApp flotante

  pages/
    index.astro     ← página principal (ensambla todo)

  styles/
    global.css      ← toda la identidad visual (variables CSS arriba)

public/
  admin/
    config.yml      ← configuración del CMS (qué campos puede editar el cliente)
    index.html      ← panel de administración
```

---

## Deploy en Netlify (paso a paso)

1. Subí el proyecto a GitHub
2. Entrá a netlify.com → "New site from Git"
3. Conectá el repo, Netlify detecta Astro automáticamente
4. En Site Settings → Identity → Enable Identity
5. En Identity → Git Gateway → Enable Git Gateway
6. El cliente accede a `https://tu-sitio.netlify.app/admin` para editar

---

## Personalizar para cada cliente

### Colores (1 minuto)
Abrí `src/styles/global.css` y cambiá las primeras líneas:
```css
--color-primary: #7C9885;     /* color principal */
--color-secondary: #F0EBE3;   /* fondo cálido */
--color-accent: #C4956A;      /* acento */
```

### Contenido inicial
Editá los JSON en `src/content/` con los datos del cliente.
Después el cliente puede cambiarlos solo desde `/admin`.

### Fotos
Poné las fotos en `public/images/` y actualizá las rutas en los JSON.

---

## Formulario de contacto

Actualmente el formulario abre WhatsApp con los datos.

Para recibir emails también:
1. Crear cuenta en [Formspree](https://formspree.io) (gratis hasta 50 envíos/mes)
2. En `src/pages/index.astro`, descomentá la línea de Formspree y reemplazá `TU_ID`

---

## Adaptar a otro rubro

Para un dentista, estudio contable, etc.:
1. Cambiá los colores en `global.css`
2. Actualizá los JSON en `src/content/`
3. Cambiá los servicios en `servicios.json`
4. Actualizá el `config.yml` del CMS si agregás campos nuevos

Todo lo demás (animaciones, botón WhatsApp, formulario) funciona igual.

---

## Precio sugerido

- Setup inicial + diseño: USD 400-600
- Mantenimiento básico (hosting): USD 35/mes
- Mantenimiento activo (cambios incluidos, 2hs/mes): USD 90/mes