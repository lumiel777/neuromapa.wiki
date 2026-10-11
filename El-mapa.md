# El mapa

Se abre con `/neuromapa:abrir`. La tecla `?` muestra esta misma ayuda adentro del mapa.

## Qué ves

| Qué | Qué es |
|---|---|
| **Neurona** | Cada punto es una nota. Con un clic la abrís. |
| **Conexión** | Dos notas unidas. Cada tipo tiene su trazo: una nota que enlaza a otra o la nombra, un índice (`MEMORY.md`) que la lista, dos notas que nombran los mismos archivos, dos que parecen hablar de lo mismo sin nombrarse, y más; la ayuda (`?`) los muestra todos. |
| **Aprendida** | Dos notas que se usan juntas en el trabajo real. Si ya estaban conectadas, esa conexión se engrosa, con cuentitas de luz, y los pulsos corren más rápido por ella. Lo que no se repite se olvida. |
| **Lóbulo** | Cada zona junta las notas de uno o más grupos (por ejemplo, la memoria de un proyecto). Su rótulo cuenta los toques de la última media hora. |
| **Luz** | Donde Claude lee o edita ahora mismo. |
| **Brasa** | Lo que tocó en los últimos minutos; se apaga despacio. |
| **En la cabeza** | Un aro quieto del color del chat: lo que ese chat leyó y todavía tiene cargado. |
| **Penumbra** | Lo que nadie toca, con el modo en vivo. |
| **Sueño** | Si nadie lo usa por dos minutos, se duerme y «sueña» con recorridos reales de los chats. |

Además:

- **El panel «Ahora»** cuenta lo que hace cada chat, con un color por tipo de cosa (leer, editar, buscar, lanzar un
  agente...).
- **El río del tiempo**, abajo, muestra los últimos 10 minutos: una línea por chat, con lo que hizo, cuándo le
  escribiste, los agentes que lanzó y si está esperando tu OK.
- **Por qué eligió cada nota.** Cuando el contexto automático le pasa notas a Claude, cada rayo sale de un color según
  el motivo: tus palabras, un índice que la nombra o lo aprendido.
- **«Lo que aprendió»** muestra qué está uniendo mientras Claude trabaja.
- **«Grupos / Proyectos»**, arriba del mapa, elige con qué se pinta cada nota: el color de su grupo o el del proyecto
  al que pertenece. La lista «Proyectos», a la izquierda, los prende y apaga, y la ficha de cada nota dice de cuál es.
  Aparece cuando hay más de un proyecto.

## Moverse

- **Arrastrar el fondo** gira el cerebro: a los costados lo da vuelta, y hacia arriba o abajo lo inclina.
- **Shift + arrastrar**, o arrastrar con el botón derecho, lo mueve.
- **La rueda** acerca y aleja.
- **Doble clic en el fondo** lo pone de frente.
- **El botón de la cámara**, abajo: con «Seguir», si Claude está trabajando y no tocaste el cerebro por 15 segundos,
  gira solo para mostrarte la zona donde trabaja.

## Atajos

| Tecla | Qué hace |
|---|---|
| `?` | Abre y cierra la ayuda |
| `/` | Busca una nota (`Enter` va al primer resultado) |
| `C` | Modo cine: solo el cerebro, en pantalla completa y con subtítulos grandes |
| `A` | Modo anónimo: notas, chats, archivos y agentes con nombres genéricos |
| `P` | Baja una foto del cerebro (PNG) |
| `G` | Graba 30 segundos de video; otra `G` lo corta antes |
| `Esc` | Cierra lo que esté abierto y sale del modo cine |

## Mostrarlo sin enseñar tus notas

- Usá **`A` y `C` juntos**: el modo cine solo no esconde los nombres.
- O bajá la copia del botón **«Sin notas»**: las mismas neuronas y conexiones, con nombres genéricos, sin textos ni
  rutas.
- **Nunca compartas `cerebro.html`**: lleva adentro el texto de todas tus notas, aun en modo anónimo.

## Si va lento

El cerebro se dibuja con la placa de video (WebGL). En una computadora sin placa usa bastante más procesador. Cerrá la
pestaña cuando no lo mires: el mapa se apaga solo a los 10 minutos.
