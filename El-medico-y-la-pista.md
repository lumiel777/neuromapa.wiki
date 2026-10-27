# El médico y la pista

Neuromapa hace dos trabajos con tus notas: las **revisa** (el médico) y le **pasa a Claude lo justo** en cada pedido
(la pista). Ninguno de los dos cambia tus notas.

## El médico (`/neuromapa:salud`)

Revisa:

- enlaces a notas que ya no existen y rutas a archivos que se borraron;
- notas que nadie nombra (una carpeta de notas sueltas, como una bóveda de Obsidian, se saca de este aviso con
  `"huerfanas": false` en su fuente), memorias repetidas o que el índice (`MEMORY.md`) no lista, y encabezados
  incompletos;
- memorias que están por pasar lo que Claude lee de una vez (o que ya no entran), y notas de archivo que no lo dicen;
- si tu `MEMORY.md` se pasa de lo que Claude lee al arrancar (las primeras 200 líneas o 25 KB): dice desde qué
  línea Claude ya no lo ve.

Si sumás tus proyectos (ver [Configurar tus proyectos](Configurar-tus-proyectos)), también compara las notas con el
código:

- un `archivo:línea` que se corrió porque cambió el código;
- un commit citado que no existe;
- una nota que dice que algo no anda cuando un commit posterior parece haberlo arreglado;
- y las cifras que anotes en `hechos.json` (por ejemplo, «la API tiene 12 rutas»), el día que dejen de ser
  ciertas.

**Puede equivocarse.** Por eso separa los «avisos» (problemas concretos) de lo que es «para revisar» (sospechas). Si
comprobaste una sospecha y la nota está bien, pedile a Claude que la descarte («descartá ese aviso»): deja de salir y
vuelve solo si ese renglón cambia.

**Para que no abrume**, si una nota tiene varios del mismo tipo (por ejemplo, diecisiete `archivo:línea` corridos),
van en un solo renglón con cuántos son y en qué renglones de la nota, y primero las notas que la pista más usa. Si el
repaso de la noche ya tiene el arreglo listo, ese renglón lo dice, con los números para aplicarlo. Para verlos uno
por uno: `--salud --todo`.

### El repaso de la noche

Una vez por día, con el primer pedido, Neuromapa repasa tus notas en segundo plano y **propone** arreglos: un
`archivo:línea` que se corrió cuando sabe la línea nueva, o una cifra que cambió. No toca nada: avisa una sola vez y
Claude te los muestra («¿qué propone el repaso de la noche?»). Se aplica solo lo que vos apruebes.

Si querés, el repaso también puede preguntarle a Claude si algo ya quedó resuelto en el código y buscar notas que se
contradicen. Viene apagado porque gasta de tu cuenta, con un tope por día que elegís vos (`dormir_con_claude` en el
`config.json`, hasta 20 dólares).

## La pista (el contexto automático)

Cuando está prendido (ver [Primeros pasos](Primeros-pasos#el-contexto-automático)), en cada pedido Neuromapa busca en
tus notas y le pasa a Claude un aviso corto:

- **Para leer primero**: las notas que más tienen que ver, con el tramo justo y la frase que coincide.
- **Decisiones y reglas anotadas** que tocan el pedido.
- **Para comprobar en el código**: hasta 3 archivos que esas notas nombran, para que Claude mire el código de hoy antes
  de responder.

No repite lo que Claude ya tiene cargado (tu `CLAUDE.md`, tu `MEMORY.md`, lo que ese chat ya leyó), y si el pedido no
tiene que ver con tus notas, no agrega nada. Si una nota tiene un dato viejo comprobado, va detrás de las limpias.

**Por qué ayuda:** Claude no tiene que buscar a ciegas lo que ya está anotado. En la última medición, con la pista
contestó mejor (de 6,4 a 7,0 sobre 10) y gastó algo menos. El detalle está en el
[README](https://github.com/lumiel777/neuromapa#lo-que-se-midió).

### Preguntas que responde cada nota

A veces uno pregunta con palabras distintas a las de la nota. Para eso, una nota puede decir qué preguntas responde,
en una línea de su encabezado:

```
---
name: sacar-una-version
description: Pasos para publicar una versión nueva
preguntas: ¿cómo saco una versión? ¿qué tengo que subir antes de publicar?
---
```

La puede escribir Claude cuando guarda la nota; no cuesta nada. También sirven las preguntas de las fichas
(`neuromapa --fichas 2` le pide a Claude una ficha por nota, con un tope de gasto en dólares).

Las preguntas solo ordenan: entre las notas que ya tienen que ver con el pedido, sube la que dice responderlo. No
agregan notas ni hacen que aparezca una pista donde antes no había. Con las notas del autor, todas con sus preguntas, la nota
correcta pasó a aparecer en 124 de 177 preguntas de prueba (antes 118) y a salir primera en 88 (antes 83). Se apaga con `"ordenar_con_preguntas": false` en el
`config.json`.

## Lo que aprende

Como un cerebro: lo que se usa junto se conecta y lo que no se repite se olvida (a la mitad cada 14 días).

- Se fija qué archivos se abren juntos y si las notas que recomendó se leyeron después.
- Con eso suma a la pista el código que se suele abrir con esas notas y la nota que se suele leer junto.
- Arranca sabiendo algo, gracias a las charlas que Claude Code ya tenía guardadas: de ellas saca solo qué archivos se
  usaron juntos, nunca lo que dicen.
- Cada uno aprende en su computadora, de su propio uso. Se apaga con `"aprender": false` en el `config.json`.

## Que nada se pierda

- **El historial**: cada vez que cambia una nota de la memoria, Neuromapa guarda una versión (con git, en su carpeta de
  datos, sin tocar tus notas). Si algo se borró, Claude lo encuentra («¿cuándo se borró lo de...?»). También puede
  decirte qué decía una nota antes y desde cuándo cambió («¿qué decía antes?»), o responder con la memoria como estaba
  un día («¿qué sabíamos de esto el 6/10?»).
- **Las charlas viejas**: lo que se habló y nunca se anotó también se puede buscar («¿qué hablamos sobre...?»). Lee
  solo tus mensajes y los de Claude, no guarda copia y tapa lo que parece una clave antes de mostrarlo.

## Ordenar la memoria

Cuando la memoria crece, Neuromapa ayuda a ordenarla. Todo esto muestra primero lo que haría y escribe recién con tu
OK; antes guarda una copia de cómo estaba.

- **Partir una nota larga** («esta nota está muy larga, partila»): pasa lo viejo a una nota de archivo sin perder un
  renglón, y deja anotado a dónde fue.
- **Cambiarle el nombre a una nota** sin romper los enlaces que la nombran.
- **Partir sola** (apagado de fábrica): con `partir_sola` en el `config.json`, el repaso de cada día parte las memorias
  que están por llenarse y te avisa. También cuida el índice: si una nota tiene sus historias en renglones sueltos de
  `MEMORY.md`, los junta en uno («Nota, historias (archivo): [1](…) …; [2](…) …») sin cambiar lo que dice cada uno. Es
  lo único que escribe sin preguntarte, y lo prendés vos.
- **Lo pendiente** («¿qué tengo pendiente?»): junta lo que tus notas dicen que falta probar, decidir o hacer.
- **Reglas y skills**: propone qué memorias convienen como regla de una carpeta (Claude Code la carga sola al tocar un
  archivo de ahí) y qué «cómo se hace» puede ser una skill. Las escribe solo si lo confirmás.

## Los avisos automáticos

Aunque el contexto automático esté apagado, Neuromapa le avisa a Claude cuando:

- crea una memoria parecida a otra que ya existe;
- dos chats editan el mismo archivo con pocos minutos de diferencia;
- escribe en una nota un enlace a otra que no existe;
- deja en el índice (`MEMORY.md`) un renglón de más de 220 letras para una sola nota: ese archivo se carga entero al
  empezar cada charla, y con renglones largos entran menos notas;
- aparece un problema nuevo en tus notas (una vez por chat).
