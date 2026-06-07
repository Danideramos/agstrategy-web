# Ana Garrido Strategy — Web estática

Proyecto preparado para publicar la web de **Ana Garrido Strategy** en el dominio:

```txt
agstrategy.es
```

## 1. Contenido del paquete

```txt
agstrategy-web/
├── index.html
├── styles.css
├── script.js
├── CNAME
├── legal-notice.html
├── privacy-policy.html
└── assets/
    ├── logo-ag.png
    ├── favicon.png
    ├── hero-section.jpg
    ├── positioning-bridge.png
    ├── what-i-do-image.jpg
    ├── ana-garrido.png
    ├── ana-garrido-original.jpg
    └── reference-design.jpg
```

La web está hecha en HTML, CSS y JavaScript puro. No necesita servidor, base de datos, framework ni instalación de dependencias.

## 2. Puntos pendientes antes de publicar

### Email de contacto

Ahora mismo todos los botones **Let’s Talk / Contact** apuntan a:

```txt
contact@agstrategy.es
```

Si el correo final es otro, cambiarlo en:

- `index.html`
- `legal-notice.html`
- `privacy-policy.html`

Buscar:

```txt
contact@agstrategy.es
```

Y sustituir por el email definitivo.

### Textos legales

Los archivos `legal-notice.html` y `privacy-policy.html` están preparados como estructura inicial, pero contienen avisos de campos pendientes. Antes de publicar deberían completarse con:

- Titular legal de la actividad.
- NIF/CIF si aplica.
- Dirección profesional o domicilio legal aplicable.
- Email definitivo de contacto.
- Condiciones específicas de tratamiento de datos si se añade formulario, analítica o herramientas externas.

La versión actual no incorpora formulario, analítica ni cookies de seguimiento.

## 3. Publicación en GitHub Pages

### Paso 1 — Crear repositorio

Crear un repositorio en GitHub, por ejemplo:

```txt
agstrategy-web
```

Subir todos los archivos de esta carpeta al repositorio.

### Paso 2 — Activar GitHub Pages

En GitHub:

```txt
Repository → Settings → Pages
```

Configurar:

```txt
Source: Deploy from a branch
Branch: main
Folder: /root
```

Guardar.

### Paso 3 — Dominio personalizado

El archivo `CNAME` ya está incluido y contiene:

```txt
agstrategy.es
```

Si se prefiere usar `www.agstrategy.es` como dominio principal, cambiar el contenido del archivo `CNAME` por:

```txt
www.agstrategy.es
```

Y revisar también el `canonical` de `index.html`.

## 4. Configuración DNS recomendada

En el proveedor DNS, configurar el dominio raíz `agstrategy.es` con registros A hacia GitHub Pages:

```txt
Tipo: A
Nombre: @
Valor: 185.199.108.153

Tipo: A
Nombre: @
Valor: 185.199.109.153

Tipo: A
Nombre: @
Valor: 185.199.110.153

Tipo: A
Nombre: @
Valor: 185.199.111.153
```

Para el subdominio `www`:

```txt
Tipo: CNAME
Nombre: www
Valor: USUARIO-O-ORGANIZACION.github.io
```

Sustituir `USUARIO-O-ORGANIZACION` por el usuario u organización real de GitHub.

Importante: el CNAME de `www` debe apuntar al dominio base de GitHub Pages, por ejemplo `usuario.github.io`, no al repositorio completo.

## 5. HTTPS

Cuando GitHub detecte correctamente el dominio, activar:

```txt
Settings → Pages → Enforce HTTPS
```

Puede tardar un tiempo en estar disponible después de cambiar DNS.

## 6. Estructura editable

Las secciones principales del `index.html` son:

- Header / navegación
- Hero
- Positioning
- Experience
- Selected Impact
- Approach
- What I Do
- How I Work
- Who I Work With
- About
- CTA final
- Footer

Los estilos visuales se controlan desde `styles.css` mediante variables CSS al inicio del archivo:

```css
:root {
  --ink: #071a36;
  --gold: #ae7d25;
  --paper: #fbf8f1;
}
```

## 7. Prueba local rápida

Abrir directamente `index.html` en el navegador.

También se puede probar con servidor local:

```bash
python -m http.server 8000
```

Y abrir:

```txt
http://localhost:8000
```
