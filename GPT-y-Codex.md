# Neuromapa con GPT (Codex)

*[English version](GPT-and-Codex-English)*

Neuromapa nació para Claude Code, pero tu memoria también le sirve a **Codex**, el agente de programación de OpenAI
que usa los modelos GPT. Con dos piezas, Codex trabaja con las mismas notas que Claude:

- **El conector:** Codex puede consultar tus notas cuando lo necesita (`sobre`, `buscar`, `leer_nota`), en solo
  lectura.
- **La pista:** con un hook, en cada pedido le llega sola la nota justa, igual que a Claude con el contexto
  automático.

Se probó con la app de escritorio de Codex en Windows. Codex en la terminal usa la misma carpeta `~/.codex`, pero
con él no se probó.

## Antes de empezar

1. **Neuromapa instalado en Claude Code**, y Claude Code abierto al menos una vez después de instalarlo: así queda
   anotado dónde están tus datos, y la copia del paso 2 los encuentra sola.
2. **Una copia de Neuromapa en una carpeta que no se mueva.** La carpeta del plugin cambia con cada versión, así que
   Codex necesita una propia:

   ```
   git clone https://github.com/lumiel777/neuromapa.git ~/neuromapa
   ```

   En Windows, por ejemplo, `C:\neuromapa`. Cuando actualices Neuromapa, corré `git pull` en esa carpeta. Usa tu
   misma configuración y tus mismas notas: no hay que configurar nada aparte.
3. **Python 3.10 o más** (el mismo que usa el plugin).

## Paso 1: el conector

Sumá esto al final de `~/.codex/config.toml` (en Windows, `%USERPROFILE%\.codex\config.toml`):

```toml
[mcp_servers.neuromapa]
command = "python3"
args = ["/home/<tu usuario>/neuromapa/conector_mcp.py"]
```

En Windows:

```toml
[mcp_servers.neuromapa]
command = "py"
args = ["-3", 'C:\neuromapa\conector_mcp.py']
```

(La ruta va con comillas simples, para que TOML no lea las barras.) Si tus datos están en otra carpeta, sumá
`env = { CEREBRO_CONFIG = "<ruta a tu config.json>" }`.

Reiniciá Codex y probalo: «usá la herramienta sobre de neuromapa: ¿qué sabemos de *un tema de tus notas*?». Codex
llama a `sobre`, lee las notas que le sirven y contesta con ellas. En el mapa, esa charla aparece como «Chat de
Codex».

## Paso 2: la pista en cada pedido

Creá `~/.codex/hooks.json` (en Windows, `%USERPROFILE%\.codex\hooks.json`):

```json
{"hooks": {"UserPromptSubmit": [{"hooks": [{"type": "command",
  "command": "python3 /home/<tu usuario>/neuromapa/hook_servir.py --codex",
  "timeout": 30, "statusMessage": "Neuromapa busca en la memoria"}]}]}}
```

En Windows, `"command": "py -3 C:\\neuromapa\\hook_servir.py --codex"`. Si ya tenés hooks en `config.toml` (una
sección `[hooks]`), sumalo ahí en vez de crear el archivo: Codex avisa si los hay de los dos lados.

La primera vez, **Codex pide aprobar el hook**: aceptalo. Para probarlo, abrí una charla nueva y, **en el mismo
mensaje**, preguntá por un tema de tus notas y si le llegó un texto de Neuromapa. Tiene que ser en el mismo mensaje:
en uno posterior, Codex ya resumió la charla y no lo tiene a mano.

**Ojo con la carpeta:** si tu `config.json` tiene proyectos, la pista llega solo cuando abrís Codex en la carpeta de
uno de ellos (como en Claude Code). Si no tiene, llega en cualquier carpeta.

## Usarlo bien

- **Abrí Codex en la carpeta del proyecto.** Así la pista sabe de qué proyecto le estás hablando y le da sus notas.
- **Preguntá con las palabras de tus notas.** La pista busca por palabras: cuanto más concreto el pedido, mejor la
  nota que trae.
- **Si no la usó, pedíselo:** «buscá en Neuromapa qué decidimos sobre…».
- **No se repite.** En una misma charla, una nota que ya le dio va sin la cita, y si todo lo que encontró ya se lo
  dio, no suma nada (lo recuerda 3 horas). Así no gasta tokens de más.
- **Codex lee, no escribe.** El conector es de solo lectura: la memoria la escribe Claude Code (o vos). Si Codex
  resolvió algo que vale la pena recordar, anotalo en la memoria para que lo sepan los dos.
- **Comprobá que está todo puesto:** `neuromapa chequeo` (desde Claude Code) dice «Codex: el conector y la pista
  están puestos», o cuál de los dos falta.

## Qué le llega a OpenAI

Neuromapa no manda nada por su cuenta. Pero lo que Codex lee (las notas que abre con el conector y la pista de cada
pedido, si sumaste el hook) va a OpenAI, como cualquier archivo que Codex abre. Lo que tiene forma de clave (`sk-…`,
`ghp_…`, una clave privada, un texto largo de letras y números mezclados) sale tapado como `[tapado]`.

En tu computadora, Neuromapa anota solo qué herramienta usó Codex y qué notas devolvió, nunca lo que preguntaste; y,
para no repetir la pista, qué nota y qué renglones le dio en cada charla, nunca el pedido.

## Lo que todavía no hace

- **El mapa en vivo no muestra lo que Codex hace por dentro:** solo sus consultas a Neuromapa, como «Chat de
  Codex».
- **Lo aprendido no cuenta las pistas de Codex** (no ve qué notas lee después).
- Si Codex resume la charla, puede faltarle una pista que ya había recibido.

## ¿Y ChatGPT?

Con la app o la web de ChatGPT no se probó. Lo que sí sirve con cualquier IA es copiar y pegar: desde tu copia de
Neuromapa, en una terminal,

```
sh ~/neuromapa/bin/neuromapa --sobre "el tema"
```

(en Windows, `C:\neuromapa\bin\neuromapa.cmd --sobre "el tema"`) da qué notas leer, las decisiones anotadas y los datos que quedaron viejos. Pegalo en la charla junto con tu
pregunta. Lo que pegues va a OpenAI.

## Si algo no anda

| Pasa | Qué mirar |
|---|---|
| Codex no muestra las herramientas de Neuromapa | La ruta del `config.toml` (en Windows, con comillas simples), que `python3` o `py` existan, y reiniciar Codex |
| No llega la pista | Que hayas aprobado el hook, que Codex esté abierto en la carpeta de un proyecto de tu `config.json` y que el pedido toque un tema de tus notas |
| Encuentra notas que no van | Probá el mismo pedido con `/neuromapa:sobre` en Claude Code: si allá trae lo mismo, la nota necesita mejores palabras (una `description` más clara o `aliases`) |
| Algo más | [Problemas y soluciones](Problemas-y-soluciones), o abrí un [issue](https://github.com/lumiel777/neuromapa/issues) |

El detalle técnico está en
[Cómo funciona, «Codex (opcional)»](https://github.com/lumiel777/neuromapa/blob/main/docs/como-funciona.md#codex-opcional).
