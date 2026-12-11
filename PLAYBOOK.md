# Monte sua IA no Mesmo Padrão — Claude, Codex e bot juntos

Você vai usar uma regra escrita para gerar um aviso no Claude, no Codex e na entrada de um bot, com uma só conferência antes de entregar. Depois vai juntar a regra com as peças que fazem os três obedecerem de verdade: a trava no push, o mesmo gancho nos comandos e a conferência de drift.

```mermaid
flowchart LR
  P["Regra e dados do pedido"] --> C["Claude"]
  P --> X["Codex"]
  P --> B["Bot escolhe um dos motores"]
  C --> V["Mesma conferência"]
  X --> V
  B --> V
  V --> R["Aviso revisado ou erro explicado"]
  R --> T["Trava no push (git)"]
  G["Mesmo gancho nos comandos"] -.-> C
  G -.-> X
  D["Conferência de drift"] -.-> G
  D -.-> T
```

## Antes de começar

Instale Python 3.10 ou mais recente. Para a etapa com os motores, use as CLIs do Claude Code e do Codex já autenticadas. Este kit é gratuito e a conferência local não depende de rede. O consumo das CLIs segue a sua conta. A receita local foi verificada em Linux em 09/12/2026.

## Arquivos do kit

```text
kit/PADRAO.md       Regra de autoria do aviso
kit/AVISOS.md       Respostas de andamento no terminal e no bot
kit/caso.json       Dados fictícios do aviso
kit/exemplo.txt     Saída de referência
kit/aviso.py        Entradas, geração e conferência
kit/trava/pre-push  Trava no push: roda o comando de .padrao-confere
kit/gancho.py       Gancho comum dos dois terminais (antes de cada comando)
kit/travas.json     Lista de travas do gancho
kit/drift.py        Confere se as três entradas usam as mesmas peças
kit/auditar.py      Auditoria de uma vez: drift, conferência, log da trava, regra velha e furos
.padrao-confere     Comando que a trava roda (uma linha)
modelos/CLAUDE.md   Instrução inicial do Claude Code
modelos/AGENTS.md   Instrução inicial do Codex
modelos/claude-settings.json  Liga o gancho no Claude Code
modelos/codex-hooks.json      Liga o gancho no Codex
modelos/bot-prompt.md        Prompt de bot de exemplo (usado pela conferência de drift)
modelos/github-padrao.yml    A mesma conferência no servidor (GitHub Actions)
tests/test_aviso.py  Testes do aviso
tests/test_juntos.py Testes da trava, do gancho e do drift
```

## 1. Abra uma pasta para a prova

🧠 Você.

```bash
git clone https://github.com/linnoff88-dev/arckhe-ia-mesmo-padrao.git
cd ia-mesmo-padrao
python3 -m unittest discover -s tests -v
```

Confira `Ran 22 tests` e `OK`. O teste usa uma resposta de referência, por isso funciona com as CLIs desligadas.

## 2. Escreva a regra em uma página

🧠 Você.

Abra [PADRAO.md](kit/PADRAO.md). O aviso pede serviço, janela, impacto e próximo passo. A janela é copiada literalmente para que o leitor receba o horário de manutenção correto. A frase de impacto pode variar. No projeto do Nei, o mesmo princípio vale para tarefas maiores, como produzir um guia ou publicar um projeto.

```bash
python3 kit/aviso.py conferir kit/caso.json kit/exemplo.txt
```

Confira as quatro linhas. Se o resultado mostrar `Falhou`, verifique os prefixos, serviço, janela e canal de acompanhamento.

## 3. Aponte os dois terminais para a mesma regra

🤖 Claude Code ou Codex, com sua aprovação.

> Abra kit/PADRAO.md e kit/AVISOS.md. Leia modelos/CLAUDE.md e modelos/AGENTS.md. Mostre como cada ferramenta vai encontrar a regra no meu projeto. Preserve minhas instruções atuais. Só depois do meu sim, inclua a referência à regra compartilhada e rode o caso de exemplo.

Em um projeto novo sem arquivos de instrução, copie os dois modelos. Em um projeto com instruções existentes, incorpore a referência e o passo de checagem aos arquivos já usados.

Rode os comandos abaixo na raiz do clone para experimentar as duas entradas. Em outro projeto, copie também a pasta `kit/` para a raiz ou adapte a referência dos dois modelos ao local da sua regra. Reinicie as sessões interativas e peça que mostrem os quatro campos antes de criar o aviso.

```bash
[ -f CLAUDE.md ] || cp modelos/CLAUDE.md CLAUDE.md
[ -f AGENTS.md ] || cp modelos/AGENTS.md AGENTS.md
python3 kit/aviso.py claude kit/caso.json
python3 kit/aviso.py codex kit/caso.json
```

Os dois comandos devem devolver o mesmo serviço, janela e canal de acompanhamento. Na execução demonstrativa, o programa envia a regra aos dois motores explicitamente. Os modelos de arquivos mostram como dar a instrução equivalente nas sessões interativas.

## 4. Ligue o bot existente

⚙️ O seu bot encaminha o pedido depois de receber os quatro dados. Veja a entrada funcionando antes de ligar o aplicativo de mensagens.

```bash
python3 kit/aviso.py bot kit/caso.json --motor claude
python3 kit/aviso.py bot kit/caso.json --motor codex
```

Confira o mesmo formato. Cada vez que o seu bot receber um pedido do tipo escolhido, converta os quatro campos em um objeto, chame `processar` do módulo `kit.aviso` e passe uma função que chama o motor configurado. Use o texto retornado como resposta ao usuário. Se houver erro, explique que o aviso precisa de revisão. O aplicativo de mensagens, sua configuração e o controle de quem pode pedir tarefas continuam no seu bot.

Para importar no bot, inclua a raiz deste clone no `PYTHONPATH` do serviço.

```python
from kit.aviso import executar, processar

def gerar_aviso(dados):
    return processar(dados, lambda pedido: executar("claude", pedido))
```

Se o bot também dá push, defina `PADRAO_AGENTE=bot` no ambiente do serviço. Sem isso, a trava registra o envio com o nome do motor que rodou por baixo (`claude` ou `codex`), e a auditoria não mostra o bot.

Escolha o motor na configuração do serviço. Mantenha a decisão de publicar fora da função de geração. Em tarefas que produzem arquivos, faça a conferência desses arquivos antes de permitir o fluxo de publicação.

## 5. Padronize o retorno sem misturar mensagem e entrega

🧠 Você define quando a tarefa termina. ⚙️ O bot informa o estado observado.

Leia [AVISOS.md](kit/AVISOS.md). Ela também manda listar, no fim, tudo o que falta do pedido inteiro e onde cada item fica (sozinho, no bot, no terminal ou com você); "pode fechar o terminal" só vale quando nada depende da sessão. Referencie essa regra na instrução interativa dos dois terminais e na camada de mensagens do seu bot. Comprove pedindo um caso válido e outro com campos faltando. O primeiro entrega o aviso. O segundo dá o motivo da falha. A palavra “Terminei” só vale depois de passar pela conferência.

O arquivo `kit/AVISOS.md` orienta a camada de mensagens. O demonstrador entrega o aviso puro em caso de sucesso. Rode `python3 kit/aviso.py conferir kit/caso-incompleto.json kit/exemplo.txt`. O resultado deve começar com `Falhou: o pedido precisa dos quatro campos` e sair com código 1.

## 6. Trave o push

🧠 Você liga. ⚙️ O git confere sozinho em cada envio.

Texto igual não garante entrega igual: uma IA pode ler a regra certa e mesmo assim entregar fora dela. A trava fica no git, então vale para o Claude, o Codex, o bot e qualquer agendador que der push.

```bash
git config core.hooksPath kit/trava
cat .padrao-confere
```

O arquivo `.padrao-confere` tem uma linha com o comando de conferência (neste repositório, a suíte de testes). Se a conferência reprovar, o push é barrado e o motivo aparece. A trava devolve a vez aos hooks locais que o repositório já tinha (como o do git-lfs). Para uma exceção consciente, use `PADRAO_LIBERA="<motivo>" git push`, que fica registrado em `.git/padrao-trava.log`.

A trava só vale o que a conferência mede. No ARCKHÉ AI, a conferência antiga não olhava a estrutura nova do guia, e a trava deixaria passar guia errado: ela foi endurecida para medir o padrão inteiro. Duas regras evitam o mesmo buraco aqui: (1) cada item do `PADRAO.md` tem um teste em `.padrao-confere`; (2) a exceção (`PADRAO_LIBERA`, ou uma opção do tipo "pular conferência") vale só para uma lista fechada de casos antigos, nunca para trabalho novo. Quando o padrão mudar, deixe um modelo só: mova o antigo para uma pasta de histórico, para nenhuma IA copiá-lo por engano.

**Cada envio deixa rastro.** Cada linha do `.git/padrao-trava.log` diz o resultado, quem enviou (`agente=claude`, `codex`, `humano`, ou o nome em `PADRAO_AGENTE` para qualquer outro agente), a versão da regra (`padrao=`, os 12 primeiros caracteres do hash do `kit/PADRAO.md`), o commit e, quando barra, o motivo. Uma entrega com hash diferente do `PADRAO.md` atual foi feita com a regra velha: é o sinal de sessão que precisa ser reaberta.

**A mesma conferência no servidor.** A trava local pode ser desligada por quem controla a máquina, inclusive pela própria IA (`git config --unset core.hooksPath` ou `--no-verify`). Para fechar essa porta, copie `modelos/github-padrao.yml` para `.github/workflows/padrao.yml`: o GitHub roda o mesmo `.padrao-confere` em cada push e pull request. Para barrar o merge, ligue em Settings → Branches a regra da `main` com "Require status checks" e marque `padrao`. Este repositório usa o modelo.


## 7. Ligue o mesmo gancho nos dois terminais

🧠 Você liga e aprova uma vez no Codex.

> Abra modelos/claude-settings.json e modelos/codex-hooks.json. Mostre como ligar o gancho kit/gancho.py no Claude Code e no Codex sem apagar os ganchos que já tenho. Só depois do meu sim, faça a mudança.

O Claude e o Codex chamam `kit/gancho.py` antes de cada comando. As travas ficam em `kit/travas.json`, uma por linha, com a mensagem que volta para a IA. No Codex, abra uma sessão interativa e aprove o gancho novo em `/hooks`; sem essa aprovação ele não roda. Prove com um comando da lista, por exemplo `git push --no-verify`: os dois devem ser barrados com a mesma mensagem.

## 8. Confira se alguma peça ficou para trás

⚙️ Rode depois de cada mudança e, se quiser, num agendador diário.

```bash
python3 kit/drift.py . --bot modelos/bot-prompt.md
```

A conferência olha se `CLAUDE.md` e `AGENTS.md` apontam a regra e o retorno, se os dois terminais têm o gancho, se a trava está ligada e se o prompt do bot aponta as mesmas regras. Cada peça fora do lugar aparece em uma linha `[falta]`.

Para a auditoria completa (drift, conferência, quem enviou, regra velha e furos da trava), rode `python3 kit/auditar.py . --bot modelos/bot-prompt.md`. A tabela de leitura está na seção "Como auditar" do README.

## Agendamento e monitoramento

A demonstração roda sob demanda e encerra após o resultado. Se o seu bot usa uma fila, registre o identificador do pedido, a versão da regra, o motor, o estado e o motivo de eventual falha. Em uma troca de versão da regra, abra sessões novas ou recarregue o contexto e repita o mesmo caso nas três entradas: sessão aberta há horas continua com a regra antiga. A trava no push pega o que escapar. Se você precisar manter uma cópia separada, gere-a a partir da fonte e compare o resultado antes de colocar a versão em produção.

## Quando der errado

- Mudou o horário. A conferência reprova e devolve o motivo. Corrija o resultado a partir do pedido original.
- O programa não achou a CLI ou a sessão. Rode o comando da CLI no seu terminal e confira a conta que será usada.
- O impacto foi mal resumido. Compare com o texto do pedido. Inclua checagens específicas para fatos que o seu caso exige.
- O bot tomou outro caminho. Confira se ele chama a mesma função de revisão antes de mandar a resposta.
- O push passou com algo fora do padrão. Confira `git config core.hooksPath` e o `.padrao-confere`; rode `python3 kit/drift.py .`.
- O Codex não barrou o comando. O gancho novo ainda não foi aprovado: abra o Codex no terminal e aprove em `/hooks`.

## Próxima adaptação

Escolha um relatório, uma resposta de atendimento ou uma publicação. Defina os campos que precisam bater, mantenha uma entrada de teste conhecida e faça as três ferramentas entregarem essa tarefa antes de expandir o fluxo.
