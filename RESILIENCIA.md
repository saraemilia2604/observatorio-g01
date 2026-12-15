# Resiliencia · G01 · El bolsillo del ecuatoriano

## Reglas de calidad

El robot solo guarda datos si cumplen estas reglas (valores tomados de robot_banco_mundial.py):

| Indicador | Mínimo creíble | Máximo creíble |
|---|---|---|
| Inflación anual (%) | -5.0 | 30.0 |
| Consumo de los hogares por persona, crecimiento (%) | -20.0 | 20.0 |

- Mínimo 10 filas por corrida.
- El último dato no puede tener más de 4 años de antigüedad.
- Si llega una tabla vacía, es falla.

## Reintentos

Si el Banco Mundial no responde, el robot reintenta **3 veces**, con esperas de **2, 4 y 8 segundos** (4 intentos en total). Si el Banco Mundial responde pero sin datos, no reintenta, porque reintentar no lo arreglaría.

## Qué significa cada color

- 🟢 **Verde:** todo bien a la primera.
- 🟡 **Amarillo:** funcionó, pero tuvo que reintentar.
- 🔴 **Rojo:** no se guardó nada nuevo. Ocurre si los datos no pasan las reglas o si la fuente no responde después de los 4 intentos.

## Plan B

Cuando la corrida sale roja, se conservan intactos `data/indicadores_g01.csv` y `reports/informe_g01.pdf` de la última corrida buena. Además se abre un Issue llamado 🚨 "El robot G01 falló", que se cierra solo cuando el robot se recupera.

## Quién atiende la alerta

**[Nombre y apellido]**, responsable de la corrida del robot. Revisa `logs/salud_g01.csv` y la corrida en la pestaña Actions.

## Historial de referencia

- 90 corridas registradas: 83 verdes, 5 amarillas y 2 rojas.
- Roja del 5 de noviembre de 2026: simulacro provocado a propósito.
- Roja del 10 de noviembre de 2026: el Banco Mundial no respondió tras 4 intentos. El plan B funcionó.
