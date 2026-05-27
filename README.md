# 📻 NEXUS RADIO

Página de radio online en vivo con miles de emisoras de todo el mundo. Construida con HTML, CSS y JavaScript puro — sin dependencias, lista para subir a GitHub y desplegar en Vercel.

---

## 🚀 Deploy en Vercel (desde GitHub)

1. **Sube este repositorio a GitHub**
   ```bash
   git init
   git add .
   git commit -m "feat: nexus radio app"
   git remote add origin https://github.com/TU_USUARIO/nexus-radio.git
   git push -u origin main
   ```

2. **Conecta con Vercel**
   - Ve a [vercel.com](https://vercel.com) → **Add New Project**
   - Importa tu repositorio de GitHub
   - Framework Preset: **Other**
   - Root Directory: `/` (raíz)
   - Haz clic en **Deploy**

3. ✅ **Listo** — Vercel detecta automáticamente el `index.html` y lo sirve como sitio estático.

---

## 🛠 Tecnologías

| Tecnología | Uso |
|---|---|
| HTML5 + CSS3 | Interfaz y estilos |
| JavaScript Vanilla | Lógica de la app |
| [Radio Browser API](https://www.radio-browser.info) | Base de datos de +50.000 emisoras (gratuita, sin API key) |
| Google Fonts (Syne + Space Mono) | Tipografía |

---

## ✨ Características

- 🌍 +50.000 emisoras de todo el mundo
- 🔍 Búsqueda por nombre, país y género musical
- 🎨 Diseño profesional negro y verde neón
- 📱 Responsive — funciona en móvil y desktop
- ♻️ Redundancia de API con 4 mirrors automáticos
- 🕐 Historial de emisoras reproducidas recientemente
- 🔊 Control de volumen integrado
- ⚡ Sin frameworks, sin dependencias — carga instantánea

---

## 📂 Estructura

```
nexus-radio/
└── index.html   ← Todo en un solo archivo (HTML + CSS + JS)
```

---

## 🔧 Personalización

Edita directamente el `index.html`:

- **Colores** → Variables CSS al inicio: `--neon`, `--bg`, `--text`
- **País por defecto** → Al final del JS: `document.getElementById('sel-country').value = 'CL'`
- **Límite de resultados** → Parámetro `limit` en la función `buscar()`

---

## 📡 API utilizada

[Radio Browser](https://www.radio-browser.info) es una base de datos comunitaria y gratuita de emisoras de radio. No requiere API key. Los mirrors utilizados son:

- `all.api.radio-browser.info` (balanceo automático)
- `de1.api.radio-browser.info`
- `nl1.api.radio-browser.info`
- `at1.api.radio-browser.info`

---

## 📄 Licencia

MIT — Libre para uso personal y comercial.
