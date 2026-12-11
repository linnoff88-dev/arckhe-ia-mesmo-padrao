# La IA con un solo estándar — Claude, Codex y bot juntos

[![La IA con un solo estándar](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-ia-mesmo-padrao/guia/es/)

[Português](README.md) · [English](README.en.md) · Español

## Qué es

Usas Claude, Codex y un bot en el mismo trabajo y quieres que los tres entreguen resultados de la misma manera. Escribir la regla una sola vez es el primer paso, pero no basta: este kit combina la regla con un freno en el push y un gancho en los comandos, que se aplican a los tres. Una verificación muestra cuándo alguna de las piezas se quedó atrás. El ejercicio crea un aviso de mantenimiento y puedes probar todo de forma local.

[Lee la guía](https://linnoff88-dev.github.io/arckhe-ia-mesmo-padrao/guia/es/) · [Constrúyelo desde cero](PLAYBOOK.es.md)

### Cómo lo hizo Nei en ARCKHÉ AI

El 9 de diciembre de 2026, ARCKHÉ AI puso la regla común en el archivo global de Claude. Codex recibió una copia derivada, con una rutina que avisa cuando cambia la fuente. El bot v3 empezó a indicarles a Claude y Codex que leyeran la misma regla y usaran la misma habilidad en cada tarea.

Ese mismo día, una auditoría mostró que eso no bastaba. Codex tenía la regla correcta y aun así publicó 7 guías fuera del estándar. La habilidad todavía apuntaba a la plantilla de página antigua, las sesiones que llevaban horas abiertas no volvieron a leer la regla, la verificación no miraba la estructura nueva de la guía y nada se verificaba antes del push. Por eso el método incorporó cuatro piezas más:

1. **Un freno en el push.** Git ejecuta la verificación antes de cada envío y bloquea lo que se salga del estándar. Se aplica a Claude, Codex, el bot y cualquier programador de tareas, porque está en Git y no en una de las IA. El freno vale lo que mide la verificación: la nuestra se endureció para mirar el estándar completo, y las excepciones quedan registradas y solo valen para una lista cerrada de casos antiguos.
2. **El mismo gancho en ambas terminales.** Antes de ejecutar un comando, Claude y Codex pasan por la misma lista de frenos, como el que bloquea el uso de un modelo local sin aprobación. En Codex, el gancho nuevo debe aprobarse una vez.
3. **La misma regla de respuesta.** Al terminar, la respuesta enumera todo lo que falta del pedido e indica dónde queda cada elemento: ejecutándose por su cuenta, en espera en el bot, en la terminal o a tu cargo. «Puedes cerrar la terminal» solo se aplica cuando nada depende de la sesión.
4. **Una verificación de divergencias entre las piezas.** Además del texto de las reglas, verifica las habilidades, los ganchos, el freno y lo que lee el bot, e indica qué pieza se quedó atrás. Una auditoría diaria muestra qué repositorios se salieron del estándar ese día.

Junto con las piezas vino una limpieza: la habilidad pasó a tener una sola plantilla, y la antigua se movió a una carpeta de historial donde ninguna IA la toma por error.

En cada envío, el freno registra quién envió y qué versión de la regla estaba vigente, y la plantilla `modelos/github-padrao.yml` ejecuta la misma verificación en el servidor, por si alguien apaga el freno local.

El kit reproduce el método a pequeña escala. Cada punto de entrada usa el texto de `kit/PADRAO.md` y ejecuta la misma verificación. Un mismo estándar significa preservar los hechos y la estructura acordada. Cada modelo conserva su forma de redactar.

### Solicitud para copiar

> Lee este README y el PLAYBOOK.es.md. Explica cómo llegan la misma regla, el mismo freno y el mismo gancho a Claude, Codex y el bot. Muestra el aviso de ejemplo y lo que puede medir la verificación. Espera mi confirmación antes de instalar o editar algo. Cuando te confirme, ejecuta las pruebas y muéstrame dónde podría aplicar el método en una de mis tareas recurrentes.

## Instalación técnica

Requiere Python 3.10 o posterior y git. La verificación local usa la biblioteca estándar, sin dependencias externas. Para generar contenido con IA, instala las CLI `claude` y `codex` e inicia sesión con tus cuentas. El kit es gratuito y el uso de las CLI depende de tu cuenta. El ejercicio se puede hacer sin un servicio de mensajería.

```bash
git clone https://github.com/linnoff88-dev/arckhe-ia-mesmo-padrao.git
cd ia-mesmo-padrao
python3 -m unittest discover -s tests -v
python3 kit/aviso.py conferir kit/caso.json kit/exemplo.txt
```

Piezas del método:

| Pieza | Archivo | Cómo se conecta |
|---|---|---|
| Regla | `kit/PADRAO.md` | `modelos/CLAUDE.md` y `modelos/AGENTS.md` |
| Regla de respuesta | `kit/AVISOS.md` | las mismas dos plantillas y el prompt del bot |
| Freno en el push | `kit/trava/pre-push` + `.padrao-confere` | `git config core.hooksPath kit/trava` |
| Gancho en los comandos | `kit/gancho.py` + `kit/travas.json` | `modelos/claude-settings.json` y `modelos/codex-hooks.json` |
| Verificación de divergencias | `kit/drift.py` | `python3 kit/drift.py . --bot <prompt-do-bot>` |

El modo de bot usa la misma ejecución al recibir una solicitud local. Para conectar tu bot, consulta el [paso 4 del playbook](PLAYBOOK.es.md#4-conecta-el-bot-existente).

## El proceso, de principio a fin

1. 🧠 Elige una tarea recurrente y registra las reglas en `kit/PADRAO.md`. Si tienes dudas sobre la tarea del ejercicio, abre `kit/caso.json`.
2. 🤖 Claude genera el resultado y el programa lo verifica. Ejecuta `python3 kit/aviso.py claude kit/caso.json`.
3. 🤖 Codex genera el resultado y el programa lo verifica. Ejecuta `python3 kit/aviso.py codex kit/caso.json`.
4. ⚙️ El punto de entrada del bot usa la misma regla con el motor indicado. Ejecuta `python3 kit/aviso.py bot kit/caso.json --motor claude`. Cambia a `--motor codex` para probar la otra ruta.
5. 🧠 Activa el freno en el push con `git config core.hooksPath kit/trava` y configura el comando de verificación en `.padrao-confere`. Después del próximo `git push`, el archivo `.git/padrao-trava.log` muestra la línea de la verificación: es la señal de que el freno está activo.
6. 🧠 Activa el mismo gancho en ambas terminales y pon la regla en la raíz del proyecto. Los comandos de abajo solo copian lo que aún no existe; si ya tienes `.claude/settings.json` o `.codex/hooks.json`, une el bloque `hooks` del modelo a tu archivo en lugar de copiar:
   ```bash
   mkdir -p .claude .codex
   [ -f CLAUDE.md ] || cp modelos/CLAUDE.md CLAUDE.md
   [ -f AGENTS.md ] || cp modelos/AGENTS.md AGENTS.md
   [ -f .claude/settings.json ] || cp modelos/claude-settings.json .claude/settings.json
   [ -f .codex/hooks.json ] || cp modelos/codex-hooks.json .codex/hooks.json
   ```
   En Codex, apruébalo una vez con `/hooks`.
7. ⚙️ La verificación de drift dice si alguna pieza quedó atrás. El kit trae un prompt de bot de ejemplo: `python3 kit/drift.py . --bot modelos/bot-prompt.md`. La última línea debe ser "Terminei"; cada `[falta]` indica la pieza a corregir. Antes del paso 6 es normal ver líneas `[falta]`: son las piezas que todavía no conectaste. Los programas escriben sus mensajes en portugués ("Terminei" = terminé, "Falhou" = falló, "falta" = falta, "aviso" = aviso).
8. 🧠 Lee el impacto y verifica que sea fiel a lo solicitado. La verificación local valida la estructura, el servicio, la ventana de tiempo y el canal de seguimiento. La fidelidad del resumen aún merece una revisión humana.
9. ⚙️ Al cambiar el estándar, ejecuta `python3 -m unittest discover -s tests -v` y repite el mismo caso en los tres puntos de entrada. Los avisos de estado siguen [la regla compartida](kit/AVISOS.md).
10. ⚙️ Para auditar, ejecuta `python3 kit/auditar.py . --bot modelos/bot-prompt.md` (ver "Cómo auditar" abajo). Programa el comando para seguir siempre.

## Cómo auditar

Un comando responde las cinco preguntas de auditoría en un solo informe:

```bash
python3 kit/auditar.py . --bot <prompt-de-tu-bot>
```

| Pregunta | Qué mira el informe | Señal de problema |
|---|---|---|
| ¿Alguna pieza quedó atrás? | La verificación de drift: regla, gancho y freno en cada entrada | `[falta] peça fora do lugar` |
| ¿La verificación pasa ahora? | Ejecuta el comando de `.padrao-confere` | `[falta] conferência reprova agora` |
| ¿Quién envió qué? | El log del freno, `.git/padrao-trava.log`, contado por agente y resultado | Un agente que nunca aparece no pasa por el freno (el bot solo aparece por su nombre con `PADRAO_AGENTE=bot`; si no, sale como el motor que corrió) |
| ¿Alguien entregó con la regla vieja? | El `padrao=` de cada envío aceptado frente al hash actual de `kit/PADRAO.md` | `[aviso] … versão antiga da regra`: reabre la sesión de ese agente |
| ¿Alguien esquivó el freno? | `LIBERADO` y `tempo-esgotado` en el log, y si existe la verificación en el servidor | `[aviso] trava furada` con el motivo; `[aviso] sem conferência no servidor` |

`[falta]` reprueba (el comando sale con 1); `[aviso]` pide atención, pero no reprueba. Las etiquetas del informe están en portugués. Un push que no aparece en el log se hizo con el freno apagado: la verificación en el servidor (GitHub Actions) muestra si ese envío pasó. El programa no mide si el contenido es fiel al pedido: revisa una muestra de las entregas. Para auditar siempre, programa el comando (cron, systemd o el programador de tu bot) y envía el informe a donde lo lees.

## Evidencia

Las 22 pruebas cubren la regla compartida en los tres puntos de entrada, el formato, los datos modificados, las entradas no válidas, las variantes de redacción, el bloqueo de resultados rechazados, el freno en el push (bloqueo, paso permitido, autorización registrada y preservación del gancho local), el mismo gancho para los formatos de Claude y Codex, y la verificación de divergencias (todas las piezas en su lugar y una pieza faltante), además del registro de quién envió con la versión de la regla, la verificación en el servidor y la auditoría (proyecto en orden, esquiva del freno, regla vieja y verificación reprobada). La guía es la ruta de aprendizaje, el playbook enseña cómo adaptar el método y el repositorio contiene el kit funcional.