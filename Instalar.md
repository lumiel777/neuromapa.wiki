# Instalar

Lleva unos minutos. Neuromapa se instala como un plugin de Claude Code: no hay que bajar nada a mano.

## Lo que hace falta

| Qué | Para qué | Cómo saber si ya lo tenés |
|---|---|---|
| [Claude Code](https://code.claude.com), con tu sesión iniciada | Neuromapa vive adentro de Claude Code | `claude --version` |
| [Python](https://www.python.org/downloads/) 3.10 o más nuevo | Todo Neuromapa está hecho en Python, sin nada más que instalar | Windows: `py -3 --version`; Mac y Linux: `python3 --version` |
| [git](https://git-scm.com/downloads) | Claude Code baja el plugin con git | `git --version` |
| Un navegador moderno | Para ver el mapa | Cualquiera sirve: Chrome, Edge, Firefox, Safari |

### Windows

- **Python:** bajalo de [python.org](https://www.python.org/downloads/). En la primera pantalla del instalador, tildá
  **«Add python.exe to PATH»**. Ojo: el «python» que ofrece la tienda de Windows cuando escribís `python` en una consola
  no es Python de verdad; si `py -3 --version` no responde, instalalo desde python.org.
- **git:** instalá [Git for Windows](https://git-scm.com/downloads). Trae Git Bash, que además hace más rápidos los
  hooks de Neuromapa (sin Git Bash andan igual, con PowerShell).

### Mac

- **Python:** el instalador de [python.org](https://www.python.org/downloads/), o `brew install python` si usás Homebrew.
- **git:** viene con las herramientas de línea de comandos de Apple (`xcode-select --install`) o con `brew install git`.
- Neuromapa todavía no se probó en una Mac de verdad, solo en las de las pruebas automáticas. Si lo usás en Mac,
  contanos cómo te fue.

### Linux

- Casi todas las distribuciones traen Python 3. Si es más viejo que 3.10, instalá uno nuevo con el gestor de paquetes
  (por ejemplo `sudo apt install python3`).
- git: `sudo apt install git` (o el equivalente de tu distribución).

## Instalar Neuromapa

En una terminal, un comando y después el otro:

```
claude plugin marketplace add lumiel777/neuromapa
claude plugin install neuromapa@neuromapa
```

O, adentro de una sesión de Claude Code: `/plugin marketplace add lumiel777/neuromapa` y después
`/plugin install neuromapa@neuromapa`.

Después **cerrá y volvé a abrir Claude Code**. La primera vez, Neuromapa avisa que quedó instalado y cómo abrir el
mapa. Si falta Python, también lo avisa, con el enlace para bajarlo, y no hace nada hasta que lo instales.

Si al instalar Claude Code dice que hay 2 opciones sin configurar («userConfig options not yet set»), es normal: las
dos tienen su valor de fábrica. Se explican en [Primeros pasos](Primeros-pasos#el-contexto-automático).

Seguí con **[Primeros pasos](Primeros-pasos)**.

## Actualizar

```
claude plugin marketplace update neuromapa
claude plugin update neuromapa@neuromapa
```

Después cerrá y volvé a abrir Claude Code: la versión nueva entra recién ahí. Si el mapa estaba abierto, abrilo con
`/neuromapa:abrir --reiniciar`, porque el que sigue prendido tiene la versión de antes. Tu configuración y lo
aprendido quedan como estaban.

Para confirmar qué versión quedó, `claude plugin list` la muestra al lado de neuromapa (las novedades de cada versión
están en el [CHANGELOG](https://github.com/lumiel777/neuromapa/blob/main/CHANGELOG.md)).

## Desinstalar

```
claude plugin uninstall neuromapa@neuromapa
claude plugin marketplace remove neuromapa
```

Se borra la carpeta de datos de Neuromapa, salvo que hayas elegido una propia o que desinstales con `--keep-data`.
**Tus notas no se tocan**: Neuromapa nunca escribe en la memoria.

## Instalarlo para otra persona

Cada persona lo instala en su computadora, con su cuenta, con los mismos dos comandos. No copies la carpeta de datos
de otra computadora: cada uno arranca de cero y Neuromapa lee solo la memoria de esa persona. Si comparten la
computadora, que cada uno use su propia cuenta del sistema: la memoria de Claude Code vive en la carpeta de cada
usuario.
