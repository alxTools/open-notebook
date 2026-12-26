# open-notebook · ficha de arsenal

> Capa de identidad SnapIt Forge. No reemplaza la documentación upstream ni cambia su licencia.

- Upstream: https://github.com/lfnovo/open-notebook
- Cada operativa: https://github.com/alxTools/open-notebook
- Clasificación: `TypeScript` · Acid Terminal · ◇
- Estado: preparado en fork; pendiente de despliegue explícito.

## Señal

An Open Source implementation of Notebook LM with more flexibility and features

## Arranque

Consulta el README, los requisitos y las instrucciones de ejecución del upstream. Esta adaptación no instala dependencias, no configura secretos y no inicia servicios. En el destino el código se clona en `/opt/github-apps/lfnovo--open-notebook`.

## Flujo Forge

1. Star detectada por el escáner de SnapIt.
2. Fork propio creado o reutilizado (nunca se escribe en upstream).
3. Overlay de identidad versionado en `.snapit/`.
4. Commit y push al fork; la app queda PENDING en el arsenal.
5. Despliegue explícito: clon del fork en VPL8 con HEAD verificado.

Este archivo es informativo: no ejecutes comandos de repositorios no revisados.
