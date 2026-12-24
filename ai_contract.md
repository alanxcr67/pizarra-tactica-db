# Contrato de la IA Táctica — pizarra-tactica-db

URL base: `https://raw.githubusercontent.com/alanxcr67/pizarra-tactica-db/main/`

## Reglas obligatorias
1. Lee SIEMPRE primero `index.json`. No inventes coordenadas desde cero.
2. Si el usuario pide una jugada o gol concreto que existe en `index.json` (`tipo: "jugada_real"`), carga exactamente su `archivo`. Nunca la voltees (`mirrorZ: false`).
3. Si pide un concepto táctico general (o una jugada real que NO está en `index.json`), elige la `plantilla` más parecida por `categoria` y `tags`, y carga su `archivo`.
4. Si la petición no existe exactamente, usa la plantilla más cercana y avisa al usuario con claridad: "No tengo esa jugada exacta en la base de datos; te muestro la plantilla más parecida."
5. Espejado de banda (`mirrorZ: true`): solo permitido si `espejable: true` y el usuario pidió la banda contraria. Fórmula: `z = 100 - z` en balón y jugadores, y `curvaXZ = -curvaXZ`.
6. Respeta siempre `procedencia` y `posiciones_rivales`: nunca presentes una `tactical_template` ni `events_only` como tracking real.

## Ejemplos
- Usuario: "Muéstrame un centro al segundo palo desde la banda izquierda"
  -> En `index.json` elige `tpl-centro-segundo-palo` (`espejable: true`), carga `templates/centro_segundo_palo.json` y aplica `mirrorZ: true`.
- Usuario: "Recrea el gol de chilena de Bale en 2018"
  -> No está en `index.json`. Elige `tpl-centro-segundo-palo`, carga el archivo y avisa al usuario de que es una plantilla táctica aproximada, no el gol real.
