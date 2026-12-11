# La IA con un solo estándar — Claude, Codex y bot juntos

[Português](README.md) · [English](README.en.md) · Español

Vas a usar una regla escrita para generar un aviso en Claude, en Codex y en la entrada de un bot, con una sola verificación antes de entregarlo. Después vas a combinar la regla con las piezas que hacen que los tres la cumplan: el freno en el push, el mismo gancho en los comandos y la verificación de drift.

```mermaid
flowchart LR
  P["Regla y datos del pedido"] --> C["Claude"]
  P --> X["Codex"]
  P --> B["El bot elige uno de los motores"]
  C --> V["Misma verificación"]
  X --> V
  B --> V
  V --> R["Aviso revisado o error explicado"]
  R --> T["Freno en el push (git)"]
  G["Mismo gancho en los comandos"] -.-> C
  G -.-> X
  D["Verificación de drift"] -.-> G
  D -.-> T
```

## Antes de empezar

Instala Python 3.10 o una versión posterior. Para el paso con los motores, usa las CLI de Claude Code y Codex ya autenticadas. Este kit es gratuito y la verificación local funciona sin conexión a la red. El consumo de las CLI se aplica a tu cuenta. El procedimiento local se verificó en Linux el 09/12/2026.

## Archivos del kit

El contenido de los archivos del kit y sus mensajes ("Terminei", "Falhou", "[falta]") están en portugués; es lo esperado.

```text
kit/PADRAO.md       Regla para redactar el aviso
kit/AVISOS.md       Respuestas de avance en la terminal y en el bot
kit/caso.json       Datos ficticios del aviso
kit/exemplo.txt     Salida de referencia
kit/aviso.py        Entradas, generación y verificación
kit/trava/pre-push  Freno en el push: ejecuta el comando de .padrao-confere
kit/gancho.py       Gancho común de las dos terminales (antes de cada comando)
kit/travas.json     Lista de bloqueos del gancho
kit/drift.py        Verifica que las tres entradas usen las mismas piezas
kit/auditar.py      Auditoría de una vez: drift, verificación, log del freno, regla vieja y esquivas
.padrao-confere     Comando que ejecuta el freno (una línea)
modelos/CLAUDE.md   Instrucción inicial de Claude Code
modelos/AGENTS.md   Instrucción inicial de Codex
modelos/claude-settings.json  Activa el gancho en Claude Code
modelos/codex-hooks.json      Activa el gancho en Codex
modelos/bot-prompt.md        Prompt de bot de ejemplo (lo usa la verificación de drift)
modelos/github-padrao.yml    La misma verificación en el servidor (GitHub Actions)
tests/test_aviso.py  Pruebas del aviso
tests/test_juntos.py Pruebas del freno, del gancho y del drift
```

## 1. Abre una carpeta para la prueba

🧠 Tú.

```bash
git clone https://github.com/linnoff88-dev/arckhe-ia-mesmo-padrao.git
cd ia-mesmo-padrao
python3 -m unittest discover -s tests -v
```

Verifica que aparezcan `Ran 22 tests` y `OK`. La prueba usa una respuesta de referencia, así que funciona con las CLI cerradas.

## 2. Escribe la regla en una página

🧠 Tú.

Abre [PADRAO.md](kit/PADRAO.md). El aviso requiere el servicio, la ventana de mantenimiento, el impacto y el siguiente paso. La ventana se copia literalmente para que el lector reciba el horario de mantenimiento correcto. La frase sobre el impacto puede variar. En el proyecto de Nei, el mismo principio se aplica a tareas más grandes, como crear una guía o publicar un proyecto.

```bash
python3 kit/aviso.py conferir kit/caso.json kit/exemplo.txt
```

Verifica las cuatro líneas. Si el resultado muestra `Falhou`, revisa los prefijos, el servicio, la ventana de mantenimiento y el canal de seguimiento.

## 3. Haz que ambas terminales usen la misma regla

🤖 Claude Code o Codex, con tu aprobación.

> Abre kit/PADRAO.md y kit/AVISOS.md. Lee modelos/CLAUDE.md y modelos/AGENTS.md. Muéstrame cómo encontrará cada herramienta la regla en mi proyecto. Conserva mis instrucciones actuales. Cuando te dé mi aprobación, agrega la referencia a la regla compartida y ejecuta el caso de ejemplo.

En un proyecto nuevo sin archivos de instrucciones, copia los dos modelos. En un proyecto que ya tenga instrucciones, incorpora la referencia y el paso de verificación en los archivos que ya usas.

Ejecuta los siguientes comandos en la raíz del clon para probar las dos entradas. En otro proyecto, copia también la carpeta `kit/` a la raíz o adapta la referencia de los dos modelos a la ubicación de tu regla. Reinicia las sesiones interactivas y pídeles que muestren los cuatro campos antes de crear el aviso.

```bash
[ -f CLAUDE.md ] || cp modelos/CLAUDE.md CLAUDE.md
[ -f AGENTS.md ] || cp modelos/AGENTS.md AGENTS.md
python3 kit/aviso.py claude kit/caso.json
python3 kit/aviso.py codex kit/caso.json
```

Los dos comandos deben devolver el mismo servicio, la misma ventana de mantenimiento y el mismo canal de seguimiento. En la demostración, el programa envía la regla explícitamente a los dos motores. Los archivos modelo muestran cómo dar la instrucción equivalente en las sesiones interactivas.

## 4. Conecta el bot existente

⚙️ Tu bot reenvía la solicitud después de recibir los cuatro datos. Prueba la entrada antes de conectar la aplicación de mensajería.

```bash
python3 kit/aviso.py bot kit/caso.json --motor claude
python3 kit/aviso.py bot kit/caso.json --motor codex
```

Verifica que se use el mismo formato. Cada vez que tu bot reciba una solicitud del tipo elegido, convierte los cuatro campos en un objeto, llama a `processar` del módulo `kit.aviso` y pásale una función que invoque el motor configurado. Usa el texto devuelto para responder al usuario. Si ocurre un error, explica que el aviso necesita una revisión. Tu bot sigue a cargo de la aplicación de mensajería, de su configuración y de controlar quién puede solicitar tareas.

Para importar el módulo en el bot, incluye la raíz de este clon en el `PYTHONPATH` del servicio.

```python
from kit.aviso import executar, processar

def gerar_aviso(dados):
    return processar(dados, lambda pedido: executar("claude", pedido))
```

Si el bot también hace push, define `PADRAO_AGENTE=bot` en el entorno del servicio. Sin eso, el freno registra el envío con el nombre del motor que corrió por debajo (`claude` o `codex`), y la auditoría no muestra el bot.

Elige el motor en la configuración del servicio. Mantén la decisión de publicar fuera de la función de generación. En las tareas que producen archivos, verifica esos archivos antes de habilitar el flujo de publicación.

## 5. Estandariza la respuesta sin mezclar el mensaje y la entrega

🧠 Tú defines cuándo termina la tarea. ⚙️ El bot informa el estado que detectó.

Lee [AVISOS.md](kit/AVISOS.md). La regla también indica que, al final, debes enumerar todo lo que queda pendiente de la solicitud completa e indicar dónde se resuelve cada punto (automáticamente, en el bot, en la terminal o contigo). Solo puedes decir «puedes cerrar la terminal» cuando nada dependa de la sesión. Incluye una referencia a esta regla en las instrucciones interactivas de ambas terminales y en la capa de mensajería de tu bot. Pruébalo con un caso válido y otro al que le falten campos. El primero entrega el aviso. El segundo explica el motivo de la falla. Solo puedes decir «Terminé» después de pasar la verificación.

El archivo `kit/AVISOS.md` orienta la capa de mensajería. Cuando la demostración se ejecuta correctamente, devuelve únicamente el aviso. Ejecuta `python3 kit/aviso.py conferir kit/caso-incompleto.json kit/exemplo.txt`. El resultado debe empezar con `Falhou: o pedido precisa dos quatro campos` y el programa debe terminar con código 1.

## 6. Activa el freno en el push

🧠 Tú lo activas. ⚙️ Git realiza la verificación automáticamente en cada envío.

Una IA puede leer la regla correcta y aun así entregar un resultado que no la cumple. El freno está en Git, así que se aplica a Claude, Codex, el bot y cualquier programador de tareas que haga push.

```bash
git config core.hooksPath kit/trava
cat .padrao-confere
```

El archivo `.padrao-confere` contiene una línea con el comando de verificación (en este repositorio, la suite de pruebas). Si la verificación falla, el push se bloquea y aparece el motivo. El freno permite que se ejecuten los hooks locales que ya tenía el repositorio (como el de git-lfs). Si decides hacer una excepción, usa `PADRAO_LIBERA="<motivo>" git push`. La excepción queda registrada en `.git/padrao-trava.log`.

El freno solo vale lo que mide la verificación. En ARCKHÉ AI, la verificación antigua no miraba la estructura nueva de la guía, y el freno habría dejado pasar una guía incorrecta: se endureció para medir el estándar completo. Dos reglas evitan el mismo hueco aquí: (1) cada punto de `PADRAO.md` tiene una prueba en `.padrao-confere`; (2) la excepción (`PADRAO_LIBERA`, o cualquier opción de "saltar la verificación") vale solo para una lista cerrada de casos antiguos, nunca para trabajo nuevo. Cuando cambie el estándar, deja una sola plantilla: mueve la antigua a una carpeta de historial para que ninguna IA la copie por error.

**Cada envío deja rastro.** Cada línea de `.git/padrao-trava.log` indica el resultado, quién envió (`agente=claude`, `codex`, `humano`, o el nombre en `PADRAO_AGENTE` para cualquier otro agente), la versión de la regla (`padrao=`, los 12 primeros caracteres del hash de `kit/PADRAO.md`), el commit y, cuando bloquea, el motivo. Una entrega con un hash distinto del `PADRAO.md` actual se hizo con la regla vieja: es la señal de una sesión que hay que reabrir.

**La misma verificación en el servidor.** Quien controla la máquina puede apagar el freno local, incluida la propia IA (`git config --unset core.hooksPath` o `--no-verify`). Para cerrar esa puerta, copia `modelos/github-padrao.yml` a `.github/workflows/padrao.yml`: GitHub ejecuta el mismo `.padrao-confere` en cada push y pull request. Para bloquear el merge, activa en Settings → Branches una regla para `main` con "Require status checks" y marca `padrao`. Este repositorio usa la plantilla.


## 7. Activa el mismo gancho en ambas terminales

🧠 Tú lo activas y lo apruebas una vez en Codex.

> Abre modelos/claude-settings.json y modelos/codex-hooks.json. Muéstrame cómo activar el gancho kit/gancho.py en Claude Code y en Codex conservando los ganchos que ya tengo. Cuando te dé mi aprobación, haz el cambio.

Claude y Codex llaman a `kit/gancho.py` antes de cada comando. Los frenos están en `kit/travas.json`, uno por línea, junto con el mensaje que recibe la IA. En Codex, abre una sesión interactiva y aprueba el gancho nuevo en `/hooks`. El gancho requiere esa aprobación para ejecutarse. Pruébalo con un comando de la lista, como `git push --no-verify`. Ambos deben bloquearlo con el mismo mensaje.

## 8. Verifica si alguna pieza quedó desactualizada

⚙️ Ejecuta la verificación después de cada cambio y, si quieres, prográmala para que se ejecute a diario.

```bash
python3 kit/drift.py . --bot modelos/bot-prompt.md
```

La verificación comprueba que `CLAUDE.md` y `AGENTS.md` hagan referencia a la regla y al formato de respuesta, que ambas terminales tengan el gancho, que el freno esté activo y que el prompt del bot haga referencia a las mismas reglas. Cada pieza que requiera un ajuste aparece en una línea `[falta]`.

Para la auditoría completa (drift, verificación, quién envió, regla vieja y esquivas del freno), ejecuta `python3 kit/auditar.py . --bot modelos/bot-prompt.md`. La tabla de lectura está en la sección "Cómo auditar" del README.

## Programación y monitoreo

La demostración se ejecuta bajo demanda y termina después de mostrar el resultado. Si tu bot usa una cola, registra el identificador de la solicitud, la versión de la regla, el motor, el estado y el motivo de cualquier falla. Cuando cambies la versión de la regla, abre sesiones nuevas o vuelve a cargar el contexto y repite el mismo caso en las tres entradas. Una sesión que lleva horas abierta sigue usando la regla anterior. El freno en el push intercepta lo que se le escape a la verificación. Si necesitas mantener una copia separada, genérala a partir de la fuente y compara el resultado antes de poner la versión en producción.

## Cuando algo falle

- Cambió el horario. La verificación falla e indica el motivo. Corrige el resultado a partir de la solicitud original.
- El programa no encontró la CLI o la sesión. Ejecuta el comando de la CLI en tu terminal y verifica qué cuenta se usará.
- El resumen del impacto es incorrecto. Compáralo con el texto de la solicitud. Agrega verificaciones específicas para los datos que exige tu caso.
- El bot siguió otro flujo. Verifica que llame a la misma función de revisión antes de enviar la respuesta.
- El push se completó con algo que incumplía el estándar. Verifica `git config core.hooksPath` y el archivo `.padrao-confere`. Ejecuta `python3 kit/drift.py .`.
- Codex no bloqueó el comando. El gancho nuevo sigue pendiente de aprobación. Abre Codex en la terminal y apruébalo en `/hooks`.

## Próxima adaptación

Elige un informe, una respuesta de atención al cliente o una publicación. Define los campos que deben coincidir, conserva una entrada de prueba conocida y haz que las tres herramientas completen esa tarea antes de ampliar el flujo.