# ClientDoc Agent — proyecto final (Tema 4.4)

Agente con LangChain y LangGraph para el consultorio de ClientDoc Studio: busca y crea pacientes, consulta y amplía su historial, y gestiona citas. **Toda acción que cambia algo espera aprobación humana.** Es una demo local con datos sintéticos.

Documentación de diseño: [`docs/PRD.md`](docs/PRD.md) y [`docs/adr/`](docs/adr/README.md).

## Estado
- [x] PRD y ADRs
- [x] Almacén en memoria y datos semilla
- [x] Política en código y bitácora (probadas sin modelo)
- [ ] Servidor MCP propio
- [ ] Grafo con aprobación (LangGraph)
- [ ] Google Calendar y Gmail
- [ ] Nueve casos con trazas de LangSmith
- [ ] Matriz de riesgos y reporte

## Cómo correrlo en local

1. **Secretos con direnv** (ADR-013). Nunca se suben al repo.
   ```bash
   cp .envrc.example .envrc
   # edita .envrc: ruta absoluta de tu activate, GOOGLE_API_KEY, LANGSMITH_API_KEY
   direnv allow
   ```
2. **Crea el entorno del proyecto y regístralo como kernel** (ADR-015). JupyterLab sigue en `.jupyterLabEnv`; el proyecto tiene su propio entorno para no tocar el otro.
   ```bash
   python3.11 -m venv ~/environments/.proyecto4Env
   source ~/environments/.proyecto4Env/bin/activate
   python -m pip install -U pip
   pip install -r requirements.txt
   pip check
   python -m ipykernel install --user --name proyecto4 --display-name "Python (proyecto 4)"
   deactivate
   ```
   Hazlo en una terminal **fuera** de esta carpeta (o con `direnv deny` temporal), para que direnv no mezcle `.jupyterLabEnv` con el entorno nuevo.
3. **Abre JupyterLab desde una terminal ubicada en esta carpeta**, después de `direnv allow`, y elige el kernel **"Python (proyecto 4)"** en los cuadernos. El kernel hereda las variables del proceso que lo lanzó; si abres JupyterLab desde otro lugar, no verá las llaves. Si programas un cuaderno como cron job, elige también ese kernel.
4. **Pruebas** (no necesitan modelo ni llaves), con el Python del entorno del proyecto:
   ```bash
   ~/environments/.proyecto4Env/bin/python -m pytest
   ```

## Estructura
```
agente/        almacén en memoria, política (decidir, redactar, AUDITORIA)
datos/         semilla sintética y una nota envenenada solo para pruebas
mcp_server/    servidor MCP propio (pendiente)
pruebas/       pruebas de política y almacén
cuadernos/     demo en JupyterLab (pendiente)
evidencia/     trazas y salidas antes/después (revisar que no tengan llaves)
docs/          PRD y ADRs
```

## Límites conocidos
- Los datos viven en memoria: al reiniciar se recarga la semilla (ADR-005).
- Todo dato es sintético; no uses datos reales de pacientes.
