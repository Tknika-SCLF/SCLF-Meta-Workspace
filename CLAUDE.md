# SCLF-Meta-Workspace

**Qué es**: repositorio público que actúa como punto de entrada (hub) del ecosistema SCLF (Tknika — Smart Collaborative Learning Factory). No contiene código principal ni submódulos: centraliza enlaces a los módulos, muestra la estructura del proyecto y sirve de acceso único.

## Estructura

- `README.md` / `README.es.md` / `README.eu.md` / `README.en.md`: presentación multilingüe del hub.
- `index.html`: página web estática (GitHub Pages) con los enlaces a los módulos.
- `docs/`: guías de onboarding (`onboarding.md` + variantes `.es/.eu/.en`).
- `assets/`: banners en JPG, PNG y WebP.
- `.agent/rules/`: reglas para agentes (branding, política de ejecución, convenciones git, contexto SCLF).
- `.nojekyll`, `.gitignore`: configuración del repo.

## Cómo ejecutar y probar

No hay comandos de ejecución ni pruebas en el repo.

## Normas

Normas comunes del equipo (ramas, commits, autonomía del agente):
https://github.com/Tknika-SCLF/sclf-infra/blob/main/normas/NORMAS-COMUNES-SCLF.md

Caso de este repo: repo público: los cambios a `main` van siempre por pull request revisada.
Commits en euskera con tipo, por ejemplo `docs: oharrak eguneratu`.

## Reglas para agentes

- No escribir nunca contraseñas, tokens, claves ni identificadores privados en el repo.
- Al terminar una sesión, actualizar `NOTAS.md`: qué se hizo, qué queda, decisiones.
  Con fechas absolutas (AAAA-MM-DD).
- Si `.agent/` u otros archivos de agentes contradicen las normas comunes, mandan las
  normas comunes.

## Archivos pesados

Imágenes de banner de gran tamaño (JPG ~10 MB, PNG ~7 MB, WebP ~3 MB) en `assets/`.
