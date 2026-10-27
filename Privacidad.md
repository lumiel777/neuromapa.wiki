# Privacidad

**Nada sale de tu computadora.** Neuromapa no tiene telemetría ni servidor propio. El servidor del mapa escucha solo
en tu propia computadora (`127.0.0.1`) y pide una clave. Las dos bibliotecas que usa la página vienen adentro, así que
el mapa anda sin internet. Solo si faltaran esos archivos, la página las pide a `cdn.jsdelivr.net`, con una huella que
el navegador comprueba antes de usarlas.

## Qué lee

- **Tus notas**: la memoria de Claude Code, tus `CLAUDE.md` y las carpetas que sumes. **No escribe en ellas por su
  cuenta**. Cuando encuentra un problema, se lo cuenta a Claude, y es Claude quien puede arreglarlo si vos se lo pedís.
  El repaso de la noche solo propone arreglos: cambia una nota recién cuando aprobás ese arreglo. Partir una nota larga
  o cambiarle el nombre muestra primero el plan y escribe recién con tu OK, con una copia de cómo estaba. Lo único que
  puede escribir sin preguntarte lo prendés vos: `partir_sola`, que viene apagado (parte las memorias que están por
  llenarse y junta en un renglón del índice las historias de una misma nota, siempre con copia y aviso).
- **Las charlas que guarda Claude Code**, para contar tokens y errores y para aprender qué archivos se usan juntos. No
  las copia ni las manda a ningún lado. Al aprender saca solo qué archivos se leyeron o editaron juntos, nunca lo que
  dicen.
- **Cuando le pedís buscar en las charlas viejas**, lee lo que escribiste vos y lo que respondió Claude (nunca lo que
  devolvieron las herramientas, los comandos ni lo que Claude piensa por dentro), no guarda copia y tapa lo que parece
  una clave antes de mostrarlo.

## Qué corre en tu PC

- Los hooks de Claude Code corren los programas de Neuromapa con tu Python.
- El médico lee la historia de tus proyectos con `git`, solo para leer. El historial guarda las versiones de tus notas
  con `git`, en un repositorio propio dentro de la carpeta de datos.
- `/neuromapa:abrir` levanta el servidor del mapa y abre tu navegador.
- El índice de búsqueda y la lista de problemas se rearman en segundo plano.
- El repaso de la noche con Claude, si lo prendés, corre tu `claude`.
- Reglas y skills, solo si lo confirmás: escribe un archivo en `.claude/rules/` o `.claude/skills/` del proyecto, con
  texto copiado de tu memoria. Si ese proyecto se sube a un repositorio y `.claude/` no está ignorada, viaja con él.
- Cuando preguntás qué se sabía un día, copia esa versión de tus notas a la carpeta temporal de tu cuenta y la borra
  al terminar.
- El código de la carpeta `demo/` es de proyectos inventados y no se ejecuta.

## Qué guarda (en su carpeta de datos)

- **El registro en vivo**: rutas, tipos de herramienta y cantidades. **Nunca** el texto de tus mensajes, los comandos
  que corre Claude, lo que busca ni direcciones web completas. Cuando Claude Code carga una regla por carpeta, anota
  cuál regla fue, nunca su texto. Lo de más de 90 días se borra solo.
- **Lo aprendido**: rutas y números (qué archivos se usaron juntos y qué notas recomendadas se leyeron).
- **El historial de tus notas**: una copia de cada versión, para que nada de lo que se borre se pierda. No guarda los
  archivos delicados por el nombre (`.env`, `id_rsa`, `.ssh/`...) ni las carpetas ocultas. Si alguna vez anotaste algo
  que no tendría que estar, borrá la carpeta `historial/` y vuelve a empezar desde ahí.
- **Las copias de respaldo (`respaldos/`)**: cómo estaban las notas antes de partirlas o cambiarles el nombre.
- **La página del mapa (`cerebro.html`)**, que lleva adentro el texto de tus notas.

## Qué nunca hay que compartir

- **`cerebro.html`**: lleva el texto de todas tus notas, **aun en modo anónimo**.
- Las carpetas `historial/` y `respaldos/`, por lo mismo.
- Capturas o videos con los nombres de tus notas. Para mostrar el mapa, usá el modo anónimo (`A`) junto con el modo
  cine (`C`), o la copia del botón **«Sin notas»** (ver [El mapa](El-mapa#mostrarlo-sin-enseñar-tus-notas)).
- La clave del mapa (`en-vivo/clave.txt`) o una dirección con `clave=`.

## Lo que sí va a Anthropic

Lo que Claude lee de Neuromapa (la pista, una nota que abre) va a Anthropic como cualquier archivo que Claude abre en
tu charla. El repaso de la noche con Claude, si lo prendés, le manda renglones de tus notas y cambios de algunos
commits (nunca de archivos sensibles), igual que en cualquier charla, y gasta de tu cuenta hasta el tope que pongas.

## Que la carpeta sea solo tuya

Quien pueda escribir en la carpeta de datos podría cambiar lo que Neuromapa le pasa a Claude. Las carpetas que crea
Neuromapa nacen cerradas para tu cuenta, y `/neuromapa:salud` avisa, con el comando para cerrarla, si otra cuenta de la
computadora puede escribir en ella o en la del programa. No uses como carpeta de datos una compartida ni la raíz de un
disco.
