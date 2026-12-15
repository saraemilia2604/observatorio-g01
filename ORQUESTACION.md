# Orquestación · G01 · El bolsillo del ecuatoriano

## Qué se ejecuta

Workflow **Orquestador diario G01 - JC** (`.github/workflows/orquestador_diario.yml`).

## Cuándo se ejecuta

- **Horario programado:** `0 12 * * 1-5`. Son las **12:00 UTC**, que equivalen a las **07:00 en Quito** (UTC−5), de lunes a viernes.
- **A mano:** pestaña Actions → Run workflow.

## Por qué a esa hora

Para que el gerente comercial tenga el dato actualizado antes de empezar su jornada. Así, si hubo cambios durante la madrugada, se detectan a tiempo.

## Qué pasa en cada corrida

1. Descarga el código del repo.
2. Prepara Python 3.12 e instala las librerías.
3. Ejecuta `robot_banco_mundial.py`: trae los datos, los revisa, los guarda y genera el informe PDF.
4. Guarda el PDF como archivo descargable de la corrida.
5. Sube al repo `data/`, `logs/` y `reports/`.
6. Si la corrida falla, abre un Issue de alerta o comenta en el que ya esté abierto. Si la siguiente corrida sale bien, cierra la alerta.

## Plan B

Si la fuente no responde o los datos no pasan las reglas de calidad, no se guarda nada nuevo. Se conservan los datos y el informe de la última corrida buena, y se abre una alerta para el equipo.

## Qué se guarda cada día

- `data/indicadores_g01.csv`: los datos.
- `reports/informe_g01.pdf`: el informe para el gerente.
- `logs/bitacora_g01.jsonl`: registro de cada evento.
- `logs/salud_g01.csv`: semáforo de cada corrida.
