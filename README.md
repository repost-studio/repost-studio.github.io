# Repost Studio — Landing

Sitio estático para GitHub Pages. El CSS y el JavaScript están dentro de `index.html`.

## Estructura de la página

1. **Hero**: "Estudio creativo y estratégico para negocios" + video de presentación del equipo
2. **Cinta de marcas**
3. **Quiénes somos**: con foto del equipo
4. **Qué hacemos**: 6 servicios en acordeón (Creación de contenido · Consultoría y desarrollo de negocios · Estrategia y campañas digitales · Cobertura audiovisual de eventos · Gestión de redes sociales · Diseño y desarrollo web)
5. **Trabajos**: carrusel de reels de distintas marcas
6. **Metodología**: rueda interactiva de 5 etapas
7. **Testimonios**: 3 videos verticales
8. **Contacto**: botón a WhatsApp

## Archivos

```
index.html
favicon.svg
media/
  presentacion.mp4  presentacion.jpg          ← video del equipo y su portada
  equipo.jpg                                  ← foto del equipo
  logos/                                      ← cinta de marcas
    karun.png  elnino.png  jmc.png  orsino.png  carnico.png  repost.png
  reel1.mp4                                   ← Creación de contenido
  servicio-ads.jpg                            ← Campañas
  servicio-eventos.mp4                        ← Eventos
  servicio-redes-1.jpg  servicio-redes-2.jpg  ← Redes
  servicio-web.jpg                            ← Web
  emilio.mp4  taller.mp4  egresados-primaria.mp4  jmc.mp4  carnico.mp4   ← Trabajos
  testimonio-1.mp4  testimonio-2.mp4  testimonio-3.mp4                   ← Testimonios
  testimonio-1.jpg  testimonio-2.jpg  testimonio-3.jpg                   ← portadas
```

Los nombres distinguen mayúsculas y minúsculas.

## Videos

- Formato vertical 9:16, MP4 (H.264).
- La web de GitHub admite hasta 25 MB por archivo; con GitHub Desktop, hasta 100 MB.
- El video de presentación y los testimonios necesitan audio.
- Pedí permiso a cada cliente para usar su contenido.

## Cosas para editar rápido

- **WhatsApp:** buscá `5491125465526` en `index.html` (aparece varias veces).
- **Testimonios:** nombre y marca en cada `<figcaption>` de `#testimonios`.
- **Colores:** variables al inicio del bloque `<style>`.
- **Sumar una marca a la cinta:** copiá un `<li>` en `#ribbonTrack`. Los logos se muestran en blanco, así que necesitan fondo transparente.
- **Sumar un trabajo:** copiá una tarjeta de `#trabajos` y cambiá nombre, tipo y archivo.
- **Quitar Trabajos:** borrá la sección `#trabajos` y su link en el menú.

## Publicar

Settings → Pages → Deploy from a branch → `main` / root.
