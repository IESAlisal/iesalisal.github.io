# 🏫 IES Alisal - Sitio web oficial

[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-active-brightgreen)]()
[![Jekyll](https://img.shields.io/badge/Jekyll-4.2+-blue)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()

**Bienvenido al repositorio del sitio web oficial del IES Alisal** 📚

Sitio web estático generado con [Jekyll](https://jekyllrb.com/) y alojado en [GitHub Pages](https://pages.github.com/).

🌐 **Sitio web**: https://iesalisal.github.io

## Contenido

El sitio incluye información sobre:

- **Instituto**: Ubicación, contacto y descripción del IES Alisal
- **Oferta académica**:
  - ESO (Educación Secundaria Obligatoria)
  - Bachillerato
  - Formación Profesional Básica
  - Ciclos Formativos agrupados por familia profesional:
    - **Administración y Gestión**: Asistencia a la Dirección, Gestión Administrativa
    - **Imagen Personal**: Estética Integral y Bienestar, Estética y Belleza, Peluquería y Estética
    - **Informática y Comunicaciones**: Administración de Sistemas Informáticos en Red, Ciberseguridad en Entornos de las Tecnologías de la Información, Sistemas Microinformáticos y Redes
  - Cursos de Especialización

- **Enlaces útiles**:
  - [Buscador de Centros - IES Alisal](https://www.educantabria.es/centros/buscador-de-centros/39013101-ies-alisal)
  - [Educantabria](https://www.educantabria.es/web/ies-alisal)
  - [GitHub de la organización](https://github.com/IESAlisal)
  - [Programaciones FP](https://profp.iesalisal.es/bienvenida) - Plataforma para elaborar programaciones didácticas y planes de formación
  - [Instagram](https://www.instagram.com/iesalisal/?hl=es)
  - [YouTube](https://www.youtube.com/@iesalisal3585)

## Estructura del proyecto

```
iesalisal.github.io/
├── _config.yml          # Configuración de Jekyll
├── _posts/              # Blog posts (vacío)
├── assets/              # Recursos (imágenes)
├── about.markdown       # Página "Acerca de"
├── index.markdown       # Página principal
└── README.md            # Este archivo
```

## Contacto

📧 **Email**: ies.alisal@educantabria.es

📍 **Ubicación**: Santander, Cantabria

## Desarrollo local

### Requisitos
- Ruby >= 2.7
- Bundler
- Jekyll

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/IESAlisal/iesalisal.github.io.git
cd iesalisal.github.io

# Instalar dependencias
bundle install

# Ejecutar el servidor local
bundle exec jekyll serve
```

El sitio estará disponible en `http://localhost:4000`

## Configuración

La configuración principal se encuentra en `_config.yml`:

- `title`: Título del sitio
- `email`: Email de contacto
- `github_username`: Usuario de GitHub
- `location`: Ubicación del instituto
- `blog_url`: URL del sitio en Educantabria
- `edu_portal`: URL del portal educativo

## Tecnología

- **Generador estático**: [Jekyll](https://jekyllrb.com/)
- **Tema**: [Minima](https://github.com/jekyll/minima)
- **Hosting**: [GitHub Pages](https://pages.github.com/)
- **Plugins**: jekyll-feed

## Licencia

Este proyecto está bajo licencia MIT.

---

**Última actualización**: 27 de diciembre de 2026
