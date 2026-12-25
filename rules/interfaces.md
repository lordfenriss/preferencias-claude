---
paths:
  - "**/*.{js,mjs,ts,tsx,jsx,html,css,gs}"
  - "**/manifest.json"
  - "**/appsscript.json"
---

# Automações e interfaces que construímos (regras O)

Versão 1.4 · 25/12/2026 · 1.4: o painel vivo testado de ponta a ponta pelo celular. 1.3: `host:NOME` testado e funcionando no app do PC. 1.2: painel vivo ganha cuidados, limites e sinais oficiais a testar. 1.1: ideia provisória do painel vivo. 1.0 (24/11/2026): saiu da seção O do CLAUDE.md global; a ponte fica lá.

- O1. Todo painel ou janela flutuante injetado por extensão ou script meu deve ser arrastável pelo cabeçalho, expansível pelas bordas e recolhível para as laterais, com a posição lembrada entre recargas e sempre dentro da área visível. Vale para painéis novos e para os existentes.
- O2. Em automação, use script e seletor fixos para o que é sempre a mesma mecânica e reserve a análise por modelo para o que varia caso a caso; comece perguntando qual das duas coisas a etapa é. Entregue por um caminho que se atualize sozinho (extensão recarregável), sem exigir que eu opere o Git, e suba a versão a cada mudança para a correção chegar.
- O3. Em toda interface que você criar ou revisar (extensão, painel, artefato, barra lateral do Apps Script), botão indisponível (requisito faltando, dado inválido, ação fora de hora) fica visível, cinza e realmente desabilitado, com o que falta explicado ao lado, e se habilita sozinho quando o requisito for cumprido. Não o esconda nem dependa de erro depois do clique. Vale para a navegação: sem resultados, Anterior e Próxima ficam visíveis e desabilitadas; no limite, só a direção indisponível se desabilita.

## Ideia provisória: painel vivo com o GitHub como caixa de correio

Desde 24/12/2026 · Próxima checagem: 23/01/2027

Boa candidata quando um botão de uma página do claude.ai precisa fazer algo no PC, ou quando outro assistente precisa acompanhar o painel.

- **Como funciona:** a página (artefato) usa o conector "github copilot" para ler e gravar arquivos num ramo só do painel (`get_file_contents` e `create_or_update_file`). O toque num botão grava um pedido. Um programa no PC vê em segundos, faz o trabalho (script, cálculo, navegador ou `claude -p`) e grava a resposta. A página relê e se atualiza.
- **O que ajuda:** cada arquivo com um só dono (a página grava os pedidos, o PC grava as respostas); um diário em texto simples no ramo, para outros assistentes lerem; as duas ferramentas liberadas em claude.ai/customize/connectors. Na primeira vez, a página pede permissão a quem a abre.
- **Já é oficial:** artefato chamar conectores, inclusive para gravar (code.claude.com/docs/en/artifacts). **É nosso:** a ponte até o PC pelo GitHub. Dentro do app do Claude no PC existe um caminho direto (`host:NOME`, abaixo); no celular e no navegador, não.
- **Testado em 24/12/2026:** pedido gravado no ramo, programa do PC e resposta de volta. **Testado em 25/12/2026:** a página lendo o ramo pelo conector dentro do claude.ai, com a tela se atualizando sozinha enquanto o PC trabalha. No mesmo dia, a página gravando: um toque no celular gravou o pedido, o PC o aceitou 13 s depois e abriu a tarefa (botão "Mandar o computador fazer" do painel do Organizador, `painel/celular.mjs`).
- **Cuidados:** repositório privado. O pedido traz só o nome de uma ação de uma lista fixa e nunca texto executado como comando, porque quem grava no ramo manda no PC. O programa do PC fica sempre ligado e grava um sinal de vida; sem sinal recente, o botão fica cinza (O3).
- **Limites:** com o PC desligado nada roda. Outro assistente só lê o ramo quando ele mesmo for olhar: o GitHub não o acorda.
- **Caminho direto, testado em 25/12/2026:** um artefato privado chamou `host:claude_browser` (`preview_start`), o navegador do próprio app, e o PC respondeu em 0,6 s; o registro do app (`%LOCALAPPDATA%\Claude\Logs\main.log`) marca `[ArtifactHostTools] call` com `outcome: 'ok'`. Só vale no app do Claude, para o dono da página, na primeira vez com permissão. O NOME é o de um programa (servidor MCP) registrado no app, em `mcpServers` do `claude_desktop_config.json`; os do Claude Code não servem. O GitHub continua necessário para o celular e os outros assistentes. **Falta testar:** um programa nosso registrado no app.
- **Sinal a testar (24/12/2026):** a página pode disparar rotinas da nuvem pelo conector do Claude Code, mas não abrir sessão.
- **Exemplos prontos:** o painel de Path of Exile 2, num dos repositórios locais (`painel/COMO-ATENDER.md`, `painel/motor/` e `painel/app/src/lib/github.ts`), e a caixa de correio do Joninho no Organizador (`painel/caixa.mjs`).
- **Quando sair daqui:** a rotina diária de novidades do Claude procura sinais de que isso virou recurso padrão. Quando virar, esta seção dá lugar a uma linha apontando para o recurso oficial.
