# Imagen de los simuladores (A10, Parcial 3). UNA receta para los seis: el argumento SERVICIO
# decide cuál arranca. Ejemplo:
#   docker build --build-arg SERVICIO=ms-pedidos --build-arg PUERTO=8003 -t mercadoandino/ms-pedidos:1.0.0 .
# Mismo patrón que ms-confiabilidad (ADR-0003): multietapa con uv, Alpine, uid 10001, sin secretos.

# ---------- Etapa 1: construir el entorno (se descarta) ----------
FROM ghcr.io/astral-sh/uv:0.13.7-python3.13-alpine AS build
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
WORKDIR /app
# Primero solo las dependencias: esta capa se reutiliza mientras no cambie uv.lock
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-install-project
COPY simulador ./simulador
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev

# ---------- Etapa 2: lo mínimo para ejecutar ----------
FROM python:3.13-alpine3.23 AS runtime
RUN addgroup -g 10001 -S andino \
 && adduser -u 10001 -G andino -S -D -H -s /sbin/nologin andino
WORKDIR /app
COPY --from=build --chown=andino:andino /app /app
# El ARG va al final: las capas pesadas de arriba son IGUALES para los seis simuladores y se
# construyen una sola vez; solo cambia esta capa de metadatos.
ARG SERVICIO=ms-catalogo
ARG PUERTO=8001
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 \
    SIM_SERVICIO=${SERVICIO} SIM_PUERTO=${PUERTO}
USER 10001
EXPOSE ${PUERTO}
# Vitalidad del proceso (nunca de las dependencias)
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import os, urllib.request as r; r.urlopen('http://127.0.0.1:%s/health/live' % os.environ['SIM_PUERTO'], timeout=2)"]
# Forma exec: python es el PID 1 y uvicorn recibe el SIGTERM directo
CMD ["python", "-m", "simulador"]
