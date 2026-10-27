# Neuromapa y Obsidian

*[English version](Obsidian-English)*

No compiten: la diferencia es **quién los usa**. Obsidian es un cuaderno para que vos escribas y leas tus notas.
Neuromapa trabaja con la memoria de Claude mientras Claude trabaja: muestra qué nota lee cada chat, avisa cuando una
nota quedó vieja y, si prendés el contexto automático, le acerca a Claude la nota justa en cada pedido.

Hay dos maneras de usarlos juntos, y se pueden combinar:

| Si querés… | Usá |
|---|---|
| Leer y editar a mano la memoria que escribe Claude | [La memoria de Claude en Obsidian](#1-la-memoria-de-claude-en-obsidian) |
| Que Claude use las notas que ya tenés en Obsidian | [Tu bóveda dentro de Neuromapa](#2-tu-bóveda-dentro-de-neuromapa) |

## 1. La memoria de Claude en Obsidian

La memoria de Claude Code ya es lo que Obsidian sabe abrir: archivos Markdown con un encabezado y `[[enlaces]]`
entre notas.

1. Buscá la carpeta de la memoria de tu proyecto: `~/.claude/projects/<proyecto>/memory/` (en Windows,
   `C:\Users\<tu usuario>\.claude\projects\<proyecto>\memory\`). Adentro están `MEMORY.md` y una nota por tema.
2. En Obsidian, elegí «Abrir carpeta como bóveda» («Open folder as vault») y marcá esa carpeta. En Mac, las carpetas
   que empiezan con punto no se ven en el selector: con Cmd + Mayús + punto aparecen.
3. Listo. Los `[[enlaces]]` andan porque Claude Code le pone a cada nota el mismo nombre que a su archivo, y
   `MEMORY.md` se ve como una nota índice.

Desde ese momento:

- **En el mapa de Neuromapa**, el panel de cada nota de esa carpeta tiene un botón **Abrir en Obsidian**, al lado de
  «Copiar». La primera vez, el navegador pregunta si querés abrir Obsidian.
- **En Obsidian**, lo que escribe Claude aparece solo: se pone al día cuando otro programa toca un archivo de la
  bóveda.

### Reglas para no romper nada

- **No muevas notas a subcarpetas.** Claude Code y Neuromapa leen la carpeta de la memoria sin subcarpetas: una nota
  que metas en una carpeta deja de verse en el mapa y en la búsqueda, y Claude no la encuentra.
- **No muevas la memoria adentro de otra bóveda.** Claude Code la busca siempre en `~/.claude/projects/…`. Si querés
  tus notas y las de Claude en el mismo lugar, sumá tu bóveda a Neuromapa (la manera 2).
- **Al cambiarle el nombre a una nota,** Obsidian puede arreglar solo los enlaces de las otras notas y los de
  `MEMORY.md` (opción «Automatically update internal links»). Lo que no cambia es el `name:` del encabezado, que
  tiene que ser igual al nombre del archivo: cambialo a mano. Si te olvidás, el médico te lo marca.
- **El encabezado, en modo fuente.** Las notas de Claude Code llevan el tipo adentro de `metadata:`, y el panel de
  propiedades de Obsidian no maneja propiedades anidadas. Para verlo y tocarlo, usá el modo fuente («Source mode»).
- **Una nota que escribas vos** necesita lo mismo que las de Claude para que Claude la encuentre: el encabezado y un
  renglón en `MEMORY.md` que diga cuándo abrirla. Por ejemplo:

  ```yaml
  ---
  name: riego-programador
  description: Cómo decide el programador de riego: cuatro zonas, humedad mínima y tope de minutos
  metadata:
    node_type: memory
    type: project
  ---
  ```

  y en `MEMORY.md`: `- [Programador de riego](riego-programador.md) — cuándo riega y qué sensores mira`. Si falta
  algo, `/neuromapa:salud` lo avisa.
- **De a uno por nota.** Si editás una nota a mano mientras un chat la está cambiando, uno puede pisar al otro. Si
  pasa, Neuromapa guarda las versiones: pedile a Claude que busque el renglón perdido con `neuromapa --historial
  "texto"` (hace falta git).
- **La carpeta `.obsidian` no molesta.** Obsidian guarda ahí sus opciones; Neuromapa la saltea.
- **Lo que suba Obsidian ya no es local.** Neuromapa no manda tus notas a ningún lado. Si prendés Obsidian Sync,
  Obsidian Publish o un plugin de la comunidad sobre esa bóveda, tu memoria sale de tu computadora por ese camino.

## 2. Tu bóveda dentro de Neuromapa

Si ya tenés tus notas en Obsidian, pueden entrar al mapa como una fuente más. Claude las encuentra con la búsqueda y,
si querés, le llegan solas en la pista de cada pedido. Neuromapa nunca cambia las notas de tu bóveda por su cuenta.

### Paso a paso

1. **Encontrá tu `config.json`.** Pedile a Claude que corra `neuromapa chequeo`: el renglón «Configuración» dice
   cuál usa. Si dice «la de fábrica», todavía no tenés uno: crealo en la carpeta de datos que nombra ese mismo
   renglón.
2. **Sumá las fuentes.** Al escribir `fuentes` dejan de usarse las de fábrica, así que hay que listar también la
   memoria de Claude Code:

   ```json
   {
     "fuentes": [
       {"id": "memoria", "nombre": "Memoria", "color": "#E64980", "memoria": true, "foco": true,
        "raices": ["~/.claude/projects/<proyecto>/memory"]},
       {"id": "boveda", "nombre": "Mi bóveda", "color": "#228BE6", "foco": true, "huerfanas": false,
        "raices": [{"ruta": "~/Documentos/Mi bóveda", "recursivo": true}]}
     ]
   }
   ```

3. **Reiniciá el mapa** con `/neuromapa:abrir --reiniciar`: el mapa lee la configuración al arrancar (la consola y
   los hooks la leen cada vez).
4. **Comprobalo.** `neuromapa chequeo` cuenta las notas de cada fuente; en el mapa aparece «Mi bóveda» entre los
   grupos y, si tus notas tienen etiquetas, un filtro «Etiquetas».

### Las opciones de la fuente

| Opción | Qué hace | Cuándo usarla |
|---|---|---|
| `"recursivo": true` (en la raíz) | Lee también las subcarpetas | Casi siempre, en una bóveda |
| `"foco": true` | Sus notas entran en la pista de cada pedido y en la búsqueda `sobre` | Si querés que Claude las use sin pedírselo. Sin `foco`, solo se buscan con `--sobre "tema" --todo` |
| `"peso_busqueda": 0.7` | Sus notas pesan menos que las de la memoria | Si la bóveda es grande y les gana el lugar a las notas de Claude |
| `"huerfanas": false` | Sus notas no dan el aviso «nadie la nombra» | En una bóveda con diarios y notas sueltas |
| `"registro": true` | No marca sus enlaces rotos | En diarios o actas, que nombran cosas que ya cambiaron |
| `"historico": true` | No les revisa rutas, enlaces ni citas al código | En una carpeta de archivo, vieja a propósito |

Se pueden poner varias fuentes de la misma bóveda, una por carpeta (por ejemplo, `Proyectos` con `foco` y `Diario`
con `registro`). [Cómo funciona](https://github.com/lumiel777/neuromapa/blob/main/docs/como-funciona.md#configjson)
explica cada campo.

### Qué entiende de tu bóveda

- **Los `[[enlaces]]` en las tres formas de Obsidian:** el nombre solo (`[[Nota]]`), la ruta desde la raíz
  (`[[Carpeta/Nota]]`) y la relativa (`[[../Carpeta/Nota]]`). También con alias (`[[Nota|texto]]`), a un título
  (`[[Nota#Título]]`), a un bloque (`[[Nota#^id]]`), incrustados (`![[Nota]]`) y en las propiedades.
- **Los enlaces de Markdown** (`[texto](Nota.md)`, si apagaste «Usar [[Wikilinks]]»), con o sin `.md` y con los
  espacios codificados.
- **Si un enlace sirve para dos notas,** gana la de la raíz, como en Obsidian; si no se puede decidir, sale en Salud,
  en «Menciones ambiguas», y no como roto.
- **Los alias y las etiquetas.** Los `aliases:` sirven para encontrar la nota con otras palabras. Las etiquetas
  (`tags:` y los `#tema` del texto) también ayudan a encontrarla, se ven en su panel y arman el filtro «Etiquetas».
- **Lo que no entra:** las carpetas con punto (`.obsidian`, la papelera `.trash`, las versiones de Syncthing), lo que
  excluiste en «Settings → Files and links → Excluded files», tu carpeta de plantillas (la del plugin de plantillas y
  la de Templater) y los dibujos de Excalidraw. Un enlace a algo que quedó afuera no sale como roto.
- **Los adjuntos** (`![[foto.png]]`, un PDF, un `.canvas`) no cuentan como enlaces rotos.
- **Las copias de conflicto** de Obsidian Sync, Dropbox o Syncthing: el médico las avisa y dice cuál es la buena.

Lo que todavía no hace: las etiquetas no unen notas en el mapa (son un filtro), los `.canvas` no se leen y un alias
no sirve como destino de un enlace (`[[Nota|alias]]` sí).

## Integrarlo bien

- **A Claude, solo lo que le sirve.** Poné `foco` en las carpetas con decisiones, proyectos y referencias, y no en
  los diarios ni en el archivo: así la pista trae lo justo y no gasta de más.
- **Nombres que no se repitan.** Dos notas que se llaman igual en carpetas distintas obligan a escribir la carpeta
  en el enlace. Mirá de vez en cuando «Menciones ambiguas» en Salud: un enlace así puede estar llevándote a la nota
  vieja (Obsidian abre una de las dos sin avisar).
- **Alias para las palabras de todos los días.** Si a una nota le decís de varias formas, sumalas en `aliases:`:
  Claude la encuentra aunque preguntes con otras palabras.
- **Lo que no es nota, afuera.** Borradores, plantillas y adjuntos sueltos, en «Excluded files»: no ensucian el mapa
  ni la búsqueda.
- **Revisá con el médico.** `/neuromapa:salud` después de reorganizar carpetas o cambiar nombres: dice qué enlace
  quedó roto y dónde.

## Si algo no anda

| Pasa | Qué mirar |
|---|---|
| Las notas de la bóveda no aparecen | Que la ruta esté bien, que tenga `"recursivo": true` y que hayas reiniciado el mapa con `/neuromapa:abrir --reiniciar` |
| Aparecen, pero Claude no las usa | Que la fuente tenga `"foco": true` y que esté prendido el contexto automático (`/plugin configure neuromapa@neuromapa`) |
| Salen cientos de avisos «nadie la nombra» | `"huerfanas": false` en esa fuente |
| Un enlace sale roto y en Obsidian anda | Abrí un [issue](https://github.com/lumiel777/neuromapa/issues) con el enlace tal como está escrito |
| No aparece el botón «Abrir en Obsidian» | La carpeta tiene que ser una bóveda (tener `.obsidian`): abrila una vez en Obsidian |

La guía técnica completa está en
[docs/obsidian.md](https://github.com/lumiel777/neuromapa/blob/main/docs/obsidian.md). Estas mejoras salieron de los
issues [#2](https://github.com/lumiel777/neuromapa/issues/2) y [#3](https://github.com/lumiel777/neuromapa/issues/3),
que reportó iwoyeri con una bóveda de 1.068 notas.
