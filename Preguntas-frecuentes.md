# Preguntas frecuentes

### ¿Neuromapa cambia mis notas?

No por su cuenta. Las lee, y cuando encuentra un problema se lo cuenta a Claude, que las arregla si vos se lo pedís.
El repaso de la noche solo **propone**: cambia una nota recién cuando aprobás ese arreglo.

### ¿Manda algo a internet?

No. No tiene telemetría ni servidor propio, y el mapa anda sin conexión. Lo único que sale es lo que Claude lee en tu
charla, como cualquier archivo que Claude abre. La única excepción: si faltaran las dos bibliotecas que vienen
adentro, la página las pide a `cdn.jsdelivr.net`. Más en [Privacidad](Privacidad).

### ¿Cuesta plata?

Neuromapa es gratis y de código abierto. Lo que gasta tokens es Claude: la pista suma unos 800 a 900 tokens por
pedido, y en las mediciones Claude igual gastó algo menos en total, porque busca menos. El repaso de la noche con
Claude (apagado de fábrica) gasta de tu cuenta hasta el tope por día que elijas.

### ¿Tengo que dejar el mapa abierto?

No. Los avisos, la pista, el historial y lo que aprende andan con el mapa cerrado. El mapa es para mirar.

### ¿Funciona con varios proyectos?

Sí. Lee la memoria de cada proyecto donde abriste Claude Code. Para que también compare las notas con el código,
sumá tus proyectos al `config.json` (ver [Configurar tus proyectos](Configurar-tus-proyectos)).

### ¿Y si recién empiezo con Claude Code?

El mapa va a estar casi vacío: se llena a medida que Claude guarda memoria mientras trabajás. Para ver cómo se ve con
notas, probá `/neuromapa:abrir --demo`.

### ¿Anda en Windows, Mac y Linux?

Sí, con Python 3.10 o más nuevo. Las pruebas automáticas corren en los tres cada semana. En Windows anda con Git Bash
o sin él (con PowerShell). En una Mac de verdad todavía no se probó: si lo usás en Mac, contanos.

### ¿Anda en el modo Chat de la app de escritorio de Claude?

Ahí los hooks no corren, así que el plugin no ve esas charlas ni les pasa la pista. Hay un conector opcional que les da
tus notas en solo lectura y hace que se vean en el mapa; se suma a mano (ver
[cómo funciona](https://github.com/lumiel777/neuromapa/blob/main/docs/como-funciona.md#conector-para-la-app-de-escritorio-de-claude-opcional)).

### ¿Anda con Codex?

En parte. Codex puede usar el mismo conector, y con un hook le llega la pista en cada pedido; las dos cosas se suman a
mano, paso a paso en [GPT (Codex)](GPT-y-Codex). Lo que hace Codex en cada charla todavía no se ve en el mapa en
vivo, y lo que Codex lee de tus notas va a OpenAI.

### ¿Sirve con Obsidian?

Sí, de dos maneras: abrir la memoria de Claude como bóveda para leerla y editarla a mano, o sumar tu bóveda a
Neuromapa para que Claude use tus notas. Las dos, con sus cuidados, en [Obsidian](Obsidian).

### ¿Puedo mostrar el mapa en un video o una captura?

Sí, sin enseñar tus notas: modo anónimo (`A`) y modo cine (`C`) juntos, o la copia del botón «Sin notas». Nunca
compartas `cerebro.html`. Ver [El mapa](El-mapa#mostrarlo-sin-enseñar-tus-notas).

### ¿Cómo lo desinstalo?

Con dos comandos (ver [Instalar](Instalar#desinstalar)). Tus notas no se tocan.

### Encontré un error o tengo una idea

Abrí un [issue](https://github.com/lumiel777/neuromapa/issues): hay plantillas para errores, ideas e informes de
prueba. Si es un problema de seguridad, no lo abras en público: mirá
[SECURITY.md](https://github.com/lumiel777/neuromapa/blob/main/SECURITY.md).
