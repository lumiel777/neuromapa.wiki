# Problemas y soluciones

Antes que nada, `neuromapa chequeo` (o `bin\neuromapa.cmd chequeo` en Windows) revisa la instalación: Python, la
configuración, si encuentra notas, si los hooks están puestos y anotan, si Claude recibe la pista, el mapa, git, los
permisos y Codex. Dice qué falta y cómo arreglarlo, sin cambiar nada.

### Al abrir Claude Code dice que falta Python

Neuromapa necesita Python 3.10 o más nuevo y, si no lo encuentra, avisa con el enlace y no hace nada más.

- Instalalo desde [python.org](https://www.python.org/downloads/). En Windows, tildá **«Add python.exe to PATH»** en
  la primera pantalla del instalador.
- En Windows, el «python» que ofrece la tienda de Windows no es Python de verdad. Probá `py -3 --version`: si no
  responde, falta instalarlo.
- Después cerrá y volvé a abrir Claude Code.

### Al instalar dice «userConfig options not yet set»

Es normal: son las dos opciones del plugin (el contexto automático y la carpeta de datos), y las dos tienen su valor
de fábrica. Se cambian cuando quieras (ver [Primeros pasos](Primeros-pasos#el-contexto-automático)).

### Instalé o actualicé y no cambió nada

Claude Code carga los plugins al arrancar: cerralo y volvé a abrirlo. Si el mapa estaba abierto, abrilo con
`/neuromapa:abrir --reiniciar`, porque el que seguía prendido tiene la versión de antes.

### El mapa abre pero no se ve lo que hace Claude

- Abrilo con `/neuromapa:abrir`, no abriendo el archivo `cerebro.html` a mano: sin el servidor no hay nada en vivo.
- Fijate que la sesión de Claude Code haya arrancado **después** de instalar el plugin.
- Las charlas del modo Chat de la app de escritorio no se ven, salvo con el conector (ver
  [Preguntas frecuentes](Preguntas-frecuentes)).

### Cambié el `config.json` y el mapa sigue igual

El mapa lee la configuración al arrancar: abrilo con `/neuromapa:abrir --reiniciar`. Cerrar la pestaña no alcanza,
porque sigue prendido 10 minutos.

### Claude no recibe la pista

- El contexto automático viene **apagado**: prendelo con `/plugin configure neuromapa@neuromapa`.
- Si el pedido no tiene que ver con tus notas, a propósito no agrega nada.
- `/neuromapa:sobre tema` muestra lo que encontraría para ese tema.

### El médico marca algo que está bien

El médico puede equivocarse, sobre todo en lo que es «para revisar». Si lo comprobaste, pedile a Claude que descarte
ese aviso: deja de salir y vuelve solo si ese renglón cambia. Los «avisos» no se descartan (son problemas concretos);
si uno está mal, contanos en un issue.

### `/neuromapa:salud` dice que otra cuenta puede escribir en la carpeta

Quien pueda escribir ahí podría cambiar lo que Neuromapa le pasa a Claude. El mismo aviso trae el comando para que la
carpeta quede solo tuya (en Windows, un `icacls`; en Mac y Linux, un `chmod`). Corrélo vos en una terminal.

### Aparece un «hook error» en la charla

Neuromapa está hecho para que un error suyo nunca corte a Claude, pero si aparece uno, contanos en un issue en qué
momento salió. Para ver el error entero, abrí Claude Code con la variable `NEUROMAPA_DEPURAR=1`.

### El mapa va lento o la computadora se calienta

El cerebro se dibuja con la placa de video. En una computadora sin placa usa bastante más procesador. Cerrá la pestaña
cuando no lo mires (el mapa se apaga solo a los 10 minutos); los avisos y la pista siguen andando sin él.

### No está acá

Abrí un [issue](https://github.com/lumiel777/neuromapa/issues) con la plantilla «Algo no anda». Contá tu sistema
(Windows, Mac o Linux), tu versión de Python (`py -3 --version` o `python3 --version`), la de Claude Code
(`claude --version`) y la de Neuromapa (`claude plugin list`). **No pegues el contenido de tus notas ni
`cerebro.html`.**
