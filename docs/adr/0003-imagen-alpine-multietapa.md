# ADR-0003 · Imagen multietapa sobre Alpine, uid 10001, para ms-confiabilidad

- **Estado:** aceptada · **Fecha:** 2026-12-03 · **Autor:** Carlos Andrés Wilches Guerra (A06)
- **Relacionadas:** ADR-0009 (secretos fuera de la imagen), ADR-0017 (keep-alive de uvicorn)

## Contexto

El Parcial 3 pide que la imagen `mercadoandino/ms-confiabilidad:1.0.0` pese menos de 250 MB, corra
con uid 10001 (nunca root), use la forma exec de `CMD`, tenga `HEALTHCHECK` y no lleve secretos en
ninguna capa. La primera versión, sobre `python:3.13-slim` (Debian), pesaba **329 MB**: la base trae
mucho sistema operativo que el servicio no usa.

## Decisión

Elegí **dos etapas sobre Alpine** (`ghcr.io/astral-sh/uv:0.13.7-python3.13-alpine` para construir y
`python:3.13-alpine3.23` para ejecutar) frente a Debian slim, porque el requisito era bajar de 250 MB
sin perder herramientas de diagnóstico. En la primera etapa `uv sync --frozen --no-dev` arma el
entorno; a la segunda solo pasan `.venv` y `app/`. El manifiesto y el candado se copian antes que el
código para que la capa de dependencias se reutilice.

## Consecuencias

- **Resultado:** 223 MB, `id -u` = 10001, `docker history` sin secretos (verificación 3 de
  `scripts/e2e-k8s.sh`).
- **Costo:** Alpine usa musl en vez de glibc; una dependencia sin rueda `musllinux` obligaría a
  compilar (y a meter un compilador en la etapa 1). **Mitigación:** todas las dependencias actuales
  publican ruedas musllinux (psycopg[binary], cryptography, pydantic-core) y `uv.lock` fija versiones.
- El `HEALTHCHECK` usa Python (`urllib`) y no `curl`: no hay que instalar nada más.

## Alternativas consideradas

| Alternativa | Por qué no |
|---|---|
| `python:3.13-slim` (Debian) en una etapa | 329 MB: no cumple el límite |
| Distroless de Python | Trae su propio Python (no 3.13 exacto) y no tiene `sh` para depurar en clase |
| Compilar todo en la imagen final | Deja compiladores y caché de `uv` en una capa: más peso y más superficie de ataque |
