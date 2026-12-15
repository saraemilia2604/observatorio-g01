# Fuentes · Grupo G01 · El bolsillo del ecuatoriano

## Fuente única

**API pública del Banco Mundial** (World Bank Open Data). No requiere clave.

| Indicador | Código | Período | País |
|---|---|---|---|
| Inflación anual (%) | FP.CPI.TOTL.ZG | 2015 a 2025 | Ecuador (ECU) |
| Consumo de los hogares por persona, crecimiento (%) | NE.CON.PRVT.PC.KD.ZG | 2015 a 2025 | Ecuador (ECU) |

## Dirección que consulta el robot

```
https://api.worldbank.org/v2/country/ECU/indicator/{codigo}?format=json&date=2015:2025&per_page=100
```

## Cómo se verificó el dato

- Fecha de verificación: [dd/mm/aaaa]
- Valores comparados a mano contra la fuente original: [cuántos, por ejemplo 4]
- Resultado: [coinciden / hubo diferencias y cuáles]

## Última captura

Cada corrida queda registrada en `logs/bitacora_g01.jsonl` con su fecha y hora UTC.

## Responsable de fuentes

[Nombre y apellido]
