# Primeros pasos

Abrí una sesión de Claude Code en uno de tus proyectos y probá estos tres comandos.

## 1. `/neuromapa:abrir`: el mapa

Abre el mapa en tu navegador. Ves tus notas como un cerebro y, mientras Claude trabaja, se prenden las que lee y las
que toca. Abajo, el río del tiempo muestra los últimos 10 minutos, con una línea por chat.

- Si lo volvés a abrir mientras está prendido, se reusa el mismo. Con `/neuromapa:abrir --reiniciar` arranca uno nuevo
  (hace falta después de actualizar o de cambiar la configuración).
- Se apaga solo 10 minutos después de cerrar su última pestaña.
- `/neuromapa:abrir --demo` lo muestra con notas inventadas, para verlo sin las tuyas.

Qué es cada luz y los atajos del teclado: **[El mapa](El-mapa)**.

## 2. `/neuromapa:salud`: el médico

Revisa tus notas y dice qué encontró. El primer renglón cuenta los problemas en tres niveles:

- **graves**: cosas rotas de verdad;
- **avisos**: problemas concretos, como un enlace a una nota que ya no existe;
- **para revisar**: sospechas que conviene comprobar, porque el médico puede equivocarse.

Neuromapa **nunca arregla tus notas solo**: se lo cuenta a Claude, y Claude las arregla si vos se lo pedís. Más en
**[El médico y la pista](El-medico-y-la-pista)**.

## 3. `/neuromapa:sobre tema`: el buscador

Por ejemplo, `/neuromapa:sobre cómo se publica una versión`. Responde:

- qué notas leer primero, y de cada una el tramo justo;
- si alguna tiene un dato que quedó viejo;
- las decisiones anotadas que tocan el tema;
- el código que esas notas nombran, para comprobarlo antes de responder.

Claude lo puede usar solo cuando le parece. Con el contexto automático, le llega en cada pedido.

## El contexto automático

Viene **apagado**. Prendido, en cada pedido le pasa a Claude lo más útil de tus notas: es lo que se midió en el
[README](https://github.com/lumiel777/neuromapa#lo-que-se-midió). También le recuerda la nota que se suele leer con
cada archivo de código que edita, y que anote lo decidido antes de que la charla se compacte.

Para prenderlo, adentro de Claude Code: `/plugin configure neuromapa@neuromapa` y poné en sí «Contexto automático en
cada pedido». También está en `/config`.

La otra opción, **Carpeta de datos**, dice dónde guarda Neuromapa su configuración, el registro y la página. Vacía,
usa la carpeta propia del plugin, y está bien así para casi todos. Si elegís otra, que sea solo tuya (ver
[Privacidad](Privacidad)).

## Pedirle cosas a Claude

Con el plugin prendido, Claude tiene además el comando `neuromapa` en su consola, y lo usa cuando hace falta. No
hace falta saber los comandos: pedíselo con tus palabras.

| Pedile | Lo que usa |
|---|---|
| «¿Qué hablamos sobre el login la semana pasada?» | `neuromapa --charlas`: busca en las charlas viejas lo que se habló y nunca se anotó |
| «¿Cuándo se borró lo del servidor de pruebas de la memoria?» | `neuromapa --historial`: cada versión de tus notas queda guardada |
| «¿Qué decía esta nota antes? ¿Desde cuándo es así?» | `neuromapa --cambios`: qué dato cambió y cuándo, sacado de ese historial |
| «¿Qué sabíamos de esto la semana pasada?» | `neuromapa --sobre "tema" --al 6/10`: la memoria como estaba ese día |
| «¿Qué tengo pendiente?» | `neuromapa --pendientes`: lo que tus notas dicen que falta probar, decidir o hacer |
| «Esta nota está muy larga, partila» | `neuromapa --partir`: muestra el plan y lo hace solo con tu OK |
| «¿Qué notas convendría pasar a regla o a skill?» | `neuromapa --reglas` y `--recetas` (escriben solo si lo confirmás) |
| «¿Qué aprendiste de mi forma de trabajar?» | `neuromapa --aprendido` |
| «Olvidate de que ese archivo va con esa nota» | `neuromapa --olvidar` |
| «¿Qué propone el repaso de la noche?» | `neuromapa --propuestas` (y `--aplicar` solo lo que vos apruebes) |

En tu propia terminal el comando `neuromapa` no existe: es para Claude. Si querés usarlo vos, mirá «Sin instalar el
plugin» en el [README](https://github.com/lumiel777/neuromapa#sin-instalar-el-plugin).
