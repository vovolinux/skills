---
name: git-ptbr-workflow
description: >-
  Use automaticamente para qualquer tarefa Git que envolva criar repositórios;
  criar, revisar, refatorar, reescrever, dividir ou reverter commits;
  selecionar commits por hash, intervalo ou data; fetch ou pull; merge de main em
  outra branch; push; branches; ou criação e atualização de pull requests ou merge
  requests, em qualquer hospedagem Git e sistema operacional. Gere mensagens
  Conventional Commits 1.0.0 com escopo obrigatório e descrição em PT-BR terminada
  em ponto, sem trailers Co-authored-by. Antes de push em branch diferente de main,
  integre a main remota por merge e peça aprovação explícita.
---

# Fluxo de commits e branches

Esta skill aplica a política do usuário em qualquer projeto, independentemente do provedor Git, da interface web ou do sistema operacional. Ela pode ser chamada com `/git-ptbr-workflow` e deve ser selecionada automaticamente em tarefas relacionadas a criação de repositórios, commits, revisão/refatoração de histórico, pulls, merges, pushes ou pull requests.

## Preparação e segurança

1. Identifique a raiz do repositório, a branch atual, os remotes, upstreams, o provedor de hospedagem e a branch `main`; não presuma que nomes ou estados vistos em outro repositório se aplicam aqui.
2. Examine `git status --short --branch`, o histórico recente e os diffs staged e unstaged antes de criar mensagens ou alterar histórico. Preserve alterações não relacionadas e não use `reset --hard`, `clean` ou equivalentes destrutivos.
3. Faça commits somente quando o usuário os solicitar. Antes de reescrever histórico já publicado, excluir branches remotas ou fazer force-push, explique os refs e efeitos exatos e obtenha autorização explícita. Nunca contorne proteção de branch; se o servidor rejeitar a operação, pare e informe o bloqueio.
4. Não faça push por inferência. Antes de publicar, mostre a lista exata de mensagens que será enviada e o resultado da integração com `main`; aguarde aprovação explícita para o push. Um pedido de commit ou merge, por si só, não autoriza publicação.
5. Não adicione `Co-authored-by` em nenhuma mensagem. Não inclua esse trailer mesmo se uma configuração ou ferramenta sugerir adicioná-lo. Não remova outros trailers preexistentes sem autorização quando estiver apenas corrigindo mensagens.

## Mensagens Conventional Commits

Use Conventional Commits 1.0.0, com escopo obrigatório:

```text
<tipo>(<escopo>): <descrição em PT-BR>.
```

- Use tipos convencionais em minúsculas, como `feat`, `fix`, `docs`, `ci`, `chore`, `refactor`, `perf`, `test`, `build`, `style` e `revert`, conforme a mudança.
- O escopo deve ser um substantivo curto que identifique a área alterada; escreva-o em PT-BR quando aplicável.
- Escreva a descrição em português brasileiro, com ortografia correta, concisa e terminada em ponto final. Exemplo: `docs(guia): adiciona guia para montagem de sistema de arquivos ext4 no WSL.`
- Cada commit deve representar uma unidade lógica. Separe mudanças independentes em commits distintos quando o diff e o pedido permitirem; não invente uma divisão que altere o conteúdo.
- Use corpo somente quando contexto adicional for necessário; escreva-o em PT-BR e pontue as frases. Não acrescente trailers de coautoria.
- Para breaking changes, use `!` antes dos dois-pontos ou o footer `BREAKING CHANGE:`, conforme a especificação. Preserve a grafia maiúscula obrigatória do token.
- Se não for possível identificar com segurança o tipo, o escopo ou a divisão dos commits, mostre as alternativas e pergunte em vez de inferir.

## Revisão e refatoração de histórico

- Quando o usuário pedir para revisar commits, comece identificando exatamente o conjunto solicitado e examinando mensagens, diffs e relações de parentesco. Uma revisão sem pedido de alteração é somente análise: apresente os problemas e as mensagens sugeridas, sem reescrever.
- Aceite seleções por commit individual, hash completo ou abreviado, intervalos, ponto de partida, data ou combinações não contíguas. Resolva e valide cada seletor contra o histórico real; apresente a lista exata de commits selecionados em ordem cronológica antes de alterar mensagens.
- Interprete `A..B` como commits alcançáveis a partir de `B`, excluindo `A`; `A^..B` inclui `A`. “A partir de X” exclui X por padrão. Confirme se o usuário quer incluir o ponto de partida quando não estiver claro.
- Uma lista de hashes, intervalos e filtros explícitos forma a união das seleções; intervalos podem ser intercalados. Não inclua commits apenas porque aparecem entre dois itens selecionados. Se houver exclusões ou filtros que tornem a seleção ambígua, pergunte.
- Para seleções por data, confirme limites, fuso horário e se a data se refere ao autor ou ao committer quando isso não estiver especificado. Mostre os hashes e datas resolvidos antes de reescrever.
- “Todos os commits” refere-se ao histórico alcançável da branch indicada ou atual. Se houver várias branches e o pedido puder significar todas as referências, esclareça quais refs podem ser alteradas.
- Para refatorar mensagens, mostre cada assunto atual e sua proposta no formato Conventional Commits antes da reescrita. Só altere os commits selecionados; preserve conteúdo, autoria e mensagens não selecionadas sempre que possível.
- Reescrever um commit pode mudar os SHAs dos descendentes mesmo quando seu conteúdo e mensagem não mudam. Antes de executar, identifique branches e tags afetadas, commits publicados, merges e consequências no remoto; peça autorização explícita para reescritas de histórico publicado e eventual force-push.
- Se a seleção envolver commits de merge, refs compartilhadas, branches protegidas ou alterações de conteúdo (por exemplo, dividir ou reorganizar commits), descreva o plano e peça confirmação antes de executar. Nunca use `--allow-unrelated-histories` sem autorização explícita.
- Após a refatoração, confira os diffs finais, a árvore de trabalho, os pais dos commits, as mensagens e todas as refs afetadas. Para uma mera reescrita de mensagens, confirme que a árvore final de arquivos não mudou.

## Provedor, interface e sistema operacional

- A skill é agnóstica de UI: use Git e os remotes configurados como fonte de verdade; não presuma GitHub nem exija uma interface, CLI ou serviço específico.
- Identifique o provedor pelos URLs dos remotes e use apenas ferramentas disponíveis para aquele provedor. Trate pull request, merge request e termos equivalentes de forma funcionalmente equivalente.
- Respeite as regras de proteção, permissões e revisão do provedor. Não tente contorná-las por outra UI, API, credencial ou protocolo; se uma operação não estiver disponível, informe a limitação e peça a ação necessária ao usuário.
- Também é agnóstica de sistema operacional: prefira comandos Git portáveis, caminhos relativos e as ferramentas de edição disponíveis. Não presuma PowerShell, Bash, um gerenciador de credenciais ou uma sintaxe de caminhos específica.

## Criação de repositórios

- Crie repositórios somente quando o usuário solicitar explicitamente a criação. A solicitação autoriza iniciar o processo, mas não autoriza presumir nome, visibilidade, permissões ou enviar conteúdo sem as aprovações abaixo.
- Determine o provedor e o proprietário/namespace pelo pedido e pelo contexto. Se algum deles não estiver claro, pergunte. Use credenciais já configuradas sem exibi-las; nunca peça que o usuário cole tokens no chat nem os imprima em logs.
- Confira se o repositório já existe no provedor e no namespace escolhidos. Se existir, não o sobrescreva nem altere: mostre o resultado e pergunte se o usuário quer usar outro nome ou modificar o repositório existente.
- Antes da criação, pergunte os dados ausentes em uma única interação: nome do repositório, visibilidade suportada pelo provedor, conteúdo/skills iniciais, branch padrão e política de acesso. Sugira valores, mas não os escolha sem autorização.
- Se o usuário pedir para copiar a estrutura de um repositório de referência, consulte as configurações reais desse repositório: branches e branch padrão, regras de proteção, permissões de push/review, bypasses, colaboradores e estratégias de merge. Não deduza as regras apenas pelo nome `protected` ou por convenções do provedor.
- Apresente um resumo do plano antes de aplicar permissões: nome e visibilidade; branches `main` e `dev`; qual branch é protegida; exigência de PR/MR, revisões e resolução de threads; bloqueios de exclusão e force-push; papéis de proprietário, colaboradores e equipes; conteúdo inicial. Obtenha confirmação explícita desse plano, salvo quando o usuário já tiver aprovado exatamente os mesmos parâmetros.
- Ao criar um repositório com o perfil desta skill, use `main` como branch padrão e protegida: atualizações via PR/MR, zero aprovações obrigatórias, resolução de threads obrigatória, exclusão e force-push bloqueados; o proprietário pode atualizar somente via PR/MR. Mantenha `dev` sem proteção. O proprietário é o único administrador e não se adicionam colaboradores por inferência.
- Converta a política para o modelo de permissões e regras do provedor (por exemplo, branch protection, rulesets ou protected branches). Se alguma regra, como exigir PR/MR, bloquear force-push ou resolver threads, não tiver equivalente, explique a diferença e pergunte antes de enfraquecer a proteção.
- Prepare os arquivos localmente, confira-os e mostre os caminhos incluídos e a mensagem inicial completa no padrão Conventional Commits antes de publicar. Aguarde aprovação explícita dessa mensagem e do push. Não faça bootstrap remoto oculto nem use um commit automático do provedor que viole o formato.
- Quando a branch principal ainda não existir, inicialize-a com o conteúdo aprovado e crie `dev` a partir do mesmo histórico inicial. Aplique as proteções assim que as refs iniciais existirem; não contorne regras já ativas para inserir o bootstrap.
- Só depois da aprovação publique as branches e configure as regras. Verifique a visibilidade, branch padrão, refs `main`/`dev`, proteção efetiva, permissões e SHA remoto. Se uma etapa falhar, informe exatamente o estado parcial; não apresente a criação como concluída.

## Pull, merge e atualização de branches

- Não execute `git pull` às cegas. Primeiro faça fetch do remote correto e confira branch atual, upstream, estado local e commits remotos; depois integre explicitamente com merge, salvo instrução diferente do usuário.
- Para preparar uma branch diferente de `main` antes de push ou PR, atualize as referências remotas e faça merge da branch remota `main` do remote apropriado (normalmente `origin/main`) na branch de trabalho. Não use rebase como substituto. Se `main` já for ancestral da branch, não crie um merge vazio.
- Não faça merge de `main` nela mesma. Se a branch remota base não se chamar `main`, houver vários remotes plausíveis ou não for possível determinar qual é o base correto, pergunte.
- Se o merge apresentar conflitos, examine os dois lados e preserve as alterações de ambos quando possível. Não escolha silenciosamente um lado nem descarte conteúdo; pergunte quando a resolução correta não for evidente.
- Se os históricos não tiverem ancestral comum, pare e explique a consequência. Não use `--allow-unrelated-histories` sem autorização explícita.

## Push e pull requests

- Antes de cada push de uma branch diferente de `main`, faça fetch e integre a `main` remota por merge, como descrito acima. Revise o diff final, a lista de commits e as mensagens antes de pedir aprovação para publicar.
- Faça push normal, sem force. Force-push só pode ocorrer após autorização específica do usuário para a branch e o intervalo de histórico afetados; prefira `--force-with-lease` quando autorizado. Nunca force-push para contornar proteção.
- Crie, atualize ou faça merge de pull requests somente quando solicitado. Antes de criar ou atualizar um PR, verifique que a branch de trabalho está integrada com a `main` remota e que seu conteúdo/mensagens estão corretos. Se o PR exige publicar commits, peça aprovação explícita do push.
- Exclua uma branch remota somente quando o usuário pedir explicitamente; confira o nome e o SHA remoto imediatamente antes da exclusão.

## Verificação

Após cada operação, confira os refs e o estado do worktree. Após commits ou reescrita, confira as mensagens completas e confirme que não há `Co-authored-by`; após merge, confirme que `main` é ancestral da branch de trabalho; após push, confirme o SHA remoto e que a branch local está sincronizada.
