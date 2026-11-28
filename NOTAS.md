# Notas — SCLF-Meta-Workspace

## Estado actual

Repo público de documentación (hub del ecosistema SCLF), sin código ejecutable.
Contiene READMEs multilingües (euskera, español, inglés), una página estática
`index.html` con los enlaces a los módulos, y guías de onboarding en `docs/`.
Último cambio de contenido: 2026-11-28 (`de3d69b`, merge del PR #6, limpieza de
`index.html`). La web se despliega en GitHub Pages con cada push a `main`; el
despliegue de ese merge terminó correctamente.

## Pendiente

- **Contenido retirado de `index.html`, a reponer cuando exista**: vídeo de
  presentación (YouTube), visor 3D del prototipo (falta el modelo `.glb`), enlace
  al curso de Moodle y enlace de descarga de planos. Los estilos CSS del vídeo y
  del visor siguen en la página para facilitar la vuelta.
- **Lista de módulos duplicada a mano** en los cuatro READMEs y en `index.html`.
  Valorar una única fuente desde la que generar el resto.
- **Diferencia entre la web y los READMEs**: `index.html` enlaza
  `sclf-mechanical-design` y los READMEs no. Decidir cuál es la lista correcta.
  (Que `sclf-quality` y `sclf-templates` estén solo en los READMEs es
  intencionado, ver bitácora.)
- **Comprobación automática de enlaces rotos** en las pull requests: no existe.
- **Insignias de la cabecera** (`img.shields.io`): no se pudieron comprobar en la
  sesión del 2026-11-28; revisar en la web publicada.

## Bitácora

### 2026-11-28

- Creados CLAUDE.md y NOTAS.md a partir del contenido del repo (PR #5).
- Limpieza de `index.html` (PR #6):
  - Retirados el vídeo y el visor 3D, que no tenían contenido, y el script de
    `model-viewer`.
  - Retirados los enlaces de relleno de Moodle (dos) y de descarga de planos.
  - Corregido el texto que hablaba de Git Submodules y la sección de
    configuración, que usaba `git clone --recursive`: ahora indican que cada
    módulo se clona desde su propio repositorio.
  - Corregido el enlace del Gripper a `sclf-gripper`.
- Decisión: mejor no mostrar un bloque que mostrarlo vacío o con un enlace roto;
  se reponen cuando haya contenido real.
- Retirada de `index.html` la caja «Kalitatea» (enlaces a `sclf-quality` y
  `sclf-templates`). Decisión: se quita solo de la web; los READMEs mantienen
  la sección de estándares.
