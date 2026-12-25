# Configurar tus proyectos

**Sin configurar nada, Neuromapa ya anda:** lee la memoria de cada proyecto donde abriste Claude Code
(`~/.claude/projects/*/memory/`) y tus `CLAUDE.md` de `~/.claude`. Esta página es para ir un paso más allá: que compare
tus notas con el código de tus proyectos, que sume otras carpetas de documentos o que cambie algo de lo que hace.

## Dónde va el `config.json`

En la carpeta de datos de Neuromapa. Si no elegiste otra en las opciones del plugin, es:

- Windows: `C:\Users\<tu usuario>\.claude\plugins\data\neuromapa-neuromapa\config.json`
- Mac y Linux: `~/.claude/plugins/data/neuromapa-neuromapa/config.json`

Si no existe, crealo a mano o corre `neuromapa init` desde la carpeta de un proyecto: propone ese proyecto y, si lo pides, el freno de agentes (apagado salvo que digas que sí), mezcla con tu `config.json` si ya tenías uno (antes deja una copia) y valida el resultado. Después de cambiarlo, abrí el mapa con `/neuromapa:abrir --reiniciar`: el mapa lee la
configuración al arrancar (la consola y los hooks, en cambio, la leen cada vez).

## Que compare tus notas con el código

Con un bloque por proyecto, el médico revisa además los `archivo:línea` que se corrieron, los commits que no existen y
las notas que dicen que algo no anda cuando un commit posterior parece haberlo arreglado.

```json
{
  "usuario": "Ana",
  "proyectos": [
    {
      "raiz": "C:/Users/Ana/proyectos/tienda",
      "alias": "tienda",
      "codigo": ["C:/Users/Ana/proyectos/tienda/src"],
      "extensiones": ["js", "ts"]
    }
  ]
}
```

| Campo | Qué es |
|---|---|
| `usuario` | Tu nombre, para los textos («lo decide...»). |
| `raiz` | La carpeta del proyecto. Si usa git, la carpeta donde está `.git`: si no, los commits no se pueden comprobar. |
| `alias` | Un nombre corto para el proyecto. |
| `codigo` | Las carpetas con el código contra el que se comparan las notas. |
| `extensiones` | Los tipos de archivo de ese código. |
| `nombre` | Opcional: cómo se llama el proyecto en el mapa (si no, el alias). |
| `color` | Opcional: su color en la vista «Proyectos» del mapa (`#RRGGBB`; si no, uno fijo por orden). |

Las rutas van con `/` aunque estés en Windows (así no hay que escribir `\\`), y pueden ser relativas a la carpeta del
`config.json`.

## Otras cosas que se pueden cambiar

| Campo | Qué hace |
|---|---|
| `fuentes` | Las carpetas de notas, cada una un grupo del mapa. **Ojo:** si lo ponés, reemplaza a las de fábrica; tenés que volver a listar la memoria de Claude Code además de lo que sumes. El ejemplo de la [demo](https://github.com/lumiel777/neuromapa/blob/main/demo/config.json) muestra cómo. Para sumar una bóveda de Obsidian (qué entiende de ella y cómo sacarla del aviso de notas huérfanas con `"huerfanas": false`), ver [Neuromapa y Obsidian](https://github.com/lumiel777/neuromapa/blob/main/docs/obsidian.md). |
| `lobulos` | Qué dice la ayuda del mapa de cada lóbulo del cerebro (en el dibujo, cada zona lleva solo el nombre del lóbulo y, debajo, el de sus grupos). |
| `freno` | Que pregunte antes de lanzar agentes cuando los de un chat ya gastaron muchos tokens en la última hora. |
| `dormir_con_claude` | Que el repaso de la noche también le pregunte a Claude, con un tope en dólares por día (hasta 20). Apagado de fábrica. |
| `partir_sola` | `true` para que el repaso de cada día parta sola las memorias que están por llenarse y junte en un renglón del índice las historias de una misma nota (ver [El médico y la pista](El-medico-y-la-pista#ordenar-la-memoria)). Apagado de fábrica. |
| `indice_meta_kb` | Tu meta de tamaño para `MEMORY.md`, en KB (hasta 25, lo que Claude lee al arrancar): el médico avisa cuando la pasa. Sin este campo avisa recién cerca de los 19 KB. |
| `aprender` | `false` para que no aprenda de tu uso. |
| `borrar_registros_dias` | A cuántos días se borran los registros viejos del mapa (90 de fábrica; 0 es nunca). |
| `sensibles` | Nombres de carpetas o archivos con claves de tus proyectos, que se suman a la lista de fábrica: nunca se nombran ni se indexan. Por ejemplo `["_firmas", "servidor.ini"]`. |

Cada campo, con todo el detalle, en
[cómo funciona por dentro](https://github.com/lumiel777/neuromapa/blob/main/docs/como-funciona.md#configjson).

## Dejar fuera carpetas y archivos (`.neuromapaignore`)

Para que Neuromapa no mire una carpeta o un archivo (borradores, notas generadas, código copiado), escribe un archivo
`.neuromapaignore` con un patrón por renglón. Se leen tres lugares: la carpeta de datos (es **global**: sus patrones
valen para cualquier nota o código, en cualquier ruta), la raíz de cada proyecto del `config.json` y la raíz de cada
carpeta de notas (estos dos solo valen dentro de su carpeta). Lo que coincida no sale en el mapa, ni en el buscador
(`/neuromapa:sobre`), ni en los avisos del médico; un enlace a una nota excluida no se marca como roto.

```
borradores/
*.gen.md
legacy/viejo.md
```

- Los renglones vacíos y los que empiezan con `#` se ignoran.
- `carpeta/` deja fuera esa carpeta; un nombre suelto o con `*` (`*.gen.md`) vale en cualquier nivel; con una `/` en
  medio (`legacy/viejo.md`, `borradores/**`) cuenta desde la carpeta del archivo (en el global, contra el final de la
  ruta). `*` no cruza carpetas (`src/*.md` no deja fuera `src/a/b.md`); `**` sí, y `a/**/b` acepta también `a/b`.
  Da igual `/` o `\`; las mayúsculas solo se ignoran en Windows y Mac.
- Máximo 500 patrones por archivo.
- No se entiende `!patrón` para volver a incluir algo: esos renglones se saltan.
- Un archivo ilegible o con basura no rompe nada. Los cambios se notan solos, como mucho en un segundo.

## Cifras de control (`hechos.json`)

Si una nota dice un número que se puede contar en el disco («la API tiene 6 módulos»), el médico puede avisar el día
que deje de ser cierto. Pedile a Claude que proponga algunos («proponé cifras de control para mis notas») y aprobá los
que te sirvan.

## Comprobar que quedó bien

Corré `/neuromapa:salud`. Si el `config.json` tiene un error, lo dice; si un proyecto no tiene git en su `raiz`,
también.
