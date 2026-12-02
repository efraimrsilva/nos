# Estado atual — Angular v4.0.2 — 2026-12-01

**Resultado.** Amós 3:3 substitui o título do painel público da Conta, com “juntos” e “acordo” em tom terracota. Atlas sincronizado nas fichas 01 e 02. [Registro da entrega](registros/registro-v4.0.2-2026-12-01-imp-conta-fun-versiculo-inicial.md).

**Validação.** Conta e Atlas conferidos em Chrome via Playwright em 390 e 1280 pixels. Supabase local indisponível. Conferência da página pública com servidor direto do Angular.

**Continuidade.** DOCS_DIR docs. Branch main, base 214eb66. Contador 118 a partir do último valor registrado (117). Último marco de auditoria 100, próximo 200. Próxima fase planejada: inventariar comandos e saída de build para Nx e automação.

**Commit pendente.** Exibição de Amós 3:3 no painel inicial da Conta e no Atlas. Sugestão de mensagem: Atualiza o painel inicial da Conta com Amós 3:3. Publicação pendente.

**Ferramentas.** Superpowers para orientar o ajuste e a verificação. Angular e Chrome via Playwright para a conferência pública.

## Navegação e migração do Netlify — Angular v4.0.1 — 2026-11-26

**Resultado.** Cinco guias independentes do Núcleo no Angular e no Atlas. Conexões incorpora a prévia de perfis, com redirecionamento do caminho antigo. Faixa secundária e separadores removidos. [Registro](registros/registro-v4.0.1-2026-11-26-imp-navegacao-nucleo-fun-guias-independentes.md) · [Galeria](../wireframes/comparacoes/v4.0.1-2026-11-26-guias-nucleo-tela-38-tela-40-tela-44-tela-49-tela-55-tela-61/index.html).

**Validações recentes.** Tipos, build, dois cenários autenticados e verificadores da Visão global, MVP e Migração aprovados. Navegação em computador e celular conferida. Build com avisos de tamanho de estilos, sem bloqueio.

**Continuidade.** DOCS_DIR `docs`. Branch `main`, base `c4d4fea`. Contador 117 a partir de 116. Último marco de auditoria 100, próximo 200. Próxima fase planejada: inventariar comandos e saída de build para Nx e automação. Nenhum bloqueio local desta entrega.

**Ambiente local.** Em 26/11/2026, Angular já ativo em `127.0.0.1:4200` e Supabase em `127.0.0.1:54321`. A tela Conta carregou no Chrome. A conexão direta retornou HTTP 200 no aplicativo e na autenticação; o proxy retornou 503 ao intermediar a consulta local.

**Produção Netlify.** A v4.0.1 das guias foi confirmada publicada em `048b73a` ([deploy](https://app.netlify.com/projects/noslife/deploys/6b0893408aa2d07983b634be)). Runtime Next.js removido. Os dois nomes neutros foram cadastrados apenas em Production. Commit `4d9d8bf` publicado ([deploy](https://app.netlify.com/projects/noslife/deploys/6b089789ebfa3bad67664391)). Conta abriu, o arquivo público conferiu e as duas funções constam no painel. A sondagem HTTP direta das funções foi inconclusiva no navegador e não houve envio real. [Registro da migração](registros/registro-v4.0.1-2026-11-26-02-imp-netlify-fun-variaveis-angular.md).

**Git e publicação.** A migração do código está no commit `4d9d8bf`, verificado na main remota. As duas variáveis NEXT_PUBLIC_SUPABASE_* foram removidas após confirmação do usuário; zero registros legados e dois nomes neutros verificados no painel. Conta voltou a abrir com a opção Google após a exclusão. A versão do produto permanece 4.0.1.

**Ferramentas.** Superpowers, Context7, Angular, Playwright com Chrome instalado e Supabase local. A busca foi delimitada ao repositório; pesquisa avançada com Octocode foi dispensada.

## Fechamento da estabilização — Angular v4.0.0 — 2026-11-26

**Objetivo e resultado.** Fechar a migração Angular, os 16 passos de paridade de interface e a fase 1. Os três itens estão concluídos e validados por confirmação do usuário. A versão estável local está sincronizada nos manifestos, arquivos de trava de dependências e Atlas. [Registro do fechamento](registros/registro-v4.0.0-2026-11-26-imp-estabilizacao-web-fun-migracao-angular.md).

**Continuidade.** DOCS_DIR `docs`. Branch `main`, base `7685a7f`. Contador 112 a partir do último valor registrado (111). Último marco de auditoria 100, próximo 200. Próxima etapa planejada: inventariar scripts e saída do build para a fase 2 (Nx e automação). Nenhum bloqueio registrado para preparar o inventário.

**Validações recentes.** Guias Migração e MVP verificadas com Playwright e Chrome instalado. Versões, links novos e diff conferidos. O aceite funcional é o informado pelo usuário.

**Fechamento registrado no Git.** O objeto `c4d4fea` contém o Atlas, os manifestos e o registro da v4.0.0.

**Ferramentas.** Superpowers para orientação, revisão e verificação. Consultas de documentação técnica e pesquisa avançada de código foram dispensadas pelo escopo.

## Histórico da integração — Angular v4.0.0-alpha.33 — 2026-11-23

**Branch de trabalho.** A partir de 23/11/2026, trabalhar diretamente em `main`. A integração local avançou 18 commits até `c0f1e7d`. [Registro](registros/registro-v4.0.0-alpha.33-2026-11-23-imp-integracao-angular-fun-adocao-da-main.md).

**Voo dos vagalumes.** Angular e Atlas animam deslocamento e opacidade sem animar a posição de layout a cada quadro. Ganho de fluidez esperado. [Registro](registros/registro-v4.0.0-alpha.33-2026-11-23-imp-conta-fun-fluidez-dos-vagalumes.md).

**Conta no celular.** Boas-vindas acima do formulário, conferido em 390 px no Angular e no Atlas. Ajustes incluídos no commit `c0f1e7d`. [Registro](registros/registro-v4.0.0-alpha.32-2026-11-23-imp-conta-fun-boas-vindas-no-celular.md).

**Integração.** Abertura e visual da Conta pública de `47e8e1f` integrados às dez entregas recebidas até `39698e3`. Versão consolidada nos manifestos e no Atlas. [Registro](registros/registro-v4.0.0-alpha.31-2026-11-23-imp-integracao-angular-fun-sincronizacao-da-conta.md).

**Botão do Google.** Visual do Next.js restaurado na Conta Angular. A prévia local da porta 4200 foi iniciada com `NOS_ANGULAR_GOOGLE=1` e esta variável deve ser definida novamente ao reiniciar. A conferência visual não incluiu autenticação com o provedor. [Registro](registros/registro-v4.0.0-alpha.25-2026-11-23-imp-conta-fun-botao-google.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.25-2026-11-23-botao-google-tela-01-tela-02/index.html).

**Ajuste tipográfico.** As frases da Conta passaram de 16 para 17 px na configuração padrão. Conferência direta no Angular e no Atlas a 1440 px. [Registro](registros/registro-v4.0.0-alpha.24-2026-11-23-imp-conta-fun-fonte-das-frases.md).

**Conta local concluída.** Em /conta, formulário no topo, vagalumes ascendentes com trajetos sorteados, transição entre frases e barra com as três cores do Next.js. A abertura mantém a estrutura pública enquanto o roteador resolve o endereço. [Registro](registros/registro-v4.0.0-alpha.23-2026-11-23-imp-conta-fun-abertura-e-animacoes.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.23-2026-11-23-conta-tela-01-tela-02/index.html).

**Comparação local em 2026-11-23.** Angular em [Conta](http://127.0.0.1:4200/conta) e Next.js v3.11.1 em [Conta](http://127.0.0.1:3001/conta), no checkout separado `D:/Proj/nos-next-local` do commit `6e41268`. Ambos usam o Supabase local e responderam HTTP 200 em `/conta`. Para retomar, com o Supabase local ativo, execute `npm run dev` na pasta Angular e `npm run dev:supabase` na pasta Next.js.

**Continuidade.** DOCS_DIR `docs`. Branch `main`. Referência Angular integrada `c0f1e7d`. Contador 111 a partir do maior contador registrado nas linhas divergentes (107); os contadores das duas linhas não foram somados. Último marco de auditoria 100.

**Próximo passo.** Retomar as evidências hospedadas de sessão, confirmação, recuperação, fila e relato e ensaiar o retorno do deploy antes de liberar Nx. [Plano](planos/migracao-angular.md#ordem-de-implementação).

## Histórico da paridade 16 — Angular v4.0.0-alpha.30 — 2026-11-21

**Objetivo e escopo.** Paridade 16 nos recortes Início (13), resposta ao convite da Agenda (15) e Acordos móvel (18). Composições e diálogos sincronizados no Atlas, preservando serviços e permissões. [Registro](registros/registro-v4.0.0-alpha.30-2026-11-21-imp-paridade-angular-fun-revisao-transversal.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.30-2026-11-21-paridade-transversal-tela-13-tela-15-tela-18/index.html).

**Situação.** Recortes selecionados concluídos localmente. Tipos/build, 257 testes de banco, seis cenários autenticados e verificadores pertinentes do Atlas aprovados. Agenda retestada após ajuste final dos ícones em ambas as larguras; falha de inicialização do processo desktop superada por reteste. Galeria com 32 capturas. Autorrevisão e revisão independente estática; dois P2 de CSS corrigidos. A seleção não certifica revisão completa das 73 fichas nem estabilização hospedada.

**Decisões.** Angular e diálogos nativos existentes; sem biblioteca nova. No seu tempo é ilustrativo. Resposta individual da Agenda mantém a função de banco existente, erro explícito e confirmação antes de sucesso. Contratos de domínio preservados.

**Continuidade.** DOCS_DIR docs. Branch codex/migracao-angular, base 78b2a05. O objeto 78b2a05 contém o roteiro técnico e as decisões; pendência documental anterior encerrada. Contador 107 a partir de 106; último marco auditado 100. Superpowers, Context7 Angular 22, Playwright e Supabase local. Octocode não exposto; pesquisa avançada desnecessária. Nenhum segredo novo, migração remota ou publicação.

**Git.** Paridade transversal confirmada em `39698e3`.

**Próximo passo e bloqueios.** Concluir evidência hospedada de sessão, confirmação, recuperação, fila e relato; ensaiar retorno de deploy antes de liberar Nx. Sem bloqueio local identificado. Publicação deste conjunto não solicitada. [Plano](planos/migracao-angular.md#ordem-de-implementação) · [Contratos de modais](funcionalidades/modais-interface.md).

## Histórico da paridade 15 e planejamento

# Marco histórico — Angular v4.0.0-alpha.29 — 2026-11-21

**Paridade 15 local.** Conta autenticada, Aparência com nove composições, privacidade, indicação de notificações futuras, exclusão e suporte. Conta e menu incorporado usam os atalhos de vínculo com confirmação de encerramento para administradores. [Registro](registros/registro-v4.0.0-alpha.29-2026-11-20-imp-paridade-angular-fun-conta-privacidade-e-suporte.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.29-2026-11-20-paridade-conta-tela-66-tela-67-tela-68-tela-69-tela-70/index.html).

**Arquitetura.** [Stack e diretórios](../stack.md) inventaria a web ativa, o servidor atual e a estrutura proposta para Nx, NestJS e Capacitor. A página pública de Conta retornou Angular em consulta anônima, com sessão e integrações hospedadas ainda por conferir. [Registro documental](registros/registro-v4.0.0-alpha.29-2026-11-21-imp-documentacao-fun-stack-e-diretorios.md).

**Roteiro técnico.** Sete fases sincronizadas na stack, no [plano de migração](planos/migracao-angular.md#ordem-de-implementação) e na guia Migração. A etapa 13 da guia MVP leva aos aceites técnicos. PWA e Capacitor têm dependências próprias após estabilizar a web. [Registro da sincronização](registros/registro-v4.0.0-alpha.29-2026-11-21-imp-planejamento-fun-roteiro-tecnico-da-stack.md).

**Decisões aprovadas.** Piloto de leitura de Núcleo no NestJS, Supabase Auth mantido e WebSocket na resposta ao convite da Agenda. Expandir a atualização automática a todos os dados mutáveis. Orçamento permanente de R$ 0. PWA antes de Android e iOS. Busca pública e desktop adiados. [Registro das dez decisões](registros/registro-v4.0.0-alpha.29-2026-11-21-01-imp-planejamento-fun-decisoes-da-stack.md).

**Continuidade.** DOCS_DIR docs. Branch codex/migracao-angular, base bdf2c8f, que contém a documentação da stack e da estrutura de diretórios. Contador 106 a partir de 105. Último marco auditado 100. Superpowers e verificadores locais do Atlas. Unidade pronta para commit: roteiro técnico e decisões aprovadas na stack, migração e Atlas. Sugestão: docs: consolidar decisões da stack e etapas no Atlas.

**Próximo passo.** Selecionar os recortes da paridade visual 16, começando pela análise de Início, resposta a convite da Agenda e Acordos no celular, e preparar a conferência hospedada de sessão, fila e recebimento de relato. Liberar a fase Nx após evidência de estabilização e ensaio de retorno. [Guia Migração](../wireframes/atlas/index.html#migracao).

## Histórico da paridade 14

**Paridade 14 concluída localmente.** Telas 55–57 e 61–65. Capa e princípios ilustrativos do Manifesto. Cartão temporário da Ponte, etapas Intenção, Escuta e Pausa, limpeza com foco e saída para a Agenda. Revisão e compartilhamento do Manifesto, envio, agendamento pela Ponte e acompanhamento seguem planejados. [Registro](registros/registro-v4.0.0-alpha.28-2026-11-20-imp-paridade-angular-fun-manifesto-e-ponte.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.28-2026-11-20-paridade-manifesto-ponte-tela-55-tela-56-tela-57-tela-61-tela-62-tela-63-tela-64-tela-65/index.html).

**Escopo e validação.** NucleusPreview, Atlas, Playwright e manifestos. Tipos, build, percurso autenticado em computador e celular, Migração, Visão global e demonstração offline. Rascunho apenas na tela, com descarte na navegação. Reutilizados o controle de vínculo e o serviço de leitura existentes.


## Histórico da paridade 13

# Estado atual — Angular v4.0.0-alpha.27 — 2026-11-20

**Paridade 13 concluída localmente.** Telas 44–54. As prévias de Conexões e Perfis afetivos têm cartões de pessoas fictícias. Temas, datas de exemplo e diálogo acompanham a seleção. As fichas mantêm o planejamento de edição, vínculos e visibilidade. [Registro](registros/registro-v4.0.0-alpha.27-2026-11-20-imp-paridade-angular-fun-conexoes-e-perfis.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.27-2026-11-20-paridade-conexoes-perfis-tela-44-tela-45-tela-46-tela-47-tela-48-tela-49-tela-50-tela-51-tela-52-tela-53-tela-54/index.html).

**Escopo e validação.** NucleusPreview, Atlas, Playwright e manifestos. Tipos, build, jornadas autenticadas em computador e celular, seletores e diálogo offline, Visão global e guia Migração. Dados de exemplo, vínculo existente e rotas preservados.

**Continuidade.** DOCS_DIR docs. Branch codex/migracao-angular, base 96d5b7d. Contador 101 a partir de 100. Último marco auditado 100. Superpowers, Playwright e referência Context7 Angular 22 da entrega anterior continuam aplicáveis. Sem dependência nova ou pesquisa avançada. Autorrevisão. Paridade 13 incluída no commit 3f8bd52.

**Próximo passo.** Paridade 14, Manifesto e Ponte do Nós. A entrega 13 permanece local. [Guia Migração](../wireframes/atlas/index.html#migracao).

## Histórico da paridade 12

# Estado atual — Angular v4.0.0-alpha.26 — 2026-11-20

**Paridade 12 concluída localmente.** Telas 38–43. Jardim ilustrativo com seleção de temas. Memórias com cartões, filtro e detalhe da seleção. Marcos, galeria e gratidão seguem planejados. [Registro](registros/registro-v4.0.0-alpha.26-2026-11-20-imp-paridade-angular-fun-arvore-e-memorias.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.26-2026-11-20-paridade-arvore-memorias-tela-38-tela-39-tela-40-tela-41-tela-42-tela-43/index.html).

**Escopo e validação.** NucleusPreview, estilos, teste autenticado em tests/angular/nuclei.spec.mjs, Atlas e manifestos. Tipos, build, cenários Playwright antes/depois em computador e celular, guia Migração e Visão global, seletores e diálogo offline. Autorrevisão. As regras de vínculo e os serviços de dados foram preservados. Nenhuma dependência nova.

**Continuidade.** DOCS_DIR docs. Branch codex/migracao-angular, base d433b97. Contador 100, a partir de 99. Marco auditado 100, preservando a origem e as lacunas anteriores. Over-engineering baixo no recorte. Reutilizados componentes, seletores, auxílio visual e diálogo nativo. O Atlas offline tem uma cópia pequena dos exemplos: conferir equivalência quando editar textos ou filtros. Evitar uma camada de geração enquanto não houver demanda em outras áreas. Superpowers e Playwright aplicados. Reaproveitada referência Angular 22 consultada no Context7, sem API adicional ou pesquisa avançada de dependências.

**Git:** paridade 12 incluída no commit 96d5b7d.

**Próximo passo.** Paridade 13, Conexões e perfis nas Telas 44–54. [Guia Migração](../wireframes/atlas/index.html#migracao).

## Histórico da paridade 11

# Estado atual — Angular v4.0.0-alpha.25 — 2026-11-20

**Paridade 11 concluída localmente.** Telas 30–37. Termos vigentes, histórico por versão e revisão com cancelamento explícito. Encerramento preserva histórico. Agendamento, pós-evento e promoção para Essência permanecem planejados. Nossa Essência continua como diálogo informativo. [Registro](registros/registro-v4.0.0-alpha.25-2026-11-20-imp-paridade-angular-fun-termos-e-versoes.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.25-2026-11-20-paridade-termos-tela-30-tela-31-tela-32-tela-33-tela-34-tela-35-tela-36-tela-37/index.html).

**Escopo, arquivos e validação.** Templates e estilos em apps/web/src/app/agreements, Playwright em tests/angular/nuclei.spec.mjs, Atlas e manifestos. Conferência em duas larguras, tipos, build, 257 verificações do banco local, MVP de Hábitos e guia Migração.

**Continuidade.** DOCS_DIR docs. Branch codex/migracao-angular, base 78ee422. Contador 99, a partir de 98. Último marco registrado 100 preservado. Superpowers, Playwright e Supabase local. Context7 Angular 22 consultado anteriormente para o padrão mantido; pesquisa avançada de dependências desnecessária. Autorrevisão. Sem bloqueios. Paridade 11 incluída no commit d433b97.

**Próximo passo.** Paridade visual 12, Árvore e Memórias, Telas 38–43. A entrega 11 permanece local. [Guia Migração](../wireframes/atlas/index.html#migracao).

## Histórico da paridade 10

# Estado atual — Angular v4.0.0-alpha.24 — 2026-11-20

**Paridade 10 concluída localmente.** Telas 24–29: detalhe com termos e ações por situação, linha do tempo, registro de momento com cartões de humor e aviso de visibilidade, gestão com cancelamento explícito e indicação de datas ausentes no legado. Reflexões da Tela 26 permanecem planejadas. [Registro](registros/registro-v4.0.0-alpha.24-2026-11-20-imp-paridade-angular-fun-ciclo-de-habitos.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.24-2026-11-20-paridade-habitos-tela-24-tela-25-tela-26-tela-27-tela-28-tela-29/index.html).

**Critérios e arquivos.** Componentes em apps/web/src/app/agreements, jornada autenticada em tests/angular/nuclei.spec.mjs, Atlas e manifestos. Preservados aceite da versão atual, autorização administrativa, histórico, rotas e serviços. Tipos, build, quatro verificações Playwright em duas larguras, 257 testes de banco local, MVP de Hábitos e guia Migração.

**Continuidade.** DOCS_DIR docs. Branch codex/migracao-angular, base 51284a0. Contador 98, a partir de 97. Último marco registrado 100 preservado. Superpowers, Playwright e Supabase local. Referência Angular 22 da consulta Context7 anterior ainda aplicável. Sem pesquisa avançada de dependências nesta entrega. Sem bloqueio. Paridade 10 incluída no commit 78ee422.

**Próximo passo.** Paridade visual 11, termos, versões e esboços nas Telas 30–37. Entrega 10 local. [Guia Migração](../wireframes/atlas/index.html#migracao).

## Histórico da paridade 09

# Estado atual — Angular v4.0.0-alpha.23 — 2026-11-20

**Paridade 09 concluída localmente.** Telas 18, 22 e 23: cartões com descrição e estado, colunas e contexto em Painéis, formulário e conferência com orientação de consentimento. Publicação e respostas continuam individuais. [Registro](registros/registro-v4.0.0-alpha.23-2026-11-20-imp-paridade-angular-fun-acordos-e-participacao.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.23-2026-11-20-paridade-acordos-tela-18-tela-22-tela-23/index.html).

**Escopo e critérios.** Lista no computador/celular, busca, edição/conferência sem escrita, envio sem aceite automático, resposta por versão, cancelamento e retorno de foco. Serviços e banco preservados. Telas 19–21 e Essência continuam planejadas.

**Arquivos e validação.** Componentes em `apps/web/src/app/agreements/`, teste em `tests/angular/nuclei.spec.mjs`, manifestos e Atlas. Tipos/build, jornadas autenticadas de proposta e ciclo em duas larguras, 257 verificações locais de banco e verificadores do Atlas. Autorrevisão e revisão independente; observação de CSS corrigida. Evidências e limitações no registro.

**Continuidade.** DOCS_DIR `docs`. Branch `codex/migracao-angular`, base `aaa6d0d`. Contador 97, a partir de 96; último marco registrado 100 preservado, sem estimar lacunas anteriores. Superpowers e skill Supabase aplicadas; Context7 linha Angular 22 consultado, revisão 22.2 não indexada. Octocode MCP não exposto e pesquisa avançada desnecessária. Docker/Supabase local recuperados; nenhum reset ou migração remota. Sem bloqueio de entrega.

**Git:** paridade 09 confirmada no objeto `51284a0`. Pendência anterior encerrada.

**Próximo passo executável:** paridade visual 10, detalhe, momento e gestão do ciclo de Hábitos (Telas 24–29), seguindo o [mapa de fontes](planos/paridade-angular-fontes.md). [Guia Migração](../wireframes/atlas/index.html#migracao). A versão local não comprova a versão em produção.

## Histórico anterior

# Estado atual — Angular v4.0.0-alpha.22 — 2026-11-19

**Paridade 08 concluída localmente.** Telas 15, 16 e 17. Os diálogos de eventos agrupam os horários e o fuso, indicam o campo inválido e permitem cancelar com retorno ao acionador. O diálogo de remoção segue separado e exige confirmação explícita. [Registro](registros/registro-v4.0.0-alpha.22-2026-11-19-imp-paridade-angular-fun-gestao-de-eventos.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.22-2026-11-19-paridade-eventos-tela-15-tela-16-tela-17/index.html).

**Validações.** Tipos, build, percurso autenticado em computador e celular, 257 verificações do banco local, quatro rotinas de concorrência e verificadores da Agenda e da guia Migração no Atlas. O Docker Desktop foi iniciado para recuperar o ambiente local.

**Continuidade.** DOCS_DIR `docs`. Branch `codex/migracao-angular`, base `614ba95`. Contador 96, a partir de 95. Último marco registrado 100, preservado do histórico. Ferramentas: Superpowers, Context7 Angular 22, Playwright e Supabase local. Entrega 08 confirmada no objeto Git `aaa6d0d`; pendência anterior encerrada.

**Próximo passo.** Paridade visual 09, Acordos, lista, proposta e participação. A v4.0.0-alpha.22 permanece local. [Guia Migração](../wireframes/atlas/index.html#migracao).

## Histórico da paridade 07

**Paridade 07 concluída localmente.** Telas 14 e 15. A Agenda reorganiza os seletores de mês e ano, apresenta data, fuso e participantes no detalhe e destaca a resposta própria confirmada. A lista móvel e a grade semanal consultam a mesma página. [Registro](registros/registro-v4.0.0-alpha.21-2026-11-19-imp-paridade-angular-fun-consulta-e-presenca-na-agenda.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.21-2026-11-19-paridade-agenda-tela-14-tela-15/index.html).

**Git.** A entrega 07 está incluída no commit `614ba95`.

**Próximo passo.** Paridade visual 08, criação, edição e remoção na Agenda. A v4.0.0-alpha.21 está local. [Guia Migração](../wireframes/atlas/index.html#migracao).

## Histórico da paridade 06

**Paridade visual 06 concluída localmente.** Telas 12, 13, 71 e 73 com cartões de Núcleos, emblemas de papel, resumo do Início e participação. A tela de saída ganhou o acesso à preferência de autoria. [Registro](registros/registro-v4.0.0-alpha.20-2026-11-19-imp-paridade-angular-fun-nucleos-e-participacao.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.20-2026-11-19-paridade-nucleos-tela-12-tela-13-tela-71-tela-73/index.html).

**Verificações.** Build e tipos Angular, seis testes Playwright autenticados em computador e celular, 257 testes de banco local e verificadores do Atlas. Testes cobriram atualização de identidade entre sessões, rascunho mantido, nomeação com aceite, saída e encerramento. A primeira execução de referência não encontrou a mensagem de nome atualizado no celular. O recorte atualizado passou nos dois dispositivos.

**Git.** A entrega 06 está incluída no commit `13c0845`.

**Próximo passo.** Paridade 07, Agenda, consulta e presença. Comparar mês, semana, lista móvel, detalhes e respostas com a referência Next.js. A v4.0.0-alpha.20 está local. [Mapa de fontes](planos/paridade-angular-fontes.md).

## Histórico da paridade 05

**Paridade 05 concluída localmente.** As Telas 10, 11, 58 e 59 receberam os cartões, o realce de propósito, a apresentação do código e a composição da gestão. Formato inválido associa a mensagem ao campo e devolve o foco. Aceite, geração e revogação mantêm as permissões do Supabase. [Registro](registros/registro-v4.0.0-alpha.19-2026-11-19-imp-paridade-angular-fun-convites.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.19-2026-11-19-paridade-convites-tela-10-tela-11-tela-58-tela-59/index.html).

**Git.** A entrega 05 está incluída no commit `24929b3`.

**Próximo passo.** Paridade visual 06. Comparar Seus Núcleos, Início e participação com a referência Next.js, incluindo vazio, permissões e diálogos. A v4.0.0-alpha.19 está local. [Mapa de fontes](planos/paridade-angular-fontes.md).

**Última validação.** Tipos, build, Playwright autenticado em computador e celular, 257 verificações do banco local e verificadores do Atlas aprovados. Compartilhamento pelo seletor nativo do sistema permanece sem verificação.

## Histórico da entrega anterior

**Paridade visual 04 concluída localmente.** Telas 06–09 com cartões, indicador de etapas, edição e revisão do rascunho e convite inicial opcional. Critérios verificados: tipo mantido ao voltar da Tela 08, nome e propósito mantidos ao editar a conferência, criação única após perda da resposta e abertura do Núcleo ao adiar o convite. [Registro da entrega](registros/registro-v4.0.0-alpha.18-2026-11-19-imp-paridade-angular-fun-criacao-de-nucleo.md) · [Galeria](../wireframes/comparacoes/v4.0.0-alpha.18-2026-11-19-paridade-comecar-tela-06-tela-07-tela-08-tela-09/index.html).

**Arquivos e decisões.** Angular em `apps/web/src/app/nuclei/`, convite inicial em `apps/web/src/app/invitations/initial-invitation.ts` e guias/fichas em [Atlas vivo](../wireframes/atlas/index.html#migracao). O formulário mantém os textos em memória durante a conferência. O tipo permanece na URL. A gravação continua usando a operação de criação única já existente no Supabase, mantendo o vínculo de administrador.

**Verificações desta entrega.** Tipos e build Angular aprovados. Quatro testes Playwright autenticados, cobrindo criação e convites em computador e celular, e 257 verificações de banco local passaram. Atlas com simulação de campos, foco, edição e convite em 1440 e 390 pixels. As quatro pastas locais antigas de build do Next.js foram movidas para `arquivo/nextjs-local/`, ignorada pelo Git. O arquivo estético continua em [arquivo/nextjs](../../arquivo/nextjs/README.md).

**Git.** A entrega 04 está incluída no commit `c1eb035`.

**Próximo passo executável.** Paridade visual 05, Telas 10, 11, 58 e 59. Comparar entrada por código, aceite explícito, compartilhar/copiar, estado do serviço e gestão por papel com o [mapa de código Next.js](planos/paridade-angular-fontes.md). A v4.0.0-alpha.18 permanece local. O usuário confirmou o login no Angular em produção. Renovação de sessão e envios oficiais permanecem sem nova verificação.

**Produção A13:** Angular v4.0.0-alpha.16 publicado pelo Netlify no deploy `6aff4acac5b6a7d7da2938a9` a partir de `main@6e41268`. Rotas diretas Angular, configuração pública, resposta 404 da API desconhecida e 401 dos dois receptores sem autorização confirmados no domínio principal. O deploy Next.js `6af77e4a9a6348f87af8b9e1` (`604a142`) permanece como retorno. As quatro migrações obrigatórias estão registradas no Supabase hospedado, com permissões verificadas e assinaturas legadas preservadas. Sessão real e entrega de e-mails no domínio público seguem sem comprovação específica.

**A14 — isolamento publicado:** main@e67cdae. O domínio público serviu o mesmo bundle Angular da compilação local, com rotas diretas, marca e respostas das integrações verificadas. Código Angular, regras de domínio, ativos e integrações estão em `apps/web`. O [arquivo visual](../../arquivo/nextjs/README.md) preserva estilos, marca e referências Next.js. O código executável antigo é recuperável pelo Git. [Registro da virada e do isolamento](registros/registro-v4.0.0-alpha.17-2026-11-19-imp-isolamento-angular-fun-arquivo-visual-nextjs.md).

## Referências históricas da preparação da virada


**Decisão inicial de arquitetura:** Angular + TypeScript, Tailwind CSS, NestJS, PostgreSQL / Supabase, Capacitor, WebSocket e monorepo Nx. JWT próprio ou Supabase Auth e Vitest ou Jest são escolhas em aberto. Playwright continua como ferramenta de testes de navegador. A definição orienta a evolução da linha Angular. A [stack de destino e a situação de cada camada](planos/migracao-angular.md#stack-de-destino) são a referência vigente. A avaliação de NestJS de 07/11 fica como histórico.

**Objetivo:** Angular na web de computador e celular. Após a virada, empacotar a interface com Capacitor no Android e depois no iOS. A01–A11 verificadas. A12 tem rascunho hospedado com login confirmado pelo usuário e fila testada localmente. A13 tem recorte local de compatibilidade dos caminhos e transporte de produção, com publicação adiada a pedido do usuário.

**Ordem aprovada:** priorizar A13 (virada pública), concluir A14 (arquivamento do Next.js) após confirmar o Angular público e retomar então a paridade visual no passo 04. As verificações funcionais de sessão, permissões, gravações e integrações continuam sendo critérios da virada.

**A13 em preparação:** compilação Angular de produção concluída em pasta temporária. A saída local contém a configuração pública do Supabase, regras de rotas e cabeçalhos. As duas funções de integração foram empacotadas e responderam 405 com `no-store` em verificação local. O painel Netlify confirmou builds automáticas reativadas, com produção em `main`, e identificou o deploy Next.js `6af77e4a9a6348f87af8b9e1` (`main@604a142`) ainda publicado, referência de retorno. O painel funciona pelo navegador, enquanto o conector ainda pede reautenticação. As variáveis de produção do site atual existem no Netlify. A configuração Angular preparada reaproveita esse conjunto aprovado apenas em produção, sem copiar segredos. O Supabase hospedado `nos-dev` tem as quatro migrações pendentes: `20261115162000`, `20261115162100`, `20261115182000`, `20261115182500`. A fila já aponta para a origem canônica e tem segredo configurado no Vault; falta comprovar correspondência com a função Angular. Nenhuma alteração remota aplicada.

**Próximo passo da A13:** validar a prévia Angular da branch pelo GitHub, habilitar o transporte oficial no contexto de produção e comprovar sessão, envios e retorno. Rever a recuperação do banco antes de aplicar as quatro migrações compatíveis. Promover a revisão à `main` somente após confirmar que as rotas críticas funcionam. A14 e a paridade visual seguem na ordem aprovada. [Registro da preparação pelo GitHub](registros/registro-v4.0.0-alpha.16-2026-11-19-imp-build-angular-fun-virada-netlify.md).

**Base e Git:** DOCS_DIR `docs`. Branch `codex/migracao-angular`, base `295a231` para a atualização documental. O objeto `856f873` contém o registro da confirmação manual do login na prévia. A preparação da A13 consta no commit `fef30b5`. O commit `6a73da9` contém os passos 01 e 02. O commit `6c036a3` contém a estrutura do passo 03. A base Tailwind, a entrada, os controles incorporados e o lembrete estão no commit `295a231`.

**Netlify, referência da A12:** rascunho `6afbcf907b3227096c6e364b`, contexto `deploy-preview`, estado `ready`. Acesso pela CLI autorizado pelo usuário. O domínio principal conservou a publicação `6af77e4a9a6348f87af8b9e1`, com Next.js em `/conta`. A prévia usa a configuração pública do Supabase existente com Google desativado e sem credenciais de envio configuradas. [Abrir rascunho](https://6afbcf907b3227096c6e364b--noslife.netlify.app/conta).

**Verificação da A12:** páginas e retornos diretos, ausência de sessão, cabeçalhos e rotas de API conferidos no rascunho. Chromium em 1440 e 390 pixels. No Supabase local isolado, 23 migrações, 257 verificações de banco e percurso cadastro, fila, falha, nova tentativa, captura e repetição comprovados. 15 testes de adaptadores passaram. A instância de ensaio foi removida e o ambiente de desenvolvimento foi preservado. Nenhuma migração remota aplicada.

**Verificação da A13 local:** 32 caminhos abertos em 1440 e 390 pixels. Playwright com 21 aprovados e três ignorados. 19 testes Node de integrações aprovados. Tipos e builds Next.js e Angular aprovados. As duas funções foram empacotadas e importadas localmente. Guia Migração do Atlas conferida. Context7 e documentação oficial Netlify consultados. Sem aplicação de migrações remotas, envios oficiais ou publicação.

**Retorno manual:** Foi confirmado o funcionamento do e-mail de recuperação de senha mas o envio de relatos de problema ainda não funciona. Ambiente, versão e detalhes da falha não foram informados. O reteste dos relatos foi adiado a pedido do usuário. [Resultados relatados](testes-caixa-preta/resultados.md).

**Paridade visual:** código Next.js v3.11.1 é a referência primária. [Mapa de arquivos](planos/paridade-angular-fontes.md). Passos 01–03 validados na prévia local. No passo 03, a assistência mantém as rotas existentes e os controles de participação ficam no Núcleo. Próximo passo: começar o passo 04 (Telas 06–09) comparando escolha, tipo, propósito, conferência e rascunho com o código Next.js. [Registro](registros/registro-v4.0.0-alpha.16-2026-11-17-imp-estrutura-angular-fun-perfil-mais-e-suporte.md).

**Validação do passo 03:** tipos e build Angular aprovados. Trinta e três verificações Playwright passaram em duas execuções, incluindo envio em Supabase descartável com a migração de limite. Uma omissão prevista no desktop. Atlas e galeria conferidos. O banco de desenvolvimento continua sem a função de limite.

**Ferramentas:** Superpowers, Context7 Angular 22, Git, Tailwind 4 e Playwright Chromium com Supabase local. Busca de referências conhecidas por Git e rg. Nenhuma dependência nova.

**Limite e próximo passo para a virada:** Antes da virada, comprovar renovação de sessão, envio e fila hospedados e retorno em ambiente isolado. Reconfirmar as quatro migrações do [registro da A13](registros/registro-v4.0.0-alpha.11-2026-11-17-imp-preparacao-angular-fun-transporte-e-paridade.md) no destino antes de qualquer aplicação. Preparar a candidata após essas provas, conforme o [roteiro](../../apps/web/netlify/README.md).

**Continuidade Git:** documentação da stack, reorganização da pasta docs e roteiro de migração incluídos no objeto fbfb2a1. Virada em 6e41268 e isolamento em e67cdae. Contador 91 conclusões acompanhadas e último marco de auditoria registrado 100. As conclusões anteriores sem registro no contador não foram estimadas.

**Validação desta atualização:** guia Migração conferida com Playwright em 1440 e 390 pixels. As quatro fases ficam na seção Implementação após a paridade, depois do passo visual 16. A13 e A14 voltaram à lista principal, após A12, com atalhos na fase 1. A ordem e a cobertura das 73 fichas foram conferidas. Versões preservadas. Próximo passo executável: paridade visual 04 (Telas 06–09). As fases após A14 seguem planejadas.

**Índice:** [Perfil, Mais e lembrete](registros/registro-v4.0.0-alpha.16-2026-11-17-imp-estrutura-angular-fun-perfil-mais-e-suporte.md) · [Base Tailwind e entrada](registros/registro-v4.0.0-alpha.15-2026-11-17-imp-paridade-angular-fun-tailwind-e-entrada.md) · [Preparação local da A13](registros/registro-v4.0.0-alpha.11-2026-11-17-imp-preparacao-angular-fun-transporte-e-paridade.md) · [Registro do ensaio](registros/registro-v4.0.0-alpha.10-2026-11-17-imp-ensaio-angular-fun-rascunho-netlify-e-fila.md) · [Plano de migração](planos/migracao-angular.md) · [Guia Migração](../wireframes/atlas/index.html#migracao) · [Roteiro de ensaio](../../apps/web/netlify/README.md) · [Validação A10–A12 anterior](registros/registro-v4.0.0-alpha.10-2026-11-17-imp-validacao-angular-fun-conta-navegacao-e-integracoes.md).

- [Registro da decisão inicial de stack](historico.md#registro-da-stack-de-destino).

---

# Publicação concluída e avaliação de sincronização — v3.11.0 — 2026-11-07

**Resultado:** mudanças publicadas na main do GitHub e em produção. Commit visual f21663cd2dd49e71503db69ad6e6303c7c8f7b85 e funcional d4cd65b8f0a3a2a6c96626762c1eb1f3a801ddba conferidos nos objetos Git e na referência remota. Netlify Published do funcional, deploy6aeed364ac597f3f225db7bb,42s. Site Conta HTTP200, CSS novo servido e /nucleos sem sessão HTTP307. DOCS_DIR docs; versão3.11.0; main.

**Banco:** migração20261107100000_profile_identity_sync aplicada e registrada transacionalmente no Supabase hospedado nos-dev/pyvohqgcwkcfzbtkmbvx ANTES do frontend. Função, execute authenticated/anon, definer e search_path vazio conferidos. Sem alterações em dados de usuários ou novas contas de teste nesta publicação.

**Verificações econômicas:** reutilizados8 testes autenticados,23 SQL, tipos/build/revisões aprovados na implementação; nenhum novo build/suíte local nesta publicação. Somente diff/staging, metadados/permissões, build obrigatório da hospedagem e checagem pública. Sem novo fluxo autenticado online; evidência E2E permanece local. Mudanças e testes visuais anteriores preservados.

**Avaliação adicional atendida:** recomendar manter Next.js/Supabase e avaliar Realtime Broadcast privado para novas sincronizações. NestJS adiado até requisito concreto de API/serviço independente, workers ou coordenação de integrações. Estudo documental, sem instalação/protótipo/benchmark ou mudança de arquitetura. Não foi prometido custo menor ou escala medida. Próximo passo executável, quando solicitado: definir um fluxo e seus destinatários, medir demanda/latência e planejar canal privado com reconciliação.

**Ferramentas/limites:** conectores Supabase/Netlify indisponíveis; API oficial Supabase com credencial CLI somente em memória, painel Netlify pelo navegador e HTTP público permitiram concluir. Context7 e documentação primária usados na avaliação. Octocode não exposto e sem pesquisa avançada necessária. Nenhuma credencial publicada.

**Git/continuidade:** unidades visuais e funcionais já commitadas e publicadas, sem pendência dessas unidades. Fechamento documental e avaliação incluídos no commit desta conclusão, com [skip netlify] por não alterar o produto. Não gerar outro commit apenas pelo registro. Contador58 conclusões acompanhadas; lacuna histórica e último marco100 preservados. Avaliação adicional veio como direcionamento desta mesma solicitação, sem contagem duplicada.

**Índice:** [Publicação](registros/registro-v3.11.0-2026-11-07-imp-publicacao-fun-nucleos-perfis.md) · [Avaliação NestJS](registros/registro-v3.11.0-2026-11-07-imp-avaliacao-arquitetura-fun-sincronizacao-nestjs.md) · [Implementação](registros/registro-v3.11.0-2026-11-07-imp-sincronizacao-fun-nomes-perfil-compartilhados.md) · [Contrato](funcionalidades/nome-perfil.md). Checkpoints abaixo históricos.

---

# Sincronização periódica dos nomes de perfil — v3.11.0 — 2026-11-07

**Objetivo/escopo:** nome alterado em Dados da conta chega às outras sessões dos integrantes dos Núcleos comuns sem reload manual. Critérios atendidos localmente: lista/iniciais e detalhes já abertos atualizam; modais/rascunhos permanecem; comparação restrita aos vínculos atuais e recuperação após falha. Sem novo modal, biblioteca ou temporizador.

**DOCS_DIR:** docs. Versão atual3.11.0 MINOR nos manifestos/Atlas. Branch main, base3b4dbff; publicação não realizada nesta tarefa. Mudanças visuais preexistentes3.10.4–3.10.6 preservadas.

**Implementação/decisões:** get_nucleus_identity_version sem argumentos usa auth.uid; função stable/definer com search_path vazio e execute apenas authenticated. Núcleos autorizados e nomes atuais de integrantes compartilhados viram resumo MD5 ordenado; só detector de mudança, não autorização/anonimização. Não inclui e-mails/tema/outros metadados. Leitor identity-version.ts usa uma RPC em vez da paginação antiga. Polling3s já existente mantém pausa oculto/offline, retorno online e router.refresh sem reload integral; falhas preservam dados. Salvar perfil não ganhou escrita/trigger adicional.

**Arquivos principais:** supabase/migrations/20261107100000_profile_identity_sync.sql; supabase/tests/profile_identity_sync.sql; src/features/nuclei/identity-version.ts; comentário do componente nucleus-identity-sync.tsx; tests/authenticated/profile-name-sync.spec.ts; fichas/Atlas/MVP e contratos nome-perfil, organizacao-nucleo e modais-interface.

**Validação:** regressão anterior falhou com nome antigo no diálogo. Depois,8 testes autenticados (2 novos+6 regressões) desktop/mobile aprovados;10 SQL novos+13 existentes aprovados no contêiner local, transações revertidas. Tipos e build final Webpack3.11.0 aprovados; revisão independente e autorrevisão sem bloqueantes. Galeria19 capturas: Atlas antes/depois e aplicativo real com contas descartáveis. Antes do aplicativo somente desktop; mobile anterior não fabricado. Sem Safari/dispositivo físico. Logs de falha/limpeza nos testes não impediram aprovação.

**Operação/bloqueios:** implementação local concluída, migração específica aplicada e registrada somente LOCALMENTE. Aplicar migração hospedada ANTES do frontend: RPC ausente preserva tela, mas suspende também a sincronização anterior de nome/propósito. Reverter frontend antes de remover a função se necessário; sem transformação de dados existentes. Sem commit/push/deploy ou migração remota nesta solicitação. Próximo passo executável: publicação coordenada de banco/frontend quando solicitada.

**Ferramentas:** Superpowers pertinentes, Context7 Next16.2.9 confirmado no guia instalado16.3.6 e RPC supabase-js2.117.2; Supabase/Postgres e revisão independente aplicados. Octocode não exposto; sem pesquisa avançada entre repositórios/pacotes. Ferramentas existentes preservadas. Plano simples dispensou nova biblioteca/Realtime.

**Git/contador:** conjunto antigo confirmado em3b4dbff. Duas unidades pendentes, a manter separadas: ajustes visuais3.10.4–3.10.6 (style(nucleos): ajustar cores e contorno interativo dos cartões); sincronização de nomes3.11.0 (feat(perfil): sincronizar nomes entre sessões dos núcleos). Nenhum commit criado nesta tarefa. Contador57 conclusões acompanhadas, lacuna histórica e último marco100 preservados.

**Índice:** [Registro](registros/registro-v3.11.0-2026-11-07-imp-sincronizacao-fun-nomes-perfil-compartilhados.md) · [Plano](planos/sincronizacao-nomes-perfil.md) · [Perfil](funcionalidades/nome-perfil.md) · [Organização](funcionalidades/organizacao-nucleo.md) · [Modais](funcionalidades/modais-interface.md) · [MVP](planos/mvp.md) · [Galeria](../wireframes/comparacoes/v3.11.0-2026-11-07-nomes-perfil-tela-12-tela-13-tela-66/index.html). Checkpoints abaixo históricos.

---

# Resumo de participação e acordos por Núcleo — v3.10.6 — 2026-11-07

**Objetivo/escopo:** Home com emblema verde sem escudo para participante; cartões Seus Núcleos com papel próprio e total exato de acordos ativos. Critérios: status active por Núcleo, zero/singular/plural, independência do aceite, permissões preservadas e layouts acessíveis. Concluído e validado localmente.

**DOCS_DIR:** docs. Branch main; base3b4dbff. Versão atual3.10.6 nos manifestos e Atlas; produção não alterada nesta tarefa. Sem nova migração/dependência/modal.

**Decisões/arquivos:** NucleusRoleBadge compartilhado; texto verde fixo #1B8044 em todos os9 temas; fundo compartilhado com o administrativo. RPC existente identifica vínculo próprio; HEAD exact seleciona id e filtra nucleus_id/status, respeitando concessões por coluna/RLS. Páginas /nucleos e /nucleos/[id], layout-system.css e Atlas12/13 sincronizados; contrato navegacao-sessao atualizado. Não confundir total ativo do Núcleo com participação individual no acordo.

**Ajuste vigente3.10.6:** contorno neutro em repouso; cor do papel somente hover/active/focus-visible.3px visuais (borda1px+sombra interna2px), sem deslocar conteúdo. Chromium com CSS real isolado confirmou2 papéis/9 temas/mouse1440 e touch390, pressão e retorno ao neutro; Atlas desktop/mobile confirmado. Teste existente ajustado; sem nova suíte/build por estilo pontual. [Registro](registros/registro-v3.10.6-2026-11-07-imp-cartoes-nucleos-fun-contorno-interativo-3px.md).

**Ajuste anterior3.10.5:** contorno do cartão acompanha o emblema: administrativo usa a cor administrativa do tema, participante #1B8044 em todos os temas. Hover preservado. Conferidos2 papéis/9 temas/1440 e390px com CSS real isolado; Atlas desktop/mobile aprovado. Sem nova suíte/build por estilo pontual. [Registro](registros/registro-v3.10.5-2026-11-07-imp-cartoes-nucleos-fun-contorno-por-papel.md).

**Ajuste anterior3.10.4:** verde ligeiramente mais claro: #1B8044, idêntico nos9 temas; fundo compartilhado/sem escudo preservados. Chromium com CSS real em renderização isolada confirmou cor e fundo nos9 temas. Teste existente atualizado; sem nova suíte/build por estilo pontual. [Registro](registros/registro-v3.10.4-2026-11-07-imp-emblema-participante-fun-verde-mais-claro.md).

**Ajuste anterior3.10.3:** letra do participante fixada em #16703A nos9 temas, por pedido explícito do usuário; sem variação nos temas escuros, fundo/escudo preservados. Renderização isolada com CSS real confirmou os9 temas. Teste existente percorre o catálogo de temas, sem nova execução autenticada/build. [Registro](registros/registro-v3.10.3-2026-11-07-imp-emblema-participante-fun-verde-fixo-temas.md).

**Ajuste anterior3.10.2:** somente letra verde; fundo igual ao administrativo, herdado da classe-base. CSS real do aplicativo conferido isoladamente em4 temas e Atlas mobile confirmado; teste existente ajustado, sem reexecução da suíte/build por baixo risco. Autorrevisão e diff check. [Registro da correção](registros/registro-v3.10.2-2026-11-07-imp-emblema-participante-fun-fundo-compartilhado.md).

**Validações funcionais anteriores3.10.1:**10 testes autenticados aprovados em computador/celular, tipos e build final Webpack aprovados. Visão global e lista/modal Atlas aprovados; revisão independente sem achados bloqueantes e sugestões aplicadas. Dois verificadores legados do Atlas falham também na base8a333c1 (Google e Apple; Gerenciar convites na Home); não são regressões. Capturas anteriores do aplicativo registraram carregamento; Atlas conserva composição antes/depois. Capturas finais prontas inspecionadas; lista reutiliza imagens reais da regressão aprovada, Home usa as capturas com título visível. Sem fabricar antes.

**Bloqueios/próximo passo:** nenhum bloqueio de implementação. Próximo passo: conferência manual do usuário e commit quando solicitado. Sem publicação autorizada nesta solicitação; validar manualmente a lista e a Home quando desejado.

**Ferramentas:** Superpowers aplicáveis lidos e usados, revisão independente executada; Context7 consultado para contagem Supabase, compatibilidade confirmada por tipos/integração local. Octocode não exposto e sem demanda de pesquisa avançada nesta tarefa; nenhuma instalação/configuração alterada.

**Continuidade Git:** pendência documental anterior confirmada no objeto8a333c1 (inclui recebimento dos avisos, estado/histórico/brag/Atlas). Conjunto anterior confirmado no objeto3b4dbff, incluindo emblemas, contagens, testes e registros. Mudanças visuais pendentes3.10.4–3.10.6: verde mais claro e contorno interativo3px por papel, com Atlas/teste/documentação. Sugestão: style(nucleos): ajustar cores e contorno interativo dos cartões. Contador56 conclusões acompanhadas; lacuna histórica e último marco100 preservados, sem inventar interações anteriores.

**Índice:** [Registro da entrega](registros/registro-v3.10.1-2026-11-07-imp-resumo-nucleos-fun-participacao-acordos-ativos.md) · [Contrato de navegação](funcionalidades/navegacao-sessao.md) · [Galeria](../wireframes/comparacoes/v3.10.1-2026-11-07-resumo-nucleos-tela-12-tela-13/index.html) · [Histórico](historico.md) · [Brag](../brag/brag.md). Checkpoints anteriores abaixo são históricos.

---

# Avisos com recebimento confirmado em produção — v3.10.0 — 2026-11-07

**Objetivo atendido:** avisar a caixa fixa da equipe a cada nova conta por e-mail/Google, relatório somente com nome e e-mail. Migração20261107045500 aplicada ao Supabase nos-dev/pyvohqgcwkcfzbtkmbvx; fila privada/RLS, RPCs administrativas bloqueadas para anon/authenticated e job ativo. Segredos Netlify exclusivamente Production e dois nomes no Vault conferidos sem expor valores. Runtime atualizado Published no deploy6aeeb99d54c9a4402b3b5a1d. DOCS_DIR docs; branch main, base6636506.

**Evidência:** chamada pública sem assinatura retorna401; uma única conta descartável acionou gatilho/fila/pg_net/HMAC/receptor/RPC/SMTP, com sent_at confirmado e attempts=1. Conta/evento sintéticos removidos de forma específica, consulta posterior fila vazia. Usuário salvou o mesmo segredo diretamente no Vault; handoff encerrado e interface confirmou gravação. Nenhuma senha, hash, token ou metadado no relatório. Nenhuma conta real alterada. Auxiliar falhou somente ao gravar resultado local após aceite/limpeza; gravação corrigida com evidência observada, sem repetir envio. Auxiliar removido, resultado sem dados pessoais em artifacts ignorado.

**Validação econômica:** reutilizados8 testes de receptor,25 novos/49 existentes do banco, integração local, tipos/build e revisão independente anteriores. Nesta ativação somente estado/configuração/permissões, build necessário da hospedagem e um envio real. Sem nova suíte/build local. Autorrevisão documental, links/sintaxe Atlas/diff check no fechamento; sem nova revisão independente. Versão3.10.0 preservada e README sem registro de versões do aplicativo.

**Confirmação manual/próximo passo:** usuário confirmou recebimento do aviso de teste com somente nome/e-mail e declarou sucesso em outro teste, sem detalhar método ou passos. Evidência fornecida pelo destinatário, sem inspeção independente de caixa nem inferência de validação específica do Google. Pendência de recebimento encerrada; seguir uso normal. Acompanhar cadastros reais e tentativas esgotadas pelo contrato; limite de duplicidade em aceite seguido de falha no banco permanece. Teste legado de confirmação/advisors locais mantêm limites históricos registrados, sem interferir nesta confirmação real de envio.

**Continuidade Git:** código publicado em fe4f135, regra README em6636506 e ativação operacional confirmada no objeto afa1000. A confirmação manual posterior constitui unidade documental pronta para commit: registrar recebimento dos avisos e teste adicional informado pelo usuário. Sugestão: docs(notificacoes): confirmar recebimento dos avisos em produção. Contador50 conclusões acompanhadas, lacuna histórica e último marco100 preservados.

**Índice:** [Confirmação de recebimento](registros/registro-v3.10.0-2026-11-07-imp-validacao-fun-recebimento-avisos.md) · [Ativação e evidências](registros/registro-v3.10.0-2026-11-07-imp-ativacao-fun-notificacao-contas.md) · [Contrato e operação](funcionalidades/notificacao-novas-contas.md) · [Publicação inicial](registros/registro-v3.10.0-2026-11-07-imp-publicacao-fun-notificacao-contas.md) · [Regra README](registros/registro-v3.10.0-2026-11-07-imp-diretrizes-readme-fun-versionamento-documental.md). Checkpoints abaixo históricos.

---

# Código publicado e regra do README — v3.10.0 — 2026-11-07

**Resultado:** commit funcional fe4f1353431cbc4fa6d04390b885f6facdef54f8 enviado à main do GitHub; objeto com19 arquivos e referência remota conferidos. Netlify confirmou Published do mesmo commit, deploy6aeeb3b6ed474f1e2766bcc0. Conferência pública: Conta HTTP200 e receptor HTTP503, coerente com integração ainda sem configuração. Testes/revisão/build locais anteriores reaproveitados; nenhuma nova suíte repetida. DOCS_DIR docs.

**Decisão vigente:** não registrar versões do aplicativo, releases ou informes versionados de publicação no README da raiz. AGENTS.md atualizado, obrigação anterior removida e informes restantes retirados; versões de dependências técnicas e links de evidências preservados. Versão permanece3.10.0 porque essa orientação é documental.

**Ativação pendente:** usuário autorizou chave administrativa no runtime Netlify e segredo de assinatura/Vault. Destino nos-dev/pyvohqgcwkcfzbtkmbvx conferido ativo,17 migrações; private/pg_net/pg_cron ainda ausentes. Preparação dos segredos concluída sem imprimir valores, mas controle do navegador interrompido por Escape antes de importar. Nenhuma nova variável Netlify, migração remota ou Vault aplicado. Arquivo temporário de credenciais e auxiliar operacional removidos. Não retomar controle de navegador após a interrupção sem novo direcionamento; autorização da configuração já concedida e não precisa ser pedida novamente.

**Próximo passo:** usuário importa SUPABASE_SERVICE_ROLE_KEY e ACCOUNT_NOTIFICATION_SECRET como segredos somente em produção; depois concluir migração específica, novo runtime e Vault por último, conforme contrato. Não enviar chaves pelo chat. Código publicado não comprova avisos ativos nem recebimento externo. Limites de SMTP/teste legado/advisors continuam no registro da implementação.

**Continuidade Git:** unidade funcional confirmada em fe4f135; nenhuma pendência dessa unidade. Regra do README e encerramento operacional integram o commit documental desta publicação, com skip netlify para evitar build redundante. Conferir objeto e referência remota no envio final; nenhuma unidade independente pendente. Contador47 conclusões acompanhadas nesta entrega, lacuna histórica e último marco100 preservados.

**Índice:** [Publicação e autorização operacional](registros/registro-v3.10.0-2026-11-07-imp-publicacao-fun-notificacao-contas.md) · [Regra do README](registros/registro-v3.10.0-2026-11-07-imp-diretrizes-readme-fun-versionamento-documental.md) · [Contrato/configuração](funcionalidades/notificacao-novas-contas.md). Checkpoints abaixo históricos.

---

# Aviso de novas contas — v3.10.0 — 2026-11-07

**Objetivo atendido localmente:** notificação para a caixa fixa da equipe a cada conta criada por e-mail ou Google, relatório exclusivamente com nome e e-mail. Sem senha/hash/token/metadados no relatório. Não avisa em login posterior ou confirmação. DOCS_DIR: docs; branch main; base22e2304. Versão3.10.0 MINOR nos manifestos/README/Atlas. Produção permanece3.9.2.

**Implementação:** fila privada/RLS e gatilho auth.users; job por minuto, lote10, cinco tentativas a cada cinco minutos; pg_net envia referência assinada temporária e corpo vazio. Nome/e-mail vêm por RPC exclusiva service_role; nunca ficam na fila HTTP. Servidor envia via SMTP existente, confirma e elimina os dois campos da fila. Retenção operacional30 dias, sem alterar contas; exclusão da conta elimina referência. Falha excepcional na fila preserva cadastro com warning, podendo perder aviso. SMTP não garante entrega única no caso de aceite seguido de falha ao confirmar no banco.

**Validações:**8 testes do receptor,25 pgTAP novos,38 de exclusão e11 de suporte aprovados. Integração local real (desenvolvimento e build de produção) conferiu destinatário/assunto/corpo e reentrega sem duplicação. Geração de tipos, TypeScript e build Webpack aprovados em cópia temporária dos fontes/configuração/recursos sem .env; servidor do usuário preservado. Revisão independente encontrou fila HTTP/Unicode, corrigidos e rechecados sem novos achados; autorrevisão e diff check aprovados. Dados/segredos/caixa descartáveis removidos. Migração20261107045500 aplicada e registrada somente localmente, sem reset do banco.

**Limitações:** teste legado de confirmação de e-mail bloqueado por função get_email_confirmation_status(text) ausente no banco local, não removida/alterada pela tarefa. Advisors via CLI: timeout TCP local; pg_prove ausente, pgTAP executado/inspecionado via psql do contêiner. Sem envio externo, nova autorização Google real, migração remota, commit, push ou deploy. Credenciais e Vault hospedados ainda não provisionados. Nenhuma dependência nova; sem mudança de telas ou roteiros de caixa preta.

**Próximo passo executável:** quando autorizada a publicação, seguir contrato: configurar runtime administrativo/assinatura, aplicar somente migração pertinente, publicar receptor e completar Vault por último; criar conta controlada e conferir caixa real. Contador46 conclusões acompanhadas; lacuna histórica e último marco100 preservados. **Unidade pronta para commit:** notificação de novas contas com nome/e-mail, fila, receptor, testes e documentação3.10.0. Sugestão: feat(contas): notificar equipe sobre novos cadastros com nome e email. Nenhum commit criado.

**Ferramentas:** Superpowers entendimento/TDD (desenvolvimento orientado a testes)/depuração/revisão/verificação; Supabase; Context7 e guia Next16.3.6 instalado. Octocode MCP não exposto; nenhuma pesquisa avançada ou instalação necessária. Cópia de validação permanece em diretório temporário sem arquivos de ambiente.

**Índice:** [Registro e evidências](registros/registro-v3.10.0-2026-11-07-imp-notificacao-cadastro-fun-aviso-email.md) · [Contrato, configuração e recuperação](funcionalidades/notificacao-novas-contas.md). Checkpoints abaixo históricos.

---

# Produção confirmada — layout da Conta — v3.9.2 — 2026-11-07

**Resultado:** deploy6aeea7ee5fe36058ee5cebd4, Production/mainf7654d3, Netlify Published e build38s. Site público conferido: painel compacto sem textos anteriores, G oficial carregado, alternância cadastro/login e transição disponíveis. Rodapé no fluxo com layout inferior, testado localmente na etapa anterior. DOCS_DIR docs, branch main.

**Regra vigente:** pedidos de commit/push também autorizam deploy, conforme usuário; registrada no AGENTS.md. Não encerrar próximos pedidos só no GitHub. Reutilizar validação recente para poupar créditos; conferir build/produção. Commit documental deste encerramento usa skip netlify apenas para evitar segundo build após deploy confirmado.

**Validação:** painel e site público reais;3 testes/tipos/build/revisão prévios reutilizados, sem repetição ampla/OAuth real/banco. Captura artifacts/producao-conta-v3.9.2.png ignorada. Sem novas despesas/credenciais/migrações. **Próximo passo:** manutenção normal. Nenhuma unidade pendente; registros integram o commit documental desta publicação. Contador44 conclusões acompanhadas, lacuna histórica e último marco100 preservados. [Registro](registros/registro-v3.9.2-2026-11-07-imp-producao-fun-layout-conta.md). Checkpoints abaixo históricos.

---

# Publicação GitHub — layout da Conta — v3.9.2 — 2026-11-07

**Objetivo autorizado:** commit/push de todo o conjunto3.9.2 na main, base60d36d2. Conta compacta, G oficial, transição de altura/entrada acessível e rodapé inferior; testes/Atlas/docs/versionamento incluídos no mesmo commit lógico. DOCS_DIR docs.

**Validação econômica:** reutilizados3 testes, tipos/build, capturas desktop/mobile e revisão independente da implementação. Conferidos diff/índice/hashes/escopo antes do commit e referência remota após push. Nenhuma suíte/tipos/build repetidos. Sem arquivos de ambiente, artifacts ou credenciais no conjunto. Marcador skip netlify: produção permanece3.9.1.

**Unidades pendentes:** nenhuma após confirmação do objeto desta publicação; documentação integra o mesmo commit, sem ciclo documental extra. **Próximo passo:** deploy quando solicitado. Contador43 conclusões acompanhadas; lacuna histórica e último marco100 preservados. [Registro](registros/registro-v3.9.2-2026-11-07-imp-github-fun-publicacao-layout-conta.md). Checkpoints abaixo históricos.

---

# Conta compacta e transição — v3.9.2 — 2026-11-07

**Objetivo atendido localmente:** remover título/descrição pública e subir composição, ícone oficial G, transição de altura/entrada dos campos e footer na base sem overlay. Google/e-mail e fluxo autenticado preservados. DOCS_DIR docs; branch main, base60d36d2. Versão3.9.2 PATCH. Sem banco/dependência/credencial nova.

**Validação:**3 testes focados, tipos e build --webpack aprovados; capturas1280x1400/390x844 inspecionadas, reduced-motion/foco/destino/footer conferidos. TDD demonstrou título anterior; demora inicial G: registrada. Revisão independente achou2P2 Atlas corrigidos e rechecados sem pendência; sintaxe aprovada, inspeção viva Atlas limitada por bloqueio file conhecido. Sem suíte ampla ou OAuth real repetido.

**Arquivos:** conta/page, auth-form/social-login/account-motion.css, public/brand/google-g.png; teste account-presentation; Atlas e documentos de versão. [Registro](registros/registro-v3.9.2-2026-11-07-imp-conta-fun-layout-compacto-transicao.md). Evidências em artifacts/conta-compacta-desktop.png e conta-compacta-mobile.png ignoradas.

**Próximo passo:** commit/publicação quando solicitados; produção continua3.9.1/deploy6aeea2a01167fdd054c67ea8. **Unidade pronta para commit:** layout compacto/Google/transição/footer e testes/Atlas/docs3.9.2; sugestão fix(conta): compactar acesso, identificar Google e suavizar alternância. Contador42 conclusões acompanhadas; lacuna histórica e último marco100 preservados. Ferramentas Superpowers/TDD/revisão/verificação, Context7React19.3.0 e fonte oficial Google. Nenhuma pesquisa avançada de dependências ou instalação Octocode necessária. Checkpoints abaixo históricos.

---

# Produção confirmada — Conta somente Google — v3.9.1 — 2026-11-07

**Resultado:** https://noslife.netlify.app publicado no Netlify deploy6aeea2a01167fdd054c67ea8, Production/main03c4ddf. Build38s/Published confirmados. Conta pública conferida em login e cadastro: somente Continuar com Google como botão social; e-mail/senha preservados. Microsoft descartado e Apple sem botão/desativado. Sem novas migrações/credenciais ou serviços pagos.

**Validação:** painel de publicação e tela pública reais, capturas ignoradas em artifacts. Sem novo login Google real (fluxo inalterado, confirmação anterior do usuário), sem envio SMTP, sem suíte extensa local. Documentação operacional após deploy enviada com skip netlify, sem build redundante. Versão3.9.1, branch main, DOCS_DIR docs.

**Próximo passo:** manutenção normal; nenhuma ativação Microsoft/Apple prevista. Conta/cartão Azure externos não foram alterados. **Unidades pendentes:** nenhuma; registro deste encerramento integra commit documental autorizado, verificado no envio final. Contador41 conclusões acompanhadas; lacuna histórica e último marco100 preservados. [Registro de produção](registros/registro-v3.9.1-2026-11-07-imp-producao-fun-conta-somente-google.md). Checkpoints abaixo históricos.

---

# Publicação GitHub — Conta somente Google — v3.9.1 — 2026-11-07

**Objetivo autorizado:** commit/push de todo o conjunto pendente após descartar Microsoft, com descrição abrangente e verificações econômicas. Branch main, base54016c5, DOCS_DIR docs. Um commit lógico: retirada do botão Apple e referência de erro, teste/Atlas/docs/versão3.9.1. Sem credenciais, Microsoft funcional, biblioteca ou banco novo.

**Validação:** fetch remoto0/0 antes do envio; diff e escopo conferidos; JSON/sintaxe Atlas e staged diff check. Reutilizada conferência visual da Conta login/cadastro com somente Google; sem repetir suíte/tipos/build. Captura em artifacts ignorada. Marcador [skip netlify] evita build/deploy nesta publicação GitHub. Produção permanece3.9.0, Google validado pelo usuário.

**Unidade de commit:** alterações da Conta e documentação incluídas no mesmo commit desta publicação; fechamento confirma sua presença por inspeção do objeto Git. Nenhuma unidade independente pendente. **Próximo passo:** deploy da retirada do botão somente quando solicitado. Conta/cartão Microsoft não foram alterados por reversão de código. Contador40 conclusões acompanhadas; lacuna histórica e último marco100 preservados. Ferramentas Superpowers fechamento/verificação e Git, sem nova instalação/pesquisa técnica.

**Índice:** [Publicação GitHub](registros/registro-v3.9.1-2026-11-07-imp-github-fun-publicacao-acesso-google.md) · [Implementação](registros/registro-v3.9.1-2026-11-07-imp-conta-fun-acesso-social-somente-google.md). Checkpoints abaixo são históricos.

---

# Conta somente com Google — v3.9.1 — 2026-11-07

**Objetivo atendido:** usuário cancelou Microsoft e pediu restauração da versão commitada com somente botão Google. Tentativa local3.10.0 descartada (fontes, Atlas, docs, versão e galeria); base54016c5 preservada. Branch main, DOCS_DIR docs. PATCH3.9.1 só retira botão Apple e menção na mensagem de erro; Google/e-mail/senha preservados. Backend/callback/flags iguais ao commit anterior; Apple interno desativado sem botão.

**Validação:** autorrevisão do diff, git diff --check, sintaxe Atlas e conferência visual real localhost3100 em login/cadastro: exatamente Continuar com Google. Captura ignorada artifacts/conta-somente-google.png. Sem suites/build/tipos novos para ajuste pontual; expectativas do teste UI alinhadas, não reexecutadas. Produção continua3.9.0; sem commit/push/deploy desta entrega.

**Próximo passo:** commit/publicação somente quando solicitados. Microsoft não será configurado. Conta/cartão inseridos pelo usuário na Microsoft são externos; não foram excluídos/cancelados nem houve inspeção de fatura. Entra/Supabase não receberam aplicativo/segredo Microsoft. Não concluir que desfazer código removeu cadastro financeiro.

**Unidade pronta para commit:** retirada de Apple da Conta, Atlas/teste/docs e versão3.9.1; sugestão fix(auth): manter somente Google como opção de acesso social. Contador39 conclusões acompanhadas (inclui preparação Microsoft38 anterior, depois descartada); lacuna histórica e último marco100 preservados. [Registro](registros/registro-v3.9.1-2026-11-07-imp-conta-fun-acesso-social-somente-google.md). Checkpoints abaixo históricos.

---

# Produção publicada — v3.9.0 — 2026-11-06

**Objetivo:** publicação autorizada no Netlify. Deploy6aee7dad0fc99510d78ebeda confirmado Published, código main5170f72, domínio https://noslife.netlify.app. Git main remoto igual ao local no envio. Banco17 migrações, callbacks públicos Supabase e sete variáveis Netlify aplicados. Primeiro build barrado por dois falsos positivos públicos; netlify.toml omite somente remetente público/hostname SMTP, preservando varredura dos segredos reais. Versão3.9.0 mantida.

**Validação:** build/TypeScript/varredura aprovados no Netlify; tela pública carregou e botão Google chegou à seleção oficial de conta. **Retorno autenticado:** usuário confirmou entrada Google e retorno ao Nós em produção. Evidência manual declarada pelo usuário; a aba automatizada permaneceu na seleção Google, portanto sem inspeção independente da sessão autenticada. **Próximo passo:** configuração Apple quando disponíveis as credenciais; entrega SMTP permanece sem teste. Apple depende de credenciais e continua desativada. Google branding ainda em testes, sem impedir o login básico pela exceção oficial; não ampliar permissões sem nova avaliação. SMTP configurado, entrega de mensagem não testada. Exportação temporária de segredos removida.

**Continuidade:** branch main; DOCS_DIR docs. Contador37 conclusões acompanhadas, incluindo confirmação manual da publicação; lacuna histórica e último marco100 preservados. Registros operacionais consolidados em commit documental sem novo build. [Registro de produção](registros/registro-v3.9.0-2026-11-06-imp-producao-fun-publicacao-aplicativo-google.md). Sem alteração funcional nova nem suíte extensa repetida. Checkpoints abaixo são históricos.

---

# Em andamento — publicação em produção — v3.9.0 — 2026-11-06

**Objetivo autorizado:** deploy de todas as entregas atuais no site noslife.netlify.app, com Google em produção. Código4e6211c na branch feat/modelo-habito; main331d224 é ancestral, avanço direto planejado para CI. Produção anterior deploy6aedbe1a4c5eda30986373c0. DOCS_DIR: docs. Versão3.9.0 preservada.

**Progresso:** banco hospedado atualizado de14 para17 migrações, exatamente as três pendentes de contagens/suporte/Hábito, com funções anteriores preservadas e controles RLS/privilégios conferidos. Supabase com12 retornos, dois callbacks públicos adicionados preservando os anteriores, Google ativo/Apple desativada. Origem pública adicionada ao cliente Google; branding/audience pendentes de confirmação final. Usuário está importando variáveis de suporte/flags no Netlify, somente Production e como segredos; .env.netlify-production ignorado pelo Git, nunca copiar valores para registros.

**Próximo passo:** confirmar variáveis e publicação Google, avançar main e acompanhar build, validar site/login público. Apple depende de Apple Developer/credenciais não disponíveis. Nenhum deploy novo certificado ainda. [Registro em andamento](registros/registro-v3.9.0-2026-11-06-imp-producao-fun-publicacao-aplicativo-google.md). Contador35 anterior preservado até encerrar esta operação. Documentação desta operação ainda não commitada; será consolidada com o deploy autorizado.

---

# Publicação GitHub — login Google e preparação Apple — v3.9.0 — 2026-11-06

**Objetivo autorizado:** commit e push de todas as alterações pendentes, com descrição abrangente e poucas verificações novas. DOCS_DIR: docs. Branch feat/modelo-habito, base2e0347b igual ao remoto após fetch. Versão3.9.0 preservada. Três unidades lógicas: frameworks, sugestões de caixa preta e acesso social completo com Atlas/testes/docs/ativação Google local.

**Objetos já conferidos:** frameworks em bf3a498; sugestões de caixa preta em4e1a1b8. **Unidade funcional conferida:** login Google e preparação Apple3.9.0, identificada pelo título feat(auth): adicionar login Google e preparar acesso Apple na v3.9.0;53 arquivos conferidos por hash, sem divergências. Sem segredos/env local ou artefatos temporários no conjunto. Este encerramento integra o mesmo commit. **Unidades pendentes de commit: nenhuma.** Checkpoints históricos abaixo não prevalecem sobre este bloco.

**Validação econômica:** versões/diff/escopo e ausência de credenciais privadas conferidos; evidências anteriores de68 testes selecionados,4 autenticados, tipos/build, Atlas/revisão e login real Google reutilizadas. Nenhuma nova suíte/build/tipos. Limites de fidelidade/banco/links históricos preservados.

**Publicação autorizada:** envio da série por push normal para origin/feat/modelo-habito, seguido de comparação de HEAD com a referência remota; confirmação é reportada no encerramento. Sem merge/main, deploy, migração ou ativação Apple. **Próximo passo funcional:** Google no site publicado continua pendente de configuração e publicação próprias, somente quando autorizadas. Fluxos de caixa preta seguem a decisão do usuário.

**Contador:**35 conclusões acompanhadas desde29/10, incluindo esta publicação após34; lacuna histórica e último marco100 preservados. Ferramentas: Superpowers de fechamento/verificação e Git. Sem consulta técnica/instalação nova.

**Índice:** [publicação](registros/registro-v3.9.0-2026-11-06-imp-github-fun-publicacao-login-social.md) · [ativação Google](registros/registro-v3.9.0-2026-11-06-imp-google-fun-ativacao-login.md) · [implementação](registros/registro-v3.9.0-2026-11-06-imp-autenticacao-fun-login-social.md).

## Histórico de retomadas anteriores

# Google ativado e validado no desenvolvimento — v3.9.0 — 2026-11-06

**Objetivo/resultado:** continuação assistida do acesso Google concluída no aplicativo local http://127.0.0.1:3000, usando Supabase hospedado nos-dev. Projeto Google Projeto Nos, ID nos-sintagma-login, conta Sintagma Software; cliente web criado pelo usuário, credenciais transferidas diretamente ao Supabase. Google Auth Platform em testes. Google=true no Auth e GOOGLE_AUTH_ENABLED=true em .env.local; Apple=false. Versão3.9.0 preservada como ativação operacional do fluxo existente. DOCS_DIR: docs; branch feat/modelo-habito/base2e0347b; sem commit/push/deploy.

**Validações novas:** login real autorizado pelo usuário → /nucleos; reload manteve acesso protegido e sessão. Dez retornos no Supabase: dois callbacks locais novos, oito anteriores e Site URL preservados. Nonce/email ausente mantidos seguros. Atlas global/MVP e fluxo social aprovados, sem erros/chamadas externas; sintaxe JS/diff aprovados. Código de autenticação inalterado desde a preparação; testes68/quatro autenticados/build são evidências anteriores, sem repetição nesta etapa operacional. Segredos ignorados pelo Git, não copiados para registros. Evidências recortadas sem dados da conta ou lista de Núcleos.

**Arquivos desta etapa:** .env.local (não versionado), documentos de login/Conta/MVP/guia/README/estado/histórico/Brag e Atlas (atlas.js/screens.js/index.html/mvp-plan.js), registro e imagens operacionais. Alterações funcionais3.9.0 e diretrizes documentais anteriores preservadas. Autorrevisão do delta; sem nova revisão independente desta configuração.

**Limites/próximo passo:** disponibilização Google no Netlify ainda requer publicação autorizada de código e configuração própria (flag e retornos de produção), sem aplicar configuração completa local no remoto. Nenhum deploy/migração ou teste físico/Safari. Google ainda em testes, sem certificação de todas as contas, cancelamento real ou aceite de convite. Apple continua desativada. Não gerar roteiros de caixa preta sem autorização; sugestões na resposta final.

**Unidades prontas para commit:** unidade funcional3.9.0 (Google/Apple preparados, Google ativado localmente, testes/Atlas/versão/docs), sugestão: feat(auth): adicionar login Google e preparar acesso Apple com retorno seguro; e as duas diretrizes documentais independentes já registradas (avaliação de frameworks e sugestões de caixa preta). Separar trechos compartilhados na preparação dos commits; nenhuma credencial ou .env.local deve integrar o índice.

**Contador:**34 conclusões acompanhadas desde29/10, contando esta ativação após33; lacuna histórica e último marco auditado100 preservados, sem inferir marco200. **Ferramentas:** computer-use para painéis, Supabase/configuração pública por consulta HTTP, Superpowers/revisão/verificação proporcionais; documentação Context7/Supabase da mesma sessão reutilizada. Sem instalação ou pesquisa avançada de código. Servidor3000 e serviços do usuário preservados.

**Índice:** [ativação Google](registros/registro-v3.9.0-2026-11-06-imp-google-fun-ativacao-login.md) · [contrato/configuração](funcionalidades/login-social.md) · [implementação3.9.0](registros/registro-v3.9.0-2026-11-06-imp-autenticacao-fun-login-social.md) · [evidência de retorno](registros/evidencias-google-2026-11-06/retorno-autenticado-local.png).

## Histórico de retomadas — checkpoints substituídos

# Em andamento — ativação Google — v3.9.0 — 2026-11-06

**Objetivo ativo:** ativar Google no fluxo social já implementado; usuário está sendo orientado nos painéis. Código/versão3.9.0 preservados. Projeto Google Projeto Nos (nos-sintagma-login) criado na conta Sintagma Software. Branding Nós preparado, público Externo em testes; aguarda aceite do usuário da política de dados Google. Painel Supabase aguarda login do usuário. Google permanece desativado no Auth hospedado e no aplicativo local; nenhum cliente OAuth ou segredo criado.

**Próximo passo:** observar o aceite/branding e login Supabase; preparar cliente web e configuração segura do provedor, depois validar login real. Sem publicação/deploy/Apple nesta etapa. Não pedir segredos pelo chat. Requisitos de confirmação/participação do usuário para termos e credenciais persistentes seguem a política de computer-use. Contador e unidades prontas anteriores preservados abaixo até conclusão desta interação.

**Índice:** [registro de ativação em andamento](registros/registro-v3.9.0-2026-11-06-imp-google-fun-ativacao-login.md).

---

# Entrega local — login Google/Apple preparado — v3.9.0 — 2026-11-06

**Objetivo/escopo:** fluxo aprovado de Google e depois Apple na Conta. Implementação local concluída; ativação operacional bloqueada pela configuração dos provedores ainda não feita pelo usuário. DOCS_DIR: docs. Branch feat/modelo-habito, base2e0347b; sem commit/push/deploy ou configuração remota nesta tarefa. Versão vigente3.9.0 MINOR.

**Resultado/aceite local:** botões cadastro/login, início Supabase/PKCE, cookies existentes, callback seguro, destino de convite preservado sem aceite automático, cancelamento/erro, nome Google integrado e nome ausente coletado na própria Conta. Flags desativadas por padrão informam indisponibilidade. Código/Atlas/manifestos/contratos/guia coerentes; nenhuma biblioteca, migração ou modal novo.

**Arquivos principais:** auth/social-session.ts, social-actions.ts, components/social-login.tsx/auth-form.tsx; app/auth/callback/route.ts e conta/page.tsx; CSS/configuração/exemplo de ambiente; três testes, Atlas e documentação vinculada.

**Validações recentes:**68 selecionados desktop/mobile;4 autenticados com banco local; tipos3.9.0; build produção --webpack na cópia conferida por SHA-256; Atlas global/MVP e fluxos sociais aprovados.11 capturas antes/depois e complemento. Revisão independente estática e autorrevisão sem achados pendentes. Falhas de infraestrutura/testes e regressão do tratamento de exceção do nome corrigidas, preservadas no registro.0 fixtures routing restantes. Verificador geral antigo de fidelidade da Conta bloqueado por seletor desatualizado; inspeção visual e verificação específica social aprovadas.

**Limites/próximo passo:** seguir guia de ativação Google, provar login real com conta autorizada e depois Apple. O código preparado não comprova consentimento nem cookies após OAuth externo. Sem Safari/aparelho físico ou deploy certificado. Não enviar segredos pelo chat. Testes de caixa preta são apenas sugestões até autorização, preservando resultados anteriores. Limitação histórica do banco não alterada.

**Unidades prontas para commit:** (1) login social preparado3.9.0, sugestão: feat(auth): preparar login com Google e Apple com retorno seguro e complemento de perfil; (2) avaliação breve de frameworks, sugestão: docs(diretrizes): exigir avaliação breve de frameworks em funcionalidades médias e grandes; (3) sugestões de caixa preta sob decisão do usuário, sugestão: docs(testes): substituir geração automática de caixa preta por sugestões. As duas últimas são alterações documentais concorrentes preservadas; separar os trechos compartilhados ao preparar commits. Nenhum commit desta tarefa.

**Contador:**33 conclusões acompanhadas desde29/10, incluindo esta entrega após32 registradas; lacuna histórica e último marco auditado100 preservados, sem inferir marco200. **Ferramentas:** Superpowers/Supabase/checklist React, Context7SSR0.12.7/Playwright1.63.0; OctocodeCLI19.1.0 grafo parcial complementado localmente. Sem instalações. Servidor3000/Supabase preexistentes preservados; executor encerrou servidor/cópia de teste.

**Índice:** [registro](registros/registro-v3.9.0-2026-11-06-imp-autenticacao-fun-login-social.md) · [contrato/ativação](funcionalidades/login-social.md) · [galeria](../wireframes/comparacoes/v3.9.0-2026-11-06-login-social-tela-01-tela-02/index.html) · [diretriz de frameworks](registros/registro-v3.8.0-2026-11-06-imp-diretrizes-fun-avaliacao-frameworks.md) · [diretriz de caixa preta](registros/registro-v3.8.0-2026-11-06-imp-diretrizes-fun-sugestao-testes-caixa-preta.md).

## Histórico de retomadas anteriores

# Em andamento — login social Google/Apple — v3.8.0 — 2026-11-06

**Objetivo autorizado:** incluir Google e depois Apple (interpretação de iCloud). DOCS_DIR: docs. Base feat/modelo-habito/2e0347b inicialmente limpa. Versão3.8.0; alvo MINOR3.9.0 após conclusão/revisão/validação.

**Situação/decisões propostas:** investigação inicial concluída; desenho delimitado aguarda aprovação conforme brainstorming. Reutilizar Supabase/cookies, botões cadastro/login, callback OAuth com PKCE e destinos internos/convites preservados, feedback de erro/cancelamento e coleta de nome ausente. Código/Atlas/configuração remota intactos; credenciais externas não verificadas.

**Aceite previsto:** Google antes de Apple, sessão/destino corretos, nome ausente tratado, regressões de acesso, validação desktop/celular e Atlas/documentação sincronizados. Login real com provedores exige evidência própria.

**Validações/ferramentas:** Git/versão/fluxo atual conferidos; Context7 SSR0.12.7 e docs oficiais Google/Apple consultados. Superpowers entendimento e Supabase aplicados. Octocode19.1.0 configurado sem ferramenta MCP exposta; sem pesquisa avançada. Nenhum build/teste ou revisão independente nesta preparação.

**Bloqueios/próximo passo:** aprovar desenho e implementar; verificar configuração Google/Apple por canais seguros. Apple requer Services ID/chave, rotação do segredo e coleta de nome no OAuth web. Sem publicação autorizada nesta solicitação.

**Unidades prontas para commit:** (1) avaliação breve e criteriosa de frameworks, sugestão: `docs(diretrizes): exigir avaliação breve de frameworks em funcionalidades médias e grandes`; (2) sugestões de caixa preta sujeitas à decisão do usuário, sugestão: `docs(testes): substituir geração automática de caixa preta por sugestões`. São mudanças documentais independentes; separar os trechos compartilhados ao preparar commits. A documentação inicial de login social continua em andamento e separada desta unidade. **Contador:**32 conclusões acompanhadas desde29/10, incluindo a diretriz de sugestões de caixa preta; lacuna histórica e último marco100 preservados, sem inferir marco200.

**Diretriz vigente — 06/11/2026:** antes de novas funcionalidades ou evoluções de impacto médio/grande, avaliar rapidamente frameworks e registrar benefício e decisão justificada; adoção depende de valor concreto, compatibilidade e custo de manutenção. Regra em `../../AGENTS.md`. Versão3.8.0 preservada; objetivo ativo de login social mantido. Validação documental e autorrevisão; sem necessidade de consultas técnicas, instalação ou testes do aplicativo nesta atualização.

**Diretriz de caixa preta — 06/11/2026:** não gerar nem ampliar roteiros automaticamente. Após a entrega, sugerir brevemente os fluxos pertinentes na resposta final; o usuário decide sobre preparação e realização. Regra anterior de um caso obrigatório por funcionalidade substituída no AGENTS.md e no protocolo. Casos/resultados existentes preservados; verificações técnicas continuam aplicáveis. Versão3.8.0 mantida; autorrevisão, links locais e git diff --check conferidos.

**Índice:** [sugestões de caixa preta](registros/registro-v3.8.0-2026-11-06-imp-diretrizes-fun-sugestao-testes-caixa-preta.md) · [avaliação de frameworks](registros/registro-v3.8.0-2026-11-06-imp-diretrizes-fun-avaliacao-frameworks.md) · [registro em andamento](registros/registro-v3.9.0-2026-11-06-imp-autenticacao-fun-login-social.md). Blocos abaixo preservam histórico; prevalece este objetivo ativo.

---

# Publicação GitHub — modelo Hábito — v3.8.0 — 2026-11-06

**Objetivo autorizado:** commit e push de todas as alterações pendentes, com descrição abrangente e validação econômica. DOCS_DIR: docs. Branch feat/modelo-habito; base331d224, igual a origin/main após fetch.

**Conjunto:** consolidação de Experiência em Hábito, esboço de Essência com informe de Manifesto, compatibilidade do legado sem regravar dados/termos/aceites, migração de funções e recuperação, testes, Atlas/MVP/fichas, galeria23 imagens, versão3.8.0, contratos e continuidade. Uma unidade lógica; nenhuma alteração preexistente fora desse escopo identificada.

**Validação:** evidências funcionais anteriores reutilizadas. Nesta publicação, escopo/diff, manifestos/assets, integridade do índice, conteúdo do objeto Git e correspondência remota conferidos. Sem novas suítes, build ou análise de tipos. Limitação preexistente do banco e testes manuais não executados preservados.

**Unidades pendentes de commit:** nenhuma. Os 68 arquivos da consolidação foram conferidos no objeto Git identificado pelo título “feat(acordos): consolidar Experiência em Hábito e preservar Essência como esboço na v3.8.0”. Este fechamento integra o mesmo commit. Push normal autorizado para origin/feat/modelo-habito; a correspondência remota é conferida após o envio. Sem merge em main, migração remota ou deploy.

**Próximo passo:** após publicação Git, executar roteiro manual e planejar publicação operacional separada da migração de funções antes do aplicativo. Corrigir divergência histórica do banco local em tarefa própria, sem reset ou reparo presumido.

**Contador:**29 conclusões acompanhadas desde29/10, incluindo esta publicação; lacuna histórica e último marco100 preservados. Ferramentas: Superpowers de verificação e Git; sem consultas técnicas ou instalação novas.

**Índice:** [registro da publicação](registros/registro-v3.8.0-2026-11-06-imp-github-fun-publicacao-modelo-habito.md) · [registro funcional](registros/registro-v3.8.0-2026-11-06-imp-acordos-fun-modelo-habito.md) · [galeria](../wireframes/comparacoes/v3.8.0-2026-11-06-modelo-habito-tela-18-tela-24-tela-36/index.html).

---

# Retomada vigente — modelo Hábito — v3.8.0 — 2026-11-06

**Objetivo/escopo autorizado:** reler documentação e Atlas e adequar o aplicativo ao modelo sem Experiência. Esclarecimento posterior: Essência e passagens somente esboços, com o informe de Manifesto. **DOCS_DIR:** docs. **Git:** branch feat/modelo-habito; base main/331d224; início limpo.

**Situação:** entrega local concluída e revisada; documentação e galeria conferidas. Proposta → Hábito → Essência no aplicativo, com compatibilidade de leitura e momentos para o legado sem regravar termos, versões, categoria ou aceites. Nova criação normalizada para habit. Essência e passagens somente esboços, com o mesmo informe do Manifesto; sem critérios ou promoção inventados. Integração Hábito/evento, recorrência e mídia continuam planejadas.

**Aceite:** três colunas, lista móvel/Painéis, nenhum rótulo/categoria pública de Experiência, legado acessível no Hábito comum, permissões e aceite vigente preservados, esboço sem escrita e paridade no Atlas.

**Arquivos principais:** apresentação/workspace e EssenceSketch; ações/administration-actions/proposal-input/habit-access; páginas Acordos/detalhe; CSS de Acordos/temas; migração e recuperação 20261106123120; testes de compatibilidade e habit-model; fontes/verificador do Atlas; manifestos e documentação vinculada.

**Validações recentes:** quatro testes unitários,14 verificações SQL novas, três verificadores do Atlas, recuperação transacional e tipos aprovados. Oito regressões autenticadas anteriores passaram; dois testes novos passaram após corrigir seletor ambíguo de status no teste. Compilação3.8.0 e rodada final8 autenticados aprovadas;2 checagens adicionais de X/Escape/fora no novo modal aprovadas. Capturas antes/depois em computador/celular. Revisão independente de código sem achados acionáveis; dois P3 editoriais do Atlas corrigidos e verificados. Galeria com 23 imagens e 28 referências Markdown novas conferidas.

**Limitação preexistente:** suíte completa de banco executou198 asserções com sucesso nos nove arquivos funcionais; arquivo email_confirmation.sql aborta por função get_email_confirmation_status ausente. Histórico local não contém20261024120000,20261027173526 e20261028175254; nenhuma dessas migrações foi aplicada ou marcada por esta tarefa. Nova migração aplicada via psql em transação e registrada atomicamente, somente local. Sem inventário/migração remotos, commit, push ou deploy.

**Próximo passo executável:** revisar a galeria e executar o roteiro manual e preparar publicação separada da migração de funções antes do aplicativo. Corrigir divergência histórica local em tarefa própria, sem reset. Não remover categoria técnica antes de decisão específica de conversão física.

**Unidade pronta para commit:** consolidação de Acordos em Hábito, esboço de Essência, migração/recuperação, testes, Atlas, versão e documentação. Commit ainda não criado; verificações aplicáveis do recorte aprovadas, com limite preexistente da suíte ampla de banco registrado. Sugestão: feat(acordos): consolidar Experiência em Hábito e sinalizar Essência como esboço.

**Ferramentas:** Superpowers de entendimento/planejamento/TDD/depuração/revisão/verificação; agentes somente para leitura e revisão independente. Context7 nas versões Supabase CLI2.118.0 e React19.3.0. Octocode19.1.0 já configurado, sem ferramenta exposta; rg/Node usados para navegação local precisa. Nenhuma dependência instalada. Docker aberto para testes; dados descartáveis limpos pelos executores.

**Contador:**28 conclusões acompanhadas desde29/10, contando esta unidade lógica; lacuna histórica e último marco auditado100 preservados. Próxima auditoria periódica ainda não atingida.

**Índice:** [registro](registros/registro-v3.8.0-2026-11-06-imp-acordos-fun-modelo-habito.md) · [plano](planos/adequacao-aplicativo-habito.md) · [contrato](funcionalidades/fluxo-proposta-habito-essencia.md) · [casos manuais](testes-caixa-preta/modelo-habito.md) · [galeria](../wireframes/comparacoes/v3.8.0-2026-11-06-modelo-habito-tela-18-tela-24-tela-36/index.html).

## Marcos anteriores — preservados como histórico

---

# Estado do Projeto Nós

## Publicação do Atlas/MVP — modelo Hábito — v3.7.2 — 2026-11-06

**Objetivo autorizado:** commit e push de todas as alterações pendentes com descrição completa e validação econômica. DOCS_DIR: docs. Base main/e500061; remoto sincronizado após fetch. Edições de README/histórico preservadas no commit bcb0705.

**Conjunto:** Proposta → Hábito → Essência no Atlas/MVP/planejamento, quadro de três colunas, fichas34/35 com reuso24/25/27, ações planejadas e dependência de compatibilidade/recuperação do legado na etapa03.73 fichas e situações preservadas; contrato, plano, oito casos manuais, verificador,22 capturas e continuidade incluídos. Roteiro manual recomposto por estar ausente apesar dos links existentes; todos os casos permanecem Não executados.

**Validação:** evidências anteriores dos três verificadores/revisão independente reutilizadas; nesta publicação, diff/escopo, links novos/galeria e conteúdo Git conferidos. Sem testes/build/tipos de aplicativo ou nova rodada do Atlas. Versão3.7.2 preservada; aplicativo e banco intactos. Nenhum deploy certificado.

**Unidades pendentes de commit:** nenhuma. Organização documental incluída em bcb0705; os55 arquivos do Atlas/MVP/planejamento foram conferidos no objeto do commit identificado pelo título “docs(atlas): alinhar Atlas, MVP e planejamento ao modelo Hábito”. Este fechamento integra a mesma unidade. Push normal autorizado; correspondência remota conferida após o envio.

**Próximo passo:** concluir envio/conferência remota e seguir planejamento funcional somente no recorte autorizado. **Contador:**27 conclusões acompanhadas desde29/10, incluindo publicação; lacuna histórica e marco100 preservados. Superpowers de verificação e Git locais; sem instalação ou consultas técnicas novas.

**Índice:** [registro da publicação](registros/registro-v3.7.2-2026-11-06-imp-github-fun-publicacao-atlas-habito.md) · [entrega](registros/registro-v3.7.2-2026-11-06-imp-atlas-mvp-fun-modelo-habito.md) · [plano](planos/modelo-habito.md).

---

## Atlas e planejamento — modelo Hábito — v3.7.2 — 2026-11-06

**Objetivo e aceite.** Aplicar Proposta → Hábito → Essência ao Atlas/MVP/planejamento com três colunas, reuso de Hábito/Agenda e dependências coerentes. DOCS_DIR: docs. Base main/e500061; início limpo. Versão3.7.2 preservada; nenhum arquivo funcional do aplicativo, migração ou manifesto alterado.

**Situação e decisões.** Atlas com73 fichas e13 etapas, situações preservadas. Fichas34/35 refinam Hábito/evento e usam24/25/27;37 retorna para24. Saídas planejadas24→34 e15→35. Etapa03 exige adequação/recuperação do legado antes da expansão06;07 trata Hábito→Essência. Quadro identificado como modelo-alvo: aplicativo ainda conserva experience e não foi migrado. [Contrato vigente](funcionalidades/fluxo-proposta-habito-essencia.md) substitui quatro etapas sem apagar histórico ou restaurar votação coletiva.

**Validação.** Três verificadores offline aprovados (modelo, MVP, Visão global),73 composições compartilhadas e IDs únicos; busca/Painéis/saídas/estados, celular, teclado, filtros e impressão. Revisão independente apontou dois P2, corrigidos e protegidos pelo verificador.22 capturas antes/depois; links locais e diff conferidos. Nenhum teste/build de aplicativo ou banco. Oito novos casos manuais permanecem Não executados pelo usuário.

**Próximo passo e limites.** Seguir [plano de adequação](planos/modelo-habito.md): inventariar legado em ambiente autorizado, aprovar mapeamento/recuperação e adaptar apresentação/contratos do aplicativo. Fechar as duas transições antes de implementá-las; integração com eventos e memória ainda planejada. Operação/piloto mantêm pendências próprias. Sem commit/push/deploy.

**Unidade incluída no commit:** adequação do Atlas/MVP/planejamento ao modelo Hábito, contratos, roteiro, verificação e evidências; conferência do conteúdo Git registrada no marco de publicação acima. Pendência encerrada.

**Ferramentas/contador.** Superpowers de entendimento/planejamento/regressão/revisão/verificação; Context7 para Playwright1.63.0; rg/Node.js. Octocode sem ferramenta exposta e sem necessidade de pesquisa avançada; nenhuma instalação.26 conclusões acompanhadas desde29/10; lacuna histórica e último marco100 preservados.

**Índice:** [registro](registros/registro-v3.7.2-2026-11-06-imp-atlas-mvp-fun-modelo-habito.md) · [contrato](funcionalidades/fluxo-proposta-habito-essencia.md) · [plano](planos/modelo-habito.md) · [casos manuais](testes-caixa-preta/modelo-habito.md) · [galeria](../wireframes/comparacoes/v3.7.2-2026-11-06-modelo-habito-tela-18-tela-34-tela-35-tela-37/index.html).

---

## Publicação da consolidação documental — v3.7.2 — 2026-11-06

**Objetivo autorizado:** commit e push de todas as alterações pendentes para origin/main, com descrição abrangente e sem repetir testes. Base local b35e4a9; atualização remota de README incorporada por fast-forward em 49aa18f. DOCS_DIR: docs.

**Conjunto:** 19 documentos v1.1–v2.8 e registros consolidados em uma unidade lógica: Proposta → Hábito → Essência, prática/amadurecimento em Hábito, revisão de categorias, telas, fluxos, agenda, modelo e referências. Versão 3.7.2 mantida; código/Atlas/banco/manifestos intactos.

**Validação:** diff e escopo conferidos; git diff --cached --check aprovado. Verificações documentais e revisão independente da entrega anterior reaproveitadas, sem executar testes/build do aplicativo. Os 24 arquivos e a mensagem abrangente foram conferidos no objeto Git criado. O fechamento de continuidade integra o mesmo commit; a correspondência remota é verificada após o push.

**Unidades pendentes de commit:** nenhuma. A consolidação documental consta no objeto Git conferido, identificado pelo título “docs(acordos): consolidar Experiência em Hábito na documentação v1.1 a v2.8”. Esta atualização de continuidade integra o mesmo conjunto. Push normal autorizado; a confirmação remota é feita após o envio. Nenhum deploy certificado.

**Próximo passo:** após a conferência remota do envio, aguardar nova alteração documental. **Contador:** 25 conclusões acompanhadas desde 29/10, incluindo esta publicação; lacuna histórica e último marco auditado 100 preservados, sem inferir marco 200. **Ferramentas:** Superpowers de verificação e Git; sem consultas a bibliotecas ou instalação.

**Índice:** [registro da publicação](registros/registro-v3.7.2-2026-11-06-imp-github-fun-publicacao-consolidacao-habito.md) · [registro da revisão](registros/registro-v3.7.2-2026-11-06-imp-documentacao-acordos-fun-consolidacao-habito.md).

---

## Revisão documental dos acordos — v3.7.2 — 2026-11-06

**Objetivo e aceite.** Remover Experiência como etapa/categoria redundante com Hábito nos 19 documentos Projeto_Nos_v1.1–v2.8, sem implementar produto. DOCS_DIR: docs. Branch main; base b35e4a9; Git inicialmente limpo. **Versão do aplicativo preservada: 3.7.2.**

**Situação e decisões.** Especificação consolidada em **Proposta → Hábito → Essência**. Hábito reúne prática/amadurecimento; eventos, momentos e memórias mantêm suas responsabilidades. Definição responsável na [v1.1](../regra-de-negocio/projeto-nos-v1.1-visao-e-regras-de-negocio.md#fluxo-vigente-dos-acordos). Catálogo preserva ID21 como exemplo de Hábito com agendamento que reutiliza o detalhe comum. Critérios das duas passagens e legado continuam pendentes; nenhuma promoção automática ou regra de voto criada.

**Validação.** Leitura dos 19 documentos, busca residual, 366 links locais/âncoras conferidos (365 válidos; um destino preexistente ausente na v2.8), revisão do diff, revisão independente e ajustes P3 corrigidos. git diff --check aprovado. Código, banco, Atlas e manifestos intactos; testes/build não necessários para esta revisão textual. Sem commit/push/deploy.

**Limites e próximo passo.** O chat segue restrito ao conjunto conceitual; aguardar próxima alteração documental. Contrato antigo de quatro etapas, planos, testes e Atlas externos ao recorte preservam seu estado anterior; antes de futura implementação, compatibilizá-los com a nova direção sem tomar esta edição como mudança funcional. Link antigo da v2.8 para tecnologias/frontend.md permanece ausente; registrado sem ampliar o tema.

**Ferramentas.** Superpowers de entendimento/revisão/verificação; Node.js e rg locais. Context7 sem consulta necessária; Octocode não exposto e pesquisa avançada desnecessária. Nenhuma configuração alterada.

**Contador:** 24 conclusões acompanhadas desde 29/10, incluindo esta revisão; histórico com lacuna preservado. Último marco auditado: 100; não inferir marco 200.

**Unidade incluída no commit:** consolidação documental de Experiência em Hábito e respectivos registros, conforme conferência do objeto Git no marco de publicação acima. Pendência de commit encerrada.

**Índice:** [registro da revisão](registros/registro-v3.7.2-2026-11-06-imp-documentacao-acordos-fun-consolidacao-habito.md).

---

## Publicação da v3.7.2 — 2026-11-05

**Objetivo autorizado.** Commit e push de todas as alterações acumuladas da v3.7.2 para origin/main. **DOCS_DIR:** docs. Base 33a549e, sincronizada com origin/main após fetch.

**Conjunto.** Lembrete animado no próprio botão de relato, 60 segundos de espera e 10 segundos de exibição, continuidade entre páginas, cabeçalho visível na rolagem, espera pela aba ativa e reinício em novo login. Atlas, testes, evidências e documentação incluídos.

**Validações.** Revisão do diff, versões e links da galeria conferidos, checagem de tipos novamente aprovada. Build e dois testes autenticados finais aprovados na implementação. Casos manuais ainda pendentes. Código, teste, versão e registro conferidos no objeto Git. A atualização de continuidade integra o mesmo commit, identificado pelo título feat(suporte): publicar lembrete animado no cabeçalho na v3.7.2. **Nenhuma unidade pronta para commit permanece pendente.** Próximo passo operacional: conferir o roteiro manual no ambiente desejado. O push normal é autorizado e a confirmação remota é feita após o envio. [Registro](registros/registro-v3.7.2-2026-11-05-imp-github-fun-publicacao-lembrete-suporte.md).

**Contador:** 23 conclusões acompanhadas desde 29/10, incluindo esta publicação. Marco 100 e lacuna histórica preservados.

---

## Lembrete de suporte no cabeçalho — v3.7.2 — 2026-11-05

**Objetivo e aceite.** Expandir o botão de relato após 60 segundos na área autenticada, manter o ícone no lugar e recolher após 10 segundos. Clicar abre o formulário existente. **DOCS_DIR:** docs. **Base:** main, 33a549e (v3.7.1). A tentativa local de renumeração foi revertida por solicitação do usuário.

**Implementação.** ApplicationShell fornece o contexto da conta. ProblemReport e ActionDialog reutilizam o mesmo gatilho e modal. O temporizador preserva o prazo na aba ao navegar e recarregar. O cabeçalho permanece visível durante a rolagem, a exibição aguarda a aba ativa e o prazo reinicia ao sair e entrar na mesma conta. Atlas demonstra a expansão com um controle de prévia.

**Validações.** Tipos, compilação, Atlas e dois casos autenticados finais aprovados. Confirmados transição real, cabeçalho visível ao rolar, prazo entre telas, exibição ao retornar à aba, clique na região expandida e novo lembrete após sair e entrar na mesma aba. Autorrevisão do diff. Sem publicação. Próximo passo: abrir uma aba nova, seguir o roteiro manual e registrar resultados. **Unidade incluída no commit da publicação v3.7.2**, conforme conferência no Git registrada no bloco vigente. **Contador:** 22 conclusões acompanhadas desde 29/10, incluindo a verificação de alcance e novo login do lembrete. Marco 100 e lacuna histórica preservados. [Registro](registros/registro-v3.7.2-2026-11-05-imp-cabecalho-fun-lembrete-suporte.md).

---

## Cabeçalho e preferências — v3.7.1 — 2026-11-05

**Objetivo e escopo.** Ajustar a interface autenticada, identificar a Agenda em desenvolvimento e preparar Notificações em painel suspenso. O usuário pediu manter “Enviar convite” em Acordos. **DOCS_DIR:** docs. **Branch/base:** main, e242ef3.

**Situação e aceite.** Relato com texto revisado, ícones alinhados, rodapé retirado da área autenticada e Aparência simplificada. Agenda compartilha aviso com Árvore e memórias, com indicação do calendário interno existente. Sino abre painel desktop/celular com Escape, X, clique fora e fechamento ao navegar. Central permanece esboço. Atlas e versão 3.7.1 sincronizados.

**Arquivos.** ApplicationShell, NotificationsPopover, layout-system.css, FeatureSketchNotice e seu estilo, FuturePreview, Agenda, AccountPreferences, ThemePicker e ProblemReport. Atlas vivo, verificador de cabeçalho e casos autenticados.

**Validações.** Tipos e compilação aprovados. Oito verificações autenticadas finais passaram. Atlas passou em desktop/celular e em paridade das 73 composições. Revisão independente encontrou e confirmou correção da descrição acessível. Captura anterior móvel da Agenda registra carregamento, com comparação de conteúdo no Atlas. Sem bloqueio do código. Casos manuais aguardam execução do usuário.

**Próximo passo.** Conferir [roteiro manual](testes-caixa-preta/cabecalho-preferencias-v3-7-1.md) em desktop/celular e registrar resultados. Integração com os cinco commits documentais remotos concluída, com bebb0ed como base. O código, o Atlas e as evidências da v3.7.1 constam no commit f773dc488d3c53f25d3ebb5c92e24749067e658b. Esta atualização registra a unidade documental no mesmo conjunto preparado para push normal em main. A confirmação do remoto é feita após o envio. A verificação do ambiente hospedado é uma etapa distinta.

**Ferramentas.** Superpowers para planejamento proporcional, teste de regressão, depuração, revisão e verificação. Context7 consultado para React 19.3.0. Octocode 19.1.0 configurado e sem ferramenta exposta nesta sessão. Buscas locais foram suficientes. Supabase usado pelas fixtures locais. Nenhuma instalação ou configuração alterada. **Contador:** 20 conclusões acompanhadas neste fluxo desde 29/10, incluindo esta integração. O registro remoto abaixo conserva sua contagem histórica. Histórico 165 com lacuna e marco 100 preservados, sem inferir marco 200.

**Índice.** [Registro v3.7.1](registros/registro-v3.7.1-2026-11-05-imp-cabecalho-fun-preferencias.md) · [Galeria](../wireframes/comparacoes/v3.7.1-2026-11-05-cabecalho-preferencias-tela-13-tela-14-tela-60-tela-66/index.html) · [Roteiro manual](testes-caixa-preta/cabecalho-preferencias-v3-7-1.md).

**Diretriz de validação.** Ajustes pontuais de texto ou estilo sem mudança de comportamento seguem conferência simples e atualização do Atlas vivo. [Registro](registros/registro-v3.7.1-2026-11-05-imp-diretrizes-fun-verificacao-pontual.md).

---

## Organização interna da documentação — v3.7.0 — 2026-11-04

Blocos datados ou versionados reordenados em 20 documentos. Versão 3.7.0 mantida. [Registro](registros/registro-v3.7.0-2026-11-04-imp-documentacao-fun-ordem-interna.md). O próximo passo operacional segue no marco de publicação abaixo. Contador: 19 conclusões adicionais desde 29/10, considerando a entrega documental anterior, com lacuna histórica e marco 100 preservados.

A ordenação consta no commit remoto bebb0ed. A pendência de commit deste marco está encerrada.

## Publicação consolidada no GitHub — v3.7.0 — 2026-11-03

**Objetivo autorizado:** commit/push de todas as alterações acumuladas, com descrição abrangente e três unidades atômicas. **DOCS_DIR:** docs. main, base a17052c; remoto origin/main conferido igual no início. Versão3.7.0.

**Objetos confirmados:** integrantes3.6.2 em de2d07783116701284b236c53c45ac1a627ca8a5; identidade3.6.3 em ee789e1f4f0cf6d810b59f1d10feb0e809ca4c66. Suporte3.7.0 incluído e conferido no objeto do terceiro commit desta série (título feat(suporte): adicionar relatos de problemas e consolidar v3.7.0). A atualização final deste registro integra o mesmo commit. **Nenhuma unidade pronta para commit permanece pendente.** Pendências históricas abaixo não prevalecem sobre este bloco.

**Validação:**224 públicos,26 autenticados e6 retestes de identidade após correção aprovados;92 SQL; tipos/build e quatro verificadores Atlas aprovados. P2 de recuperação do refresh reproduzido/corrigido e reavaliado independentemente. Snapshots intermediários conferidos por tipos; valores privados fora do índice. Falhas iniciais de artefatos registradas, sem atribuição falsa à aplicação.

**Publicação autorizada:** série de três commits para origin/main por push normal, sem force; verificação de encerramento compara HEAD à referência remota. Este marco registra os objetos e o procedimento; confirmação do envio é reportada após a consulta remota. Sem migração remota ou deploy manual autorizado nesta etapa.

**Continuidade operacional:** depois do envio, provisionar variáveis de suporte e migração específica no destino somente com autorização. Confirmar recebimento externo em teste autorizado; casos manuais permanecem Não executados. Push não comprova deploy ou suporte hospedado operacional. **Contador:**17 conclusões adicionais desde29/10; histórico165 com lacuna/marco100 preservados, sem inferir marco200.

**Índice:** [registro da publicação](registros/registro-v3.7.0-2026-11-03-imp-github-fun-publicacao-consolidada.md) · [suporte](registros/registro-v3.7.0-2026-11-03-imp-suporte-fun-relato-problemas.md) · [identidade](registros/registro-v3.6.3-2026-11-03-imp-identidade-fun-sincronizacao.md) · [integrantes](registros/registro-v3.6.2-2026-11-03-imp-integrantes-fun-lista-compacta.md).

## Relato de problemas concluído localmente — v3.7.0 — 2026-11-03

**Objetivo/resultado:** modal objetivo em Ajuda, orientação, perfil/Mais e cabeçalho autenticado; destinatário apenas servidor. **DOCS_DIR:** docs. **Versão vigente:**3.7.0 MINOR. Branch main/a17052c, alterações anteriores preservadas. Sem commit/push/deploy ou migração remota nesta etapa.

**Credenciais:** usuário salvou duas chaves com identificações entre parênteses nos nomes. Nome esperado SUPPORT_SMTP_PASSWORD normalizado para chave de relatos; outra preservada como SUPABASE_AUTH_SMTP_PASSWORD (referência local não usada pelo formulário). Identificações em comentários. Valores não exibidos; .env.local ignorado pelo Git. SMTP do Supabase Auth remoto não alterado. npm run verify:support-mail APROVADO: conexão TLS/autenticação reais, nenhuma mensagem enviada. EAUTH anterior resolvido.

**Implementação/validação:** descrição10–2000 e passos opcionais1000, contexto sem parâmetros/identificadores, contato da conta confirmada, quota atômica1min/conta sem guardar conteúdo, TLS/timeouts e destinatário fixo.16 autenticados com regressões,5 unitários,11 SQL aprovados na implementação; db advisors sem achados. Autorrevisão e revisão independente sem bloqueios. Manifestos/Atlas/docs3.7.0 atualizados; tipos/build finais aprovados,10 testes autenticados finais desktop/mobile aprovados com SMTP local isolado. Três verificadores Atlas aprovados;368 links locais e35 assets públicos conferidos, sem destinatário/configuração SMTP. Diff sem erros de whitespace.

**Arquivos:** src/features/support/{input.ts,mail.ts,actions.ts,components/problem-report.tsx}, AccountPreferences/HelpContent/ApplicationShell, CSS, migração20261103191242 e SQL; scripts/test-problem-reports.mjs e verify-support-smtp.mjs; testes, Atlas e docs. Migração aplicada/registrada somente localmente. Serviços SMTP descartáveis encerrados após testes.

**Próximo passo:** usuário testar formulário com conta confirmada no ambiente local; confirmar recebimento externo apenas em envio autorizado. Publicação requer autorização, provisionar variáveis no runtime e aplicar somente migração de suporte no ambiente correto. Autenticação não comprova recebimento Gmail. Não certificados produção, Safari/aparelho físico. Nove casos manuais continuam Não executados pelo usuário.

**Unidades prontas para commit:** suporte3.7.0 (nova unidade) e anteriores de integrantes3.6.2/identidade3.6.3. Nenhum commit novo; preservar separação lógica e selecionar manifestos/documentos compartilhados com cuidado. Sugestão da nova unidade: feat(suporte): adicionar relato de problemas por email. **Contador:**16 conclusões adicionais desde29/10; histórico165 com lacuna e marco100 preservados, sem inferir marco200.

**Ferramentas/índice:** Superpowers verificação aplicada nesta retomada; implementação/revisão/Context7/Supabase/Octocode documentados no registro. [Registro](registros/registro-v3.7.0-2026-11-03-imp-suporte-fun-relato-problemas.md) · [plano](planos/relatar-problema.md) · [contrato](funcionalidades/relato-problemas.md) · [casos](testes-caixa-preta/relato-problemas.md) · [galeria](../wireframes/comparacoes/v3.7.0-2026-11-03-relatar-problema-tela-66-tela-70-tela-71/index.html). Histórico EAUTH mantido nos registros, substituído por esta prova atual.

## Sincronização da identidade concluída localmente — v3.6.3 — 2026-11-03

**Objetivo/aceite:** alterações administrativas de nome e propósito chegam a outras sessões sem reload do documento em desktop/mobile, incluindo Início, listas, contexto e seletores; modais/rascunhos preservados. **DOCS_DIR:** docs. **Versão vigente:**3.6.3 PATCH. Branch main, HEAD a17052c; alterações anteriores3.6.2 preservadas. Nenhuma publicação/migração remota nesta tarefa.

**Implementação:** leitor paginado de identidade sob sessão/RLS, resumo SHA-256, observador no OnboardingShell. Consulta3s somente visível/online, retomada por visibilidade/conexão, falhas preservam dados. router.refresh reconcilia componentes do servidor sem navegar; primeira conferência de cada versão/rota cobre janela entre leituras. Código em src/features/nuclei/{identity-version.ts,identity-actions.ts,components/nucleus-identity-sync.tsx}; integração em src/features/onboarding/components/onboarding-shell.tsx.

**Validação:**2 falhas TDD esperadas;8 testes primeira rodada;10 aprovados rodada final desktop/mobile, incluindo erro/reconexão, Conta aberta, contexto/lista, preservação de modal/rascunho/checkbox e performance.timeOrigin. Tipos/build aprovados. Autorrevisão + revisão independente: condição de corrida corrigida e reavaliada, nenhum achado pendente. Tipos/build finais3.6.3 aprovados;81 asserções SQL de identidade/administração aprovadas. Verificadores Atlas Visão global/MVP aprovados (73 telas, sem erros); manifestos, links e seis capturas conferidos. Diff sem erros de whitespace. Não inferir teste manual/produção.

**Ferramentas:** Superpowers/Supabase/checklist React; Context7 Next16.2.9 e supabase-js2.117.1, docs locais16.3.6. Octocode MCP configurado, CLI validada com ALLOWED_PATHS; grafo sintático com imports não resolvidos complementado por leitura local. Sem percentual de economia medido.

**Unidades prontas para commit:** (1) unidade anterior de lista compacta3.6.2, ainda pendente conforme registro abaixo; (2) sincronização de identidade3.6.3 com código/testes/Atlas/versão/docs. Sugestão da nova unidade: fix(nucleos): sincronizar nome e proposito entre integrantes. Nenhum commit criado; campos compartilhados de manifestos/docs exigem seleção cuidadosa para preservar atomicidade.

**Limites/próximo passo:** executar seis casos M02-SYNC-001–006 em duas sessões e registrar resultados. Sem certificação de Safari/dispositivo físico/hospedagem. Latência depende do ciclo3s/rede e aba ativa; builds antigos precisam receber esta versão. Pendência antes adiada está resolvida localmente por este pedido, sem alteração retroativa dos registros antigos.

**Contador:**14 conclusões adicionais desde29/10; histórico165 com lacuna e marco100 preservados, sem inferir marco200. Sem auditoria periódica disparada nesta interação.

**Índice:** [registro](registros/registro-v3.6.3-2026-11-03-imp-identidade-fun-sincronizacao.md) · [contrato](funcionalidades/organizacao-nucleo.md) · [caixa preta](testes-caixa-preta/sincronizacao-identidade.md) · [galeria](../wireframes/comparacoes/v3.6.3-2026-11-03-identidade-tela-13-tela-12-tela-66/index.html). Blocos seguintes preservam marcos históricos.

## Início — lista compacta de integrantes — v3.6.2 — 2026-11-03

**Situação concluída localmente:** Ver integrantes com seta13px junto ao texto; tabela somente Nome/Papel, pequenos avatares, sem cartões grandes, sem botão Ver participação e sem Nomeação na lista. Nome abre detalhes com todas as ações e informações de nomeação preservadas. Modal horizontal580px desktop, limitado ao viewport móvel. Fechamento externo, X/Escape, foco e movimento reduzido mantidos.

**Versão:**3.6.2 (PATCH). **DOCS_DIR:**docs. Branch main. **Publicação anterior confirmada:**16f47bd93efe131561745f193a412ba013a6d063 (reorganização3.6.0/identidade/menus), a17052cf911b614170bcd5037773cfe45cc56dc8 (modais3.6.1). origin/main e HEAD confirmados iguais depois do push. Alterações de lista/seta posteriores permanecem locais; nenhuma publicação nova inferida. Nenhum deploy certificado.

**Validações da unidade local:** TDD2falhas esperadas por tabela ausente;14autenticados aprovados na conversão inicial;8aprovados após retirar Nomeação;2finais aprovados após largura580. Tipos/build finais3.6.2 aprovados.320/390/768/1280px sem overflow, linhas abaixo120px, X no viewport e detalhe acessível pelo nome. Três verificadores Atlas aprovados (lista, Visão global, MVP). Revisão independente estática sem perda de ação/permissão; capturas finais de viewport mostram título/X, sem alterar CSS do diálogo por recorte de captura. Antes/Atlas/depois na galeria; casos manuais continuam Não executados pelo usuário.

**Unidade pronta para commit:** lista compacta, remoção de Nomeação/botão, nome acionável, seta/largura, testes, Atlas/versão/docs/evidências e fechamento documental da publicação anterior. Pendente, sem commit novo. Sugestão: fix(nucleos): compactar lista de integrantes e acesso aos detalhes.

**Pendência ADIADA pelo usuário:** sincronizar nome/propósito entre todos os integrantes sem recarregar, desktop/mobile. Nenhuma implementação iniciada; aguardar nova solicitação para retomar. A edição existente persiste no banco hospedado, mas outras sessões não recebem atualização automática por esta unidade.

**Próximo passo executável:** usuário conferir Início → Ver integrantes e selecionar nome; testar aparência nos dois dispositivos. Commit/push dos ajustes posteriores somente com autorização específica. Sem bloqueio funcional local. Contador13conclusões adicionais desde29/10 ao encerrar esta interação; histórico165 com lacuna e marco100 preservados, sem inferir marco200.

**Índice:** [registro](registros/registro-v3.6.2-2026-11-03-imp-integrantes-fun-lista-compacta.md) · [contrato](funcionalidades/organizacao-nucleo.md) · [modais](funcionalidades/modais-interface.md) · [caixa preta](testes-caixa-preta/integrantes-lista.md) · [galeria](../wireframes/comparacoes/v3.6.2-2026-11-03-integrantes-tela-13-tela-73/index.html). Blocos seguintes preservam marcos históricos.

## Fechamento externo de modais e publicação — v3.6.1 — 2026-11-03

**Escopo autorizado:** concluir fechamento externo atual/futuro e publicar todas as alterações anteriores no GitHub. Reorganização3.6.0 registrada no commit16f47bd, fontes/identidade/migração conferidos no objeto Git. Unidade de modais3.6.1 confirmada no objeto Git pelo título fix(modais): fechar por clique ou toque fora da caixa; este fechamento é incorporado ao mesmo commit antes do push. **DOCS_DIR:**docs, branch main.

**Implementado:** DialogBackdropDismiss no layout raiz; click/toque começa e termina fora, padding/arraste interno preservados; aninhados fecham só superior. X/Escape/foco e regras próprias de reset continuam. Atlas e AGENTS incluem regra permanente. Corrigida condição de hidratação: diálogos/popover só fecham automaticamente em mudança real de rota, notificações aguardam hidratação.

**Validação:** quatro falhas TDD esperadas, quatro testes novos aprovados depois; suíte completa212 aprovada após corrigir expectativa antiga de vermelho. Rodada autenticada20:17 aprovados/2 falhas de hidratação/1 ignorado; após correção13 aprovados/1 ignorado na seleção final. Tipos e build3.6.1 aprovados. Verificadores Atlas de modais/Visão global/MVP aprovados. Revisão independente estática e releitura final dos guards sem bloqueios. Nenhuma migração nova/remota nesta unidade.

**Git:** fontes do fechamento externo conferidos no objeto do commit; nenhuma unidade pronta para commit anterior permanece pendente. Push autorizado para origin/main, igualdade remota a conferir no encerramento. Não repetir publicação da migração já aplicada. Próximo passo após publicação: aproximar seta Ver integrantes e substituir cartões por lista compacta com Nome/Papel/Nomeação, sem botão Ver participação; nome abre detalhes e ações. Pedidos posteriores tratados como unidade local, sem inferir nova publicação.

**Contador:**12 conclusões anteriores desde29/10; atual em execução, com histórico165/marco100 preservados. [Registro](registros/registro-v3.6.1-2026-11-03-imp-modais-fun-fechamento-externo.md). Blocos abaixo são históricos.

## Reparo da edição de nome e propósito no banco configurado — v3.6.0 — 2026-11-03

**Objetivo/resultado:** restaurar gravação de identidade relatada pelo usuário. Servidor3000 usa Supabase hospedado pyvohqgcwkcfzbtkmbvx. Causa reproduzida:404/PGRST202 e função update_nucleus_identity ausente; a migração20261103160000 só existia localmente. Dependências administrativas conferidas e migração específica aplicada no destino, com função/permissões/histórico na mesma transação e recarga do esquema. Nenhuma outra migração, reset, commit/push/deploy.

**Validação:** hashes de nuclei/nucleus_members preservados durante aplicação;5 Núcleos/6 vínculos antes/depois. Teste remoto com dados temporários em transação: nome e propósito gravados separadamente, outro campo preservado; nome vazio e participante comum rejeitados. ROLLBACK dos dados de teste confirmado. Função registrada; authenticated executa com administração revalidada; anon não executa. API não retorna mais PGRST202. Sessão pessoal do usuário não operada; aguardar reteste, sem inferir aprovação de caixa preta.

**Versão/arquivos:**3.6.0 mantida, sem código/interface novo; aplicação da migração já incluída nessa versão. **DOCS_DIR:**docs. Branch main, base7bd1eac; alterações anteriores preservadas. Build/tipos não repetidos porque nenhuma mudança de código. Atlas/manifestos permanecem3.6.0.

**Pendência de commit:** reorganização do Núcleo e remoção de Pessoas, migração/testes, Atlas/versão/documentação/evidências, incluindo o registro deste reparo. Nenhum commit criado. Sugestão: feat(nucleos): integrar pessoas ao inicio e aos menus da conta.

**Ferramentas/contador:** Superpowers depuração/TDD/verificação, Supabase, Context7 CLI2.118.0; conector indisponível, fallback CLI autenticada sem exposição de segredos. Octocode não exposto/sem pesquisa avançada necessária.12 conclusões adicionais desde29/10; histórico165 com lacuna e marco100 preservados, sem inferir marco200.

**Próximo passo:** usuário reabrir modais e retestar nome/propósito; registrar resultado. Publicar conjunto apenas quando autorizado. Migração de contagens de respostas continua fora deste reparo. [Registro completo](registros/registro-v3.6.0-2026-11-03-imp-banco-hospedado-fun-edicao-identidade.md) · [contrato](funcionalidades/organizacao-nucleo.md) · [resultados](testes-caixa-preta/resultados.md). Blocos abaixo são históricos; a limitação anterior de identidade somente local foi resolvida neste marco.

## Organização do Núcleo e remoção da guia Pessoas — v3.6.0 — 2026-11-03

**Objetivo/aceite:** redistribuir Pessoas preservando integrantes/administração, convites, saída e encerramento; identidade em modais independentes; manter padrões, fluidez, foco e movimento reduzido. **DOCS_DIR:** docs. **Versão vigente:3.6.0** (MINOR compatível). Branch main, base7bd1eac; Git limpo no início. Sem commit, push, deploy ou banco remoto nesta entrega.

**Concluído localmente:** Início13 exibe nome → propósito → papel; lápis separados para administrador. Núcleos onde estou → Ver integrantes abre lista completa e todas as ações anteriores. /pessoas redireciona para Início?integrantes=1 com acesso conferido no destino. Conta66/popover/Mais: Seus Núcleos → Gerenciar convites → Sair de um Núcleo → Encerrar Núcleo para todos, conforme permissão. Encerramento reutiliza vermelho/animação de Apagar minha conta e confirmações. Entrada por código permanece em /nucleos e /comecar/convite; só o atalho da Conta foi retirado. Mobile: Início → Seus Núcleos → Acordos → Agenda → Mais.

**Integrações:** update_nucleus_identity altera um campo sob trava administrativa, preservando o outro. Salvar identidade/gestão revalida sem navegar, mantendo documento/modal/feedback. Feedback de gestão na lista sobrevive ao formulário removido. Links no Mais fecham camadas anteriores; confirmação reinicia ao trocar Núcleo. Reutilizados componentes/estilos existentes, sem dependências novas. IDs do Atlas preservados (73 passa a modal).

**Validações:** tipos e build webpack final3.6.0 aprovados;30 cenários autenticados na rodada ampla aprovados; reteste final3.6.0 com11 aprovados/1 ignorado intencionalmente (popover desktop ausente no celular), incluindo animações/nove temas/capturas.20 testes públicos e118 SQL pertinentes aprovados (13 novos de identidade). Cinco verificadores Atlas aprovados: organização, controles, paridade3.5, MVP e Visão global. Galeria46 imagens antes/Atlas/depois e modais inspecionada. Autorrevisão e duas leituras de revisão independente estática sem bloqueios.14 novos testes de caixa preta permanecem Não executados pelo usuário.

**Limites:** migração20261103160000 aplicada e função conferida somente localmente; CLI migration up recusou divergência de histórico anterior, sem reset/reaplicação de antigas. Suíte SQL total executou173 asserções, mas falhou em email_confirmation.sql por get_email_confirmation_status ausente neste banco local; não declarar suíte total aprovada. Falhas/retestes no registro. Não certificados Safari, aparelho físico ou produção. Aplicar/conferir migração no destino antes de implantar. Limpeza da cópia temporária C:/Users/Efraim/AppData/Local/Temp/nos-auth-3VgTQD recusada automaticamente (blocked by policy); pasta preservada, sem nova tentativa de exclusão.

**Ferramentas/contador:** Superpowers entendimento, TDD, depuração, revisão/verificação; skill Supabase e checklist React. Context7 Next16.2.9 (indexado mais próximo do16.3.6 instalado), complementado por tipos/padrões locais. Octocode não exposto; sem pesquisa avançada entre repositórios/pacotes necessária.11 conclusões adicionais desde reinício29/10; histórico165 com lacuna e marco100 preservados, sem inferir total anterior ou marco200.

**Unidade pronta para commit:** organização do Núcleo/remoção de Pessoas, migração/testes, Atlas/versão/documentação e evidências. Pendente; nenhum commit criado. Sugestão: feat(nucleos): integrar pessoas ao inicio e aos menus da conta.

**Próximo passo:** executar os14 casos novos com a própria conta e registrar resultados. Publicação exige autorização específica e migração no destino antes do código. Lacuna anterior de confirmação de e-mail local exige investigação própria; os118 testes pertinentes passaram.

**Índice:** [registro](registros/registro-v3.6.0-2026-11-03-imp-nucleo-fun-mesclagem-pessoas.md) · [contrato](funcionalidades/organizacao-nucleo.md) · [modais](funcionalidades/modais-interface.md) · [caixa preta](testes-caixa-preta/organizacao-nucleo.md) · [resultados](testes-caixa-preta/resultados.md) · [galeria](../wireframes/comparacoes/v3.6.0-2026-11-03-nucleo-tela-13-tela-66-tela-71-tela-73/index.html). Seções seguintes preservam marcos históricos.

## Consolidação de interface e auditoria mobile/desktop — v3.5.0 — 2026-11-03

**Objetivo/aceite:** comparar funcionalidades e destinos entre celular e desktop, corrigir lacunas concretas de responsividade, consolidar toda a documentação autorizada, sincronizar o Atlas e publicar o conjunto no GitHub. **DOCS_DIR:** `docs`. **Versão vigente:3.5.0**, MINOR pelo calendário mensal e contagens compartilhadas compatíveis. Branch `main`, base `341353c`. A autorização de documentação substituiu a suspensão anterior; commit/push autorizados. Nenhuma migração remota ou implantação certificada.

**Situação local concluída:** destinos equivalentes entre lateral e barra inferior + Mais; mesmas ações/dados/permissões nas apresentações de Acordos, Agenda, Pessoas e Conta. As diferenças úteis permanecem: Kanban/Painéis versus lista, grade semanal acima900px versus lista até900px, popover desktop versus página completa acessível em ambas. Corrigidos três achados P2: nomes/títulos sem espaços transbordando cabeçalho/resumos e modais; reserva inferior acompanhando área segura móvel. O Atlas preserva a busca local após correção P3. Dispositivos físicos/Safari não foram certificados.

**Escopo consolidado:** mostrar senha; investigação de renovação SSR sem correção de Auth hospedado comprovada; oito vagalumes; proposta sem Categoria e entrada técnica `habit` pendente; totais de respostas a cada3s sem perder rascunhos; calendário mensal contínuo com contraste escuro; convites administrativos; cartões de Núcleos com integrantes e link inteiro; limpeza de Início/Acordos/Pessoas; versão do manifesto na lateral/Mais; animações da Conta e exclusão sempre vermelha. README/inicializador preexistentes revisados, preservados e incluídos. `artifacts` excluído do TypeScript para não compilar cópias históricas.

**Validações finais:** `npm run typecheck` aprovado; `NOS_LOCAL_VERIFY=1 npm run build -- --webpack` aprovado na3.5.0;20 testes públicos aprovados;7 pgTAP da nova RPC aprovados localmente;25 cenários autenticados únicos aprovados e1 ignorado intencionalmente (popover não existe no celular), consolidando23 aprovados + reteste aprovado dos2 aliases de navegação. Falhas intermediárias e retestes preservados; não foi uma única rodada com26 aprovações. Cinco verificadores do Atlas aprovados, inventário73telas; galeria54 imagens (36Atlas +18 reais). Autorrevisão e revisão independente; achados pertinentes resolvidos.24 novos casos de caixa preta permanecem Não executados pelo usuário.

**Arquivos principais:** `application-shell.tsx`, `layout-system.css`, páginas de Núcleos/Início/Pessoas/Acordos, controles de autenticação/Conta, provedor de respostas e `response-counts.ts`, `calendar-month-picker.tsx`, migração/teste de contagens, testes autenticados de paridade, manifestos, Atlas e contratos. Manter a versão central/manifestos/README/Atlas coerentes e conferir a versão renderizada na lateral e em Mais em toda publicação.

**Git e unidades:** aplicação/testes conferidos nos objetos `f350f4a` (ambiente), `00c37aa` (Conta), `eb4a7ef` (Agenda), `534f8c8` (Acordos), `cc7c146` (Núcleos/navegação). Documentação/Atlas conferidos no objeto do commit documental `docs(atlas): consolidar v3.5.0 com auditoria mobile e desktop`, com87 arquivos e54 capturas; este fechamento é incorporado ao mesmo commit antes do primeiro push. Nenhuma unidade pronta para commit permanece pendente. O hash remoto será conferido no encerramento.

**Ferramentas/contador:** Superpowers entendimento, depuração, TDD, revisão, paralelismo e verificação; Context7 consultado para bibliotecas do conjunto, sem API nova necessária na auditoria; Octocode não exposto, sem pesquisa avançada necessária.10 conclusões adicionais registradas desde reinício de29/10, com lacuna de contagem durante ajustes sem documentação; não inferir total anterior ou marco200. Histórico165 e último marco100 preservados. Não foi atingido novo marco comprovado de auditoria periódica.

**Bloqueios e próximo passo:** sem bloqueio funcional local. Publicação Git autorizada, com igualdade remota a conferir no encerramento; próximo passo funcional: verificar a versão efetivamente hospedada e, quando autorizado, aplicar/conferir `20261103122309_agreement_response_counts.sql` no banco de destino e executar jornada hospedada. O GitHub não aplica a migração Supabase. A causa da expiração percebida em celulares no ambiente hospedado continua sem comprovação; os testes locais não a encerram. Executar os24 casos de caixa preta com a própria conta.

**Índice vigente:** [Acordos](registros/registro-v3.5.0-2026-11-03-01-imp-acordos-fun-propostas-e-respostas.md) · [Agenda](registros/registro-v3.5.0-2026-11-03-02-imp-agenda-fun-calendario-mensal.md) · [Núcleos/navegação](registros/registro-v3.5.0-2026-11-03-03-imp-nucleos-fun-cartoes-e-navegacao.md) · [Conta](registros/registro-v3.5.0-2026-11-03-04-imp-conta-fun-feedback-e-acessibilidade.md) · [Validação e matriz de paridade](registros/registro-v3.5.0-2026-11-03-05-imp-validacao-fun-paridade-e-rastreabilidade.md) · [Casos de caixa preta](testes-caixa-preta/ajustes-v3-5.md) · [Resultados e retestes](testes-caixa-preta/resultados.md) · [Galeria Atlas/aplicativo](../wireframes/comparacoes/v3.5.0-2026-11-03-paridade-tela-01-tela-05-tela-12-tela-13-tela-14-tela-18-tela-66-tela-73/index.html). Marcos abaixo preservam a situação histórica.

## Informe de carregamento sem atalhos — v3.4.3 — 2026-10-30

**Objetivo/aceite:** remover Seus Núcleos e Minha conta dos informes Carregando seu Núcleo… e Carregando seus Núcleos…; manter texto/indicador e ações de erro. **DOCS_DIR:** docs. Branch main, base e77da4b; versão vigente3.4.3. Git limpo no início; entrega anterior publicada em origin/main, conferida na interação de publicação.

**Situação:** RouteState com ações opcionais e loadings12/13 sem ações. Tipos/build e16 testes focados desktop/mobile aprovados; Atlas12/13 conferido sem botões/links no estado de espera. Capturas do componente isolado, sem certificação de jornada autenticada/rede. Autorrevisão do diff; sem revisão independente. Teste de caixa preta não executado pelo usuário.

**Unidade pronta para commit:** remoção dos atalhos no carregamento, teste, versão/Atlas e documentação. Sem commit/push/deploy nesta entrega; autorização anterior de publicação abrangeu o conjunto até3.4.2. Sugestão: fix(nucleos): remover atalhos do informe de carregamento. **Contagem adicional:**8 conclusões desde reinício de29/10; histórico165 com lacuna e marco100 preservados.

**Ferramentas:** Superpowers entendimento/verificação; Context7 React19.3.0 consultado; compilador Next instalado reutilizado; Octocode não exposto e pesquisa avançada desnecessária. **Próximo passo:** executar M02-LAY-003 na própria conta; commit/push quando solicitado.

**Índice:** [registro](registros/registro-v3.4.3-2026-10-30-imp-carregamento-fun-informe-sem-atalhos.md) · [Testes de caixa preta](testes-caixa-preta/nucleos-layout.md) · [galeria](../wireframes/comparacoes/v3.4.3-2026-10-30-carregamento-tela-12-tela-13/index.html). Marcos abaixo preservam o histórico.

## Auditoria rigorosa de segurança — v3.4.2 — 2026-10-30

**Objetivo/aceite:** auditar fronteiras de segurança existentes, conferir banco local/remoto, executar verificações disponíveis e documentar evidências, limites e correções propostas. **DOCS_DIR:** `docs`. Branch `main`, base `e77da4b58cb6c583442ab875434a9bc4ff877468`; versão vigente **3.4.2**. Alterações anteriores de carregamento, testes, Atlas e versão preservadas.

**Situação:** relatório concluído; segurança integral e lançamento **não certificados**. Enumeração pública de e-mails confirmada também no Supabase hospedado; ambiente local expõe portas administrativas em todas as interfaces, aceita senha fora da política da interface e admite token não expirado após logout na API de dados; CSP ausente no servidor isolado. Alcance externo das portas, configuração de Auth remoto e cabeçalhos hospedados não comprovados. Nenhuma mitigação de produto/infraestrutura aplicada nesta auditoria.

**Validações:** 160 testes de banco e70 públicos aprovados; quatro operações da agenda serializam sob trava. Seleção autenticada de52: **36 aprovados,15 falharam,1 ignorado**; falhas investigadas em seletores antigos e verificador Atlas tela03, discriminadas no relatório. Build webpack da cópia autenticada aprovado; tipos/build padrão não executados separadamente. Banco remoto lido somente em metadados:15 tabelas RLS,13 migrações; avisos triados sem transformar funções privilegiadas intencionais em vulnerabilidades automáticas. Varredura direcionada de segredos:557 arquivos textuais, zero candidatos; não é certificação de todo histórico. npm audit inconclusivo por falha de acesso. Revisão independente estática e autorrevisão; testes de caixa preta do usuário não executados.

**Decisões/bloqueios:** preservar requisito histórico de transparência de e-mail enquanto se registra seu risco, sem mudar comportamento silenciosamente. Priorizar contenção local e mitigação da enumeração. Falta acesso ao endpoint de advisories npm e verificação HTTPS hospedada; ferramentas administrativas/rede/backups e configuração de Auth remoto precisam validação própria.

**Ferramentas:** Superpowers7.0.1 revisão/depuração/verificação; skill Supabase e consulta Context7 efetivas, complementadas por docs Next instalados. Octocode tentou CLI oficial e falhou com timeout no npm; instalação/ativação não comprovadas. **Contagem adicional:**9 conclusões desde reinício de29/10; esta auditoria e pedido complementar de documentação são uma entrega. Histórico165 com lacuna e marco100 preservados, sem inferir auditoria200.

**Unidades Git:** carregamento conferido no objeto `b84817e`, incluindo fontes, teste existente, Atlas, contrato e galeria. Relatório e acompanhamento da auditoria conferidos no objeto do segundo commit documental; este fechamento é incorporado ao mesmo commit antes do primeiro push. Nenhuma unidade pronta para commit permanece pendente. Versão vigente3.4.2; registro/galeria3.4.3 preservam identificação histórica. Push autorizado para origin/main; nenhuma mutação remota de banco ou deploy certificado.

**Validação para publicação:** tipos e build padrão aprovados com `NOS_LOCAL_VERIFY=1`, saída isolada em `.next-verify`; nenhuma suíte reexecutada, nenhum teste ou documento novo criado para a publicação. Revisão independente final sem novos bloqueios de código/segurança.

**Próximo passo executável:** tratar SEG-002 e definir mitigação de SEG-001 conforme relatório; preservar volumes e dados, testar a API direta e só publicar quando autorizado. Corrigir testes interrompidos antes de afirmar validação integral.

**Índice:** [relatório completo e prioridades](registros/registro-v3.4.2-2026-10-30-imp-auditoria-seguranca-fun-avaliacao-rigorosa.md) · [resultados](testes-caixa-preta/resultados.md) · [contrato de conta atualizado](funcionalidades/conta-entrada.md) · [histórico](historico.md). Seções seguintes são marcos históricos e preservam sua situação na data.

## Consolidação para GitHub — v3.4.2 — 2026-10-30

**Objetivo/aceite:** commit e push de todo o conjunto desenvolvido desde07e4bbb em origin/main, com descrição abrangente. **DOCS_DIR:** docs. Repositório efraimrsilva/nos, branch main. Versão vigente3.4.2.

**Escopo:** perfil com edição do próprio nome, paleta Meia-noite, remoção dos painéis de /nucleos e da barra lateral, atalhos de convite no cabeçalho/perfil/conta, Atlas e documentação/evidências correspondentes. .vscode/settings.json vazio permanece local e fora da publicação.

**Validações atuais:** tipos/build,192 testes gerais e12 autenticados locais aprovados; três verificadores específicos do Atlas, Visão global e MVP aprovados. Autorrevisão e revisão independente sem achados relevantes. Evidências anteriores preservadas;18 capturas dos retestes separadas. Sem esquema/banco remoto ou deploy certificado; testes de caixa preta do usuário não executados.

**Unidades Git:** perfil conferido em b6a9379; Meia-noite em04e1bb0; navegação/fechamento conferidos no objeto do terceiro commit, fix(navegacao): simplificar Núcleos e ampliar atalhos de convite. Os148 arquivos do conjunto desde07e4bbb correspondem ao conteúdo de trabalho após canonicalização do Git. Nenhuma unidade pronta para commit permanece pendente; este fechamento é incorporado ao mesmo terceiro commit antes do primeiro push. Push e igualdade com origin/main serão conferidos no encerramento. **Contagem adicional:**7 conclusões desde reinício documentado em29/10; histórico165 com lacuna e marco100 preservados.

**Ferramentas:** Superpowers fechamento/revisão/verificação; Context7 disponível, sem consulta nova necessária para Git; Octocode não exposto, sem pesquisa avançada necessária. **Próximo passo:** conferir o hash remoto no encerramento; depois verificar deploy e executar testes de caixa preta quando solicitado.

**Índice:** [registro integral](registros/registro-v3.4.2-2026-10-30-imp-publicacao-github-fun-consolidacao-entregas.md) · [retestes](../wireframes/comparacoes/v3.4.2-2026-10-30-publicacao-tela-12-tela-13-tela-66/index.html) · [histórico](historico.md). Seções abaixo preservam os marcos anteriores, inclusive suas pendências na data de cada entrega.

## Barra lateral sem cartão do Núcleo — v3.4.2 — 2026-10-30

**Objetivo/aceite:** remover cartão nome/Seu espaço compartilhado da barra lateral, preservar nome no cabeçalho e navegação por Seus Núcleos. Componente global aplicado a todas as rotas internas; Atlas sincronizado. **DOCS_DIR:** docs; branch main, base07e4bbb. Versão vigente3.4.2. Alterações locais anteriores e .vscode/ preservadas.

**Situação:** tipos/build e16 testes de aparência aprovados; Atlas específico desktop/mobile aprovado; quatro testes autenticados desktop/mobile aprovados, incluindo preservação do Núcleo na conta, link Seus Núcleos e ocultar/mostrar; Visão global73 sem erros. Capturas inspecionadas. Sem alteração de banco remoto, autenticação ou cookie de contexto. **Ferramentas:** Superpowers entendimento/revisão/verificação; consulta tecnológica nova desnecessária; Context7 disponível, Octocode não exposto, sem pesquisa avançada necessária.

**Contagem adicional:**6 conclusões desde reinício documentado em29/10; histórico165 com lacuna e marco100 preservados. **Unidades para commit:** remoção do cartão lateral com Atlas/teste/versão/documentação validados; pendências3.3.2/3.3.3/3.4.0/3.4.1 preservadas. Sem publicação. **Próximo passo:** conferir teste de caixa preta M05-PER-014, commitar somente quando autorizado.

**Índice:** [registro](registros/registro-v3.4.2-2026-10-30-imp-barra-lateral-fun-remocao-cartao-nucleo.md) · [contrato](funcionalidades/navegacao-sessao.md) · [Testes de caixa preta](testes-caixa-preta/conta-perfil.md) · [galeria](../wireframes/comparacoes/v3.4.2-2026-10-30-barra-lateral-tela-13/index.html). Seções abaixo preservam os marcos anteriores.

## Meia-noite: preto à frente — v3.4.1 — 2026-10-30

**Objetivo/aceite:** fundo cinza escuro #101312, superfícies e coluna lateral pretas #000000 no tema Preto — Meia-noite, prévia sincronizada, textos e acentos preservados. **DOCS_DIR:** docs; branch main, base07e4bbb. Versão vigente3.4.1. Alterações locais3.3.2/3.3.3/3.4.0 e .vscode/ preservadas.

**Situação:** paleta implementada; tipos/build e16 testes de aparência aprovados; Atlas Meia-noite desktop/mobile aprovado. Dois testes autenticados finais aprovados (desktop/mobile, persistência após recarregar, coluna lateral preta); Visão global73 sem erros; capturas inspecionadas. **Ferramentas:** Superpowers aplicado; Context7 disponível, consulta de API desnecessária; Octocode não exposto, sem pesquisa avançada necessária.

**Contagem adicional:**5 conclusões desde reinício de29/10, histórico165 com lacuna e marco100 preservados. **Unidades para commit:** ajuste Meia-noite com teste, Atlas, versão e documentação validado; unidades anteriores permanecem pendentes. Sem commit/push/deploy. **Próximo passo:** conferir teste de caixa preta M05-TEM-017 com a própria conta.

**Índice:** [registro](registros/registro-v3.4.1-2026-10-30-imp-aparencia-fun-meia-noite-camadas.md) · [contrato](funcionalidades/aparencia-conta.md) · [Testes de caixa preta](testes-caixa-preta/aparencia-conta.md). [Galeria](../wireframes/comparacoes/v3.4.1-2026-10-30-meia-noite-tela-66/index.html). Seções abaixo preservam os marcos anteriores.

## Edição do nome do perfil — v3.4.0 — 2026-10-30

**Objetivo/aceite:** lápis ao lado do nome em Dados da conta; editar/salvar/cancelar no mesmo modal, própria conta, nome1–80 caracteres, persistência e feedback corretos em desktop/celular. **DOCS_DIR:** docs. Branch main, base07e4bbb; versão vigente3.4.0 (MINOR por funcionalidade compatível).

**Situação:** implementação e Atlas sincronizados; dois cenários autenticados locais e quatro testes da ação aprovados; Atlas desktop/celular e Visão global aprovados. Tipos aprovados após versionamento; build final aprovado após versionamento (ver registro). Autorrevisão e revisão independente focal sem achados remanescentes. Alterações preexistentes3.3.2/3.3.3 e .vscode/ preservadas. Nenhuma publicação/migração remota.

**Arquivos/decisões:** profile-name-action.ts valida identidade e grava apenas metadata.name; account-data-dialog.tsx controla rascunho e feedback; AccountPreferences reutilizado em conta/painel. Mesmo limite do cadastro; sem migração/dependência/modal novo. Nome não decide acesso. Demais preferências preservadas; revalidação atualiza nome/iniciais. Atlas apenas demonstra. **Ferramentas:** Superpowers7.0.1, Context7 com complemento de fontes/tipos locais; Octocode não exposto, sem pesquisa avançada necessária. Changelog externo indisponível; API instalada conferida.

**Contagem adicional:**4 conclusões desde reinício documentado em29/10; histórico165 com lacuna e último marco100 preservados. Não inferir total anterior.

**Unidades prontas para commit:** edição de nome com testes/Atlas/versão/documentação; pendências anteriores de remoção do painel e convites mantidas, além do registro de ferramentas globais. Nenhum commit criado; não limpar pendências sem verificar inclusão no objeto Git. Sugestão desta entrega: `feat(conta): permitir editar o nome do perfil`.

**Bloqueios/próximo passo:** sem bloqueio funcional local. Executar M05-PER-010 a013 pelo usuário e conferir aparência com a própria conta; commit/push/deploy somente quando autorizados. Testes automatizados não aprovam testes de caixa preta nem certificam produção.

**Índice:** [registro e evidências](registros/registro-v3.4.0-2026-10-30-imp-conta-fun-nome-perfil.md) · [contrato](funcionalidades/nome-perfil.md) · [plano](planos/nome-perfil.md) · [Testes de caixa preta](testes-caixa-preta/conta-perfil.md) · [galeria](../wireframes/comparacoes/v3.4.0-2026-10-30-nome-perfil-tela-13-tela-66/index.html). Seções seguintes são marcos históricos.

## Convite no cabeçalho — v3.3.3 — 2026-10-30

**Objetivo/aceite:** Entrar com convite à esquerda de Criar um núcleo em /nucleos, desktop/celular, mantendo navegação e modal; também em Conta e Núcleos do perfil e da página completa. **DOCS_DIR:** docs; branch main, base 07e4bbb. Versão vigente 3.3.3. Alterações anteriores de v3.3.2 e .vscode/ preservadas.

**Situação/validação:** tipos/build aprovados; quatro testes autenticados desktop/mobile aprovados; capturas inspecionadas; Atlas conferido. Sem banco remoto/publicação. **Ferramentas:** Superpowers aplicado; Context7 disponível, consulta tecnológica nova desnecessária; Octocode não exposto, sem pesquisa avançada necessária. **Contagem adicional:** 3 desde o reinício documentado em 29/10; histórico 165 com lacuna e último marco 100 preservados.

**Unidades para commit:** remoção do painel de Núcleos (v3.3.2) e atalhos de convite no cabeçalho, perfil e conta (v3.3.3), com Atlas, versão, teste e documentação. Nenhum commit criado. **Próximo passo:** conferir visualmente /nucleos e testar novo atalho; commitar quando autorizado.

**Índice:** [registro](registros/registro-v3.3.3-2026-10-30-imp-nucleos-fun-convite-cabecalho.md) · [Testes de caixa preta](testes-caixa-preta/nucleos-layout.md) · [galeria](../wireframes/comparacoes/v3.3.3-2026-10-30-convites-tela-12-tela-13-tela-66/index.html). [Registro complementar](registros/registro-v3.3.3-2026-10-30-imp-conta-fun-atalhos-convite.md) · [Testes de caixa preta da conta](testes-caixa-preta/conta-perfil.md). Seções abaixo preservam os marcos anteriores.

## Remoção do painel de Núcleos — v3.3.2 — 2026-10-30

**Objetivo/aceite:** retirar o painel lateral de /nucleos e liberar largura dos cartões; aplicativo/Atlas tela 12 sincronizados. **DOCS_DIR:** docs. Branch main; referência inicial 07e4bbb (conferir Git no encerramento). Versão atual 3.3.2.

**Situação:** alteração implementada; tipos/build aprovados; 2 testes autenticados desktop/mobile e verificador da Visão global aprovados; capturas inspecionadas. Sem banco remoto ou publicação. .vscode/ preexistente preservada. **Contagem adicional:** 2 interações desde o reinício documentado em 29/10; histórico 165 com lacuna, último marco 100; nenhum marco novo inferido. **Ferramentas:** Superpowers disponível; Context7 exposto, consulta não necessária; Octocode não exposto, pesquisa avançada não necessária.

**Unidade pronta para commit:** remoção do painel de Núcleos, versão, Atlas, testes e documentação correspondentes, com validações concluídas. **Próximo passo:** conferir manualmente /nucleos desktop/celular e criar commit quando autorizado.

**Índice:** [registro](registros/registro-v3.3.2-2026-10-30-imp-nucleos-fun-remocao-painel.md) · [Testes de caixa preta](testes-caixa-preta/nucleos-layout.md) · [galeria](../wireframes/comparacoes/v3.3.2-2026-10-30-nucleos-tela-12/index.html). Marcos abaixo são históricos.

## Publicação de conta e perfil — v3.3.1 — 2026-10-29

**DOCS_DIR:** `docs`. **Branch:** main; base ead6494. **Objetivo:** publicar as melhorias solicitadas de conta/perfil e as diretrizes pendentes, com descrição completa. **Escopo:** último Núcleo preservado por conta neste navegador; painel desktop com seis seções; página completa com oito e exclusão própria; Conta e segurança e busca do topo removidas; animações, Aparência e Atlas sincronizados. [Registro](registros/registro-v3.3.1-2026-10-29-imp-conta-perfil-fun-navegacao-contextual.md) · [Galeria](../wireframes/comparacoes/v3.3.1-2026-10-29-conta-perfil-tela-13-tela-66-tela-69/index.html) · [Testes de caixa preta](testes-caixa-preta/conta-perfil.md).

**Verificações:** tipos/build aprovados, seleção de 54 testes aprovada, rodada final autenticada desktop/celular com 2 testes aprovada, incluindo perda de vínculo, 160 testes de banco local e verificadores Atlas/MVP/Visão global aprovados. Suíte geral: 184 aprovados após estabilizar esperas dos testes; falhas anteriores preservadas no registro. Revisão independente encontrou P2 de seleção sem vínculo, corrigido e aprovado na segunda leitura. Testes de caixa preta do usuário não executados; deploy não certificado. **Ferramentas:** Superpowers 7.0.1 e Context7 1.0.2 globais conferidos no cache após aviso do usuário. Skills Superpowers aplicadas; ferramentas Context7 ainda ausentes nesta sessão, consulta/autenticação não comprovadas. Octocode indisponível; tentativa npm com timeout registrada. [Registro das ferramentas globais](registros/registro-v3.3.1-2026-10-29-imp-ferramentas-globais-fun-superpowers-context7.md).

**Unidades Git:** diretrizes e registro incorporados ao objeto c6e1516, conferido antes da entrega. Conta/perfil, testes, evidências e acompanhamento conferidos no objeto Git do commit feat(conta): abrir preferências no perfil e preservar o Núcleo selecionado; fechamento incorporado ao mesmo commit antes do primeiro push. Nenhuma unidade pronta para commit permanece pendente. Publicação na main autorizada; a igualdade com origin/main é conferida no encerramento da interação. A pendência documental abaixo refere-se ao marco anterior. **Contagem:** última evidência histórica 165; lacuna entre sessões impede inferir o total atual. Esta conclusão inicia acompanhamento adicional de 1 interação, sem declarar atingido o marco 200. **Próximo passo:** verificar o deploy correspondente e executar o roteiro de testes de caixa preta; confirmar o hash remoto com git rev-parse origin/main quando retomar.

## Diretrizes permanentes consolidadas — 2026-10-29

`AGENTS.md` ampliado com preparação, precedência de contratos, integridade do produto, validação proporcional, documentação, testes de caixa preta, evidências visuais, ambiente, dados e publicação. Regras anteriores de versão/Atlas preservadas integralmente. Mudança documental na versão de código 3.3.1, sem incremento, execução funcional ou publicação. Alterações locais preexistentes de aplicativo/Atlas/manifestos preservadas. [Registro](registros/registro-v3.3.1-2026-10-29-imp-diretrizes-permanentes-fun-continuidade-e-validacao.md).

**Unidade documental pendente de commit:** AGENTS.md e este acompanhamento (estado, histórico e registro). Nenhum commit/push/deploy realizado nesta tarefa. **Próximo passo:** aplicar as diretrizes nas próximas entregas e publicar esta unidade junto ao conjunto autorizado quando solicitado. Contador histórico preservado, sem inferir interações não registradas entre sessões.

## Ferramentas globais — 2026-10-29 — v3.3.1

Superpowers 7.0.1 já instalado e habilitado (15 skills); Context7 1.0.2 instalado e habilitado via marketplace oficial. Uso global explícito em `C:/Users/efraimsilva/.codex/AGENTS.md`. Configuração não comprova consulta autenticada: abrir novo chat e autenticar Context7 se solicitado. [Registro](registros/registro-v3.3.1-2026-10-29-imp-ferramentas-globais-fun-superpowers-context7.md). Este marco atualiza as indicações antigas de disponibilidade acima, preservadas como histórico.

**Contagem:** uma conclusão nesta tarefa de configuração global; direcionamentos intermediários não contam separadamente. Total histórico não inferido devido à lacuna já registrada; último marco 100 preservado. **Pendência de commit desta tarefa:** somente este acompanhamento (estado, histórico e registro); plugins e AGENTS global ficam fora do repositório. Sugestão: `docs: registrar configuração global de Superpowers e Context7`. Alterações concorrentes e pendências anteriores preservadas. Próximo passo executável: validar consulta Context7 em novo chat.

## Consolidação para GitHub e banco sincronizado — 2026-10-28

Conjunto completo autorizado para origin/main. Supabase remoto e local com13 migrações;43 funções da aplicação e15 tabelas conferidas. Correção reproduzível de bloqueios da agenda em checkouts CRLF, sem mudança dos dados remotos. [Registro integral](registros/registro-v3.3.0-2026-10-28-publicacao-integral-github-supabase.md).

## Supabase local disponível — 2026-10-28

CLI fixada, 12 migrações locais, 160 testes SQL e 10 testes autenticados de temas/navegação aprovados. Cadastro, confirmação e recuperação por e-mail local concluídos no navegador. Aplicativo na porta 3001, Studio 54323 e Mailpit 54324. Projeto remoto preservado. [Registro](registros/registro-v3.3.0-2026-10-28-supabase-local.md).

## Integração de aparência e navegação — 2026-10-28

Integração local da branch `origin/codex/temas-conta` à base atual de `main`, preservando mudanças locais de acesso, árvore/reflexões, rodapé e transporte com proxy. Nove temas, preferência por conta, navegação e totais pessoais restaurados. Sem commit, push, deploy ou operação no banco remoto nesta rodada.

## E-mails personalizados — v3.1.3 — 2026-10-27

13 modelos e26 renderizações locais aprovados. 13 assuntos e13 HTMLs publicados e conferidos na API oficial, com credencial da CLI2.118.0 reutilizada em memória. Payload restrito aos modelos;217 campos restantes estáveis na comparação posterior e sete avisos mantidos desativados. Nenhum e-mail externo enviado. Roteiro MVP01 ampliado para97 testes, com17 novos M01-081–097; execução manual pendente. [Registro](registros/registro-v3.1.3-2026-10-27-imp-emails-fun-modelos-personalizados.md) · [prévias](../wireframes/comparacoes/2026-10-27-emails-personalizados/index.html).

## Publicação autorizada — v3.1.2 — 2026-10-27 — confirmação de e-mail

Consulta com/sem sessão e feedback no mesmo modal implementados. Tipos, build,64 testes focados,14 cenários visuais do aplicativo e quatro do Atlas aprovados. Playwright/Chromium instalado. Migração20261027173526 aplicada no nos-dev;12 migrações remotas, permissões conferidas e três contas preservadas. Código4ba6b46 publicado em origin/main, hash remoto conferido e fluxo público validado em https://noslife.netlify.app em desktop/celular; migração precedeu o push. Sem certificação de envio externo ou sessão real nesta alteração.

Testes de caixa preta agrupados no MVP01:18 novos casos M01-063–080 e revisão019/021/025;80 casos totais, todos Não executados. [Roteiro](testes-caixa-preta/mvp-01.md) · [resultados](testes-caixa-preta/resultados.md) · [registro](registros/registro-v3.1.2-2026-10-27-imp-confirmacao-fun-estado-email.md).

## Entrega em produção — totais pessoais — v3.3.0 — 2026-10-24

**Objetivo/aceite:** quatro totais gerais atuais da própria pessoa nos menus desktop/mobile, discretos e acessíveis. Regras e publicação completa autorizadas. DOCS_DIR:docs. Branch codex/temas-conta; código48b1bd3 e build70414a9 publicados. Versão3.3.0 nos manifestos.

**Situação:** concluído em produção. Netlify noslife/site0c9957c7-6b60-4a77-9b93-ce3dca577d7c, deploy6adc3759fc570b50b060aaf0 ready, publicado24/10 às01:44 Brasília.145 arquivos enviados idênticos byte a byte ao commit70414a9; upload tem commit_ref nulo no Netlify. Supabase pyvohqgcwkcfzbtkmbvx com11 migrações, incluindo20261024120000. Dados preexistentes das15 tabelas conferidos por contagens/hashes antes/depois. Quatro contas descartáveis removidas nas duas execuções de prova.

**Decisões/arquivos:** RPC get_navigation_counts sem parâmetro usa auth.uid e retorna só números; associação atual/Núcleo aberto, aceite vigente não encerrado, Agenda pendente/aceita ainda não terminada, Pessoas distintas sem self. OnboardingShell/cache por renderização → ApplicationShell/CSS. Falha mostra travessão. Links contextuais/totais globais explicados. netlify.toml + clean-build-cache.mjs removem cache descartável antes da varredura; servidor/public preservados. Selo Netlify desativado oficialmente para liberar Mais no mobile. Sem tempo real; atualizar/navegar renova totais.

**Validações:**162 gerais;153 SQL;12 cenários autenticados cobertos, com reteste desktop/mobile do seletor de erro; seis focados após ajuste de build; tipos/build padrão e webpack autenticado SHA-256 aprovados. Atlas totais/Visão global73 sem erro/rede. Prova online desktop/mobile final aprovada, incluindo clique real em Mais. Scan Netlify21366 arquivos sem ocorrências. Autorrevisão e revisão independente, achados resolvidos.12 testes de caixa preta Não executados.

**Contador:**165; último marco100/próximo200. **Unidades prontas para commit:** nenhuma após incorporar este fechamento ao commit documental. Inclusão dos fontes conferida nos commits48b1bd3/70414a9; conferir o objeto do fechamento e igualdade local/remota após push. **Bloqueios:** nenhum da entrega. **Próximo passo:** executar [Testes de caixa preta](testes-caixa-preta/totais-navegacao.md) com a própria conta e registrar resultados por dispositivo/ambiente.

**Ferramentas:** Superpowers entendimento/TDD/depuração/revisão/verificação, sincronização Atlas, checklist React, Netlify deploy/config/frameworks. Context7 Supabase JS e Netlify consultados; tipos locais complementam versão exata. Octocode19.1.0 configurado, não exposto nesta sessão; sem pesquisa avançada necessária. Empacotamento Netlify via1.20.0 com certificados do sistema; fontes isolados, sem .env. Cópias de envio preservadas em artifacts ignorado por alternativa reversível à exclusão recusada automaticamente.

**Índice:** [registro](registros/registro-v3.3.0-2026-10-24-imp-navegacao-fun-totais-pessoais.md) · [contrato](funcionalidades/totais-navegacao.md) · [Testes de caixa preta](testes-caixa-preta/totais-navegacao.md) · [resultados](testes-caixa-preta/resultados.md) · [galeria](../wireframes/comparacoes/v3.3.0-2026-10-24-totais-navegacao/index.html) · [histórico](historico.md) · [Brag](../brag/brag.md). Marcos abaixo são históricos.

## Publicação GitHub autorizada — v3.2.1 — 2026-10-24

**Objetivo/aceite:** commit e push de todas as alterações da unidade de aparência, com descrição abrangente. Versão3.2.1 preservada; branch codex/temas-conta/base34d0598, origin/main conferida na mesma referência. Sem merge/main ou deploy. DOCS_DIR:docs.

**Escopo:**108 arquivos previstos: nove temas por conta, aplicação imediata/erro/reenvio, entrada pública clara, navegação destacada, Aparência uniforme, ícones preservados; código/testes/Atlas/contratos/roteiro/galerias/registros.68 imagens nas duas galerias. Índice por caminhos explícitos, com conferência de conteúdo e diff.

**Validação:**158 testes gerais reexecutados; tipos e build padrão aprovados; sintaxe e aparência do Atlas aprovadas, Visão global conferida no fechamento. Revisão independente e testes autenticados anteriores preservados como evidência da implementação, sem nova alegação de execução. Autorrevisão desta publicação; sem alteração funcional nova.

**Contador:**163; último marco100/próximo200. **Unidades prontas para commit:** nenhuma pendência. Inclusão dos108 caminhos e correspondência do conteúdo comprovadas no objeto Git; fechamento incorporado ao mesmo commit antes do primeiro push. A confirmação remota será apresentada ao usuário após conferir SHA, divergência e estado limpo.

**Ferramentas/limites:** Superpowers de verificação/fechamento; sem consulta tecnológica ou pesquisa avançada nova que exija Context7/Octocode. Sem migração ou operação em conta real.16 testes de caixa preta Não executados. GitHub não comprova deploy.

**Próximo passo:** após a conferência remota desta publicação, executar [roteiro de testes de caixa preta](testes-caixa-preta/aparencia-conta.md). [Registro de publicação](registros/registro-v3.2.1-2026-10-24-imp-publicacao-github-fun-consolidacao-aparencia.md) · [Contrato](funcionalidades/aparencia-conta.md) · [Histórico](historico.md). Os marcos abaixo preservam a situação histórica anterior à autorização.

## Ampliação e padronização da aparência — v3.2.1 — 2026-10-23

**Objetivo/aceite:** nove temas, incluindo Solar/Âmbar e Noturno/Neon; Aparência no padrão dos links desktop/More; cores originais dos ícones coloridos invariantes em todos os temas, inclusive item ativo. Salvar conta, aplicação imediata e boas-vindas/login claros preservados. DOCS_DIR:docs. Branch codex/temas-conta/base34d0598; trabalho3.2.0 anterior sem commit preservado. PATCH3.2.1 nos manifestos.

**Situação/decisões:** implementado e revisado. Variante navigation evita classes de ação; estilos compartilhados respeitam desktop/celular e foco. Temas mudam texto/superfícies/destaque sem uniformizar ícones; regra permanente no contrato. Sem migração/dependência/API nova. Atlas, ficha66, MVP05, percurso, galeria e manual sincronizados.16 casos de caixa preta Não executados.

**Validações:**158 gerais;16 focados, incluindo contraste e17 amostras SVG por nove temas; seis autenticados de temas/navegação e rodada de temas repetida após ajustes finais. Tipos, build Turbopack e build webpack autenticado SHA-256 aprovados. Autorrevisão/revisão independente; lacunas Agenda/Conta resolvidas. Atlas Aparência9/Visão global73 sem erro/requisição externa. Galeria36 app+2Atlas. Testes iniciais RED documentados no registro. Nenhuma conta real alterada; fixtures locais limpas pelo processo.

**Contador:**162; último marco100/próximo200. Solicitações de ajuste desktop/mobile/ícones durante a mesma execução não contadas como conclusões separadas. **Unidade pronta para commit:** aparência da conta com nove temas, navegação padronizada e ícones preservados, incluindo entrega3.2.0 e esta ampliação. Sugestão: feat(aparencia): oferecer nove temas por conta e padronizar navegação. Sem commit/push/deploy autorizado ou realizado.

**Ferramentas/limites:** Superpowers entendimento/TDD/depuração/revisão/verificação; checklist React. Context7 Supabase anterior reutilizado; sem integração nova. Octocode configurado, indisponível na sessão; sem pesquisa avançada necessária. Bloqueios: nenhum local. Outra aba recebe preferência externa no próximo carregamento. Publicação/prova online pendentes.

**Próximo passo/índice:** usuário executar [Testes de caixa preta](testes-caixa-preta/aparencia-conta.md); depois, mediante autorização, commit e publicação. [Registro](registros/registro-v3.2.1-2026-10-23-imp-catalogo-temas-fun-solar-neon.md) · [Contrato](funcionalidades/aparencia-conta.md) · [Galeria](../wireframes/comparacoes/v3.2.1-2026-10-23-temas-solar-neon/index.html) · [Resultados](testes-caixa-preta/resultados.md) · [Histórico](historico.md) · [Brag](../brag/brag.md).

## Aparência por conta — v3.2.0 — 2026-10-23

**Objetivo/aceite:** sete temas em uma opção Aparência no menu Mais, com acesso desktop/Configurações; aplicação imediata, persistência por conta e feedback real de falha/reenvio. Login/boas-vindas sempre claros. Área atual destacada por cor própria, faixa desktop e indicador móvel/Mais ativo. DOCS_DIR:docs. Branch codex/temas-conta, base34d0598; Git limpo no início. Versão3.2.0 nos manifestos.

**Situação:** implementação local concluída; user_metadata.appearance_theme, ação autenticada e validação da conta antes de gravar. Sem migração/dependência/localStorage. Gravações serializadas preservam a última escolha. Outra aba aberta recebe mudança no próximo carregamento; sem sincronização em tempo real. Atlas/Visão global/Tela66/percurso/MVP05 e documentação sincronizados;13 casos de caixa preta preparados, nenhum aprovado manualmente.

**Validações:**154 testes gerais,12 focados incluídos; oito autenticados desktop/mobile (temas, persistência, sessão, falha/reenvio, cliques rápidos, navegação e composição existentes). Tipos e build padrão Turbopack aprovados; build webpack autenticado em cópia SHA-256 aprovado. Autorrevisão e revisão independente; dois P2 de contraste corrigidos com testes de estilo real. Capturas de viewport substituem artefato Chromium fullPage em diálogos:28 imagens do app, mais evidências do Atlas. Sintaxe do Atlas e verificador de Aparência aprovados (sete temas, Mais, desktop, prévia sem gravação); Visão global73 telas aprovada, sem erro ou requisição externa. Quatro testes autenticados de temas repetidos após mapear áreas de origem (Ajuda/criação incluídas); revisão independente verificou27 rotas sem duplicidade de seleção. Links de12 documentos conferidos, sem destinos ausentes. Diff sem erro de espaços.

**Contador:**161 nesta conclusão:159 registrado antes da proposta,160 proposta inicial e161 implementação; mensagens de direcionamento durante a execução não contadas separadamente. Último marco100/próximo200. **Unidade pronta para commit:** aparência persistente da conta, sete temas e destaque de navegação, com testes/Atlas/versão/registros. Sugestão: feat(aparencia): adicionar temas por conta e destacar navegação. Nenhum commit/push/deploy autorizado ou realizado.

**Ferramentas:** Superpowers entendimento/planejamento proporcional/TDD/depuração/revisão/verificação/fechamento e checklist React; Context7 Supabase com tipos instalados. Octocode19.1.0 configurado, ferramenta indisponível nesta sessão; buscas locais delimitadas, sem pesquisa avançada/reinstalação. Docker iniciado para Supabase local; fixtures de teste removidas pelo processo. Nenhuma conta real alterada.

**Bloqueios:** nenhum para a entrega local; publicação/prova online dependem de autorização própria. **Próximo passo:** usuário executar roteiro de testes de caixa preta e informar ID/resultado; após autorização, commit atômico e publicação. Não confundir testes locais com deploy.

**Índice:** [registro](registros/registro-v3.2.0-2026-10-23-imp-aparencia-conta-fun-temas-persistentes.md) · [contrato](funcionalidades/aparencia-conta.md) · [plano](planos/temas-conta-2026-10-23.md) · [Testes de caixa preta](testes-caixa-preta/aparencia-conta.md) · [resultados](testes-caixa-preta/resultados.md) · [galeria](../wireframes/comparacoes/v3.2.0-2026-10-23-temas-conta/index.html) · [histórico](historico.md) · [Brag](../brag/brag.md).

## Publicação GitHub autorizada — v3.1.1 — 2026-10-23 — testes de caixa preta

**Objetivo:** commit e push de todas as alterações pendentes autorizados pelo usuário, com descrição abrangente da entrega. Branch main/base2186586, sincronizada com origin/main antes da operação. Versão funcional3.1.1 preservada.

**Escopo:** dez arquivos: processo permanente,62 testes MVP01, controle de resultados/retestes, registro versionado, guia e fichas do Atlas, estado/histórico/Brag. Autorrevisão documental; sem mudança de aplicação ou banco. Testes de caixa preta continuam Não executados.

**Contador:**159; último marco100/próximo200. **Unidades prontas para commit:** nenhuma pendência restante desta entrega. Inclusão dos dez arquivos comprovada no objeto inicial 79ae45e92c8facf548b5ea659c056e903c4539a6; controle de fechamento incorporado ao mesmo commit antes do push. **Validação:** sintaxe dos dois scripts,62 IDs sequenciais/campos obrigatórios, links locais e diff do índice; conferir conteúdo/hash remoto após push. Superpowers de verificação aplicado; sem consulta tecnológica ou pesquisa avançada que exija Context7/Octocode nesta publicação.

**Próximo passo:** concluir conferência do commit/push e receber resultados por ID para atualizar testes-caixa-preta/resultados.md. GitHub não comprova deploy. Sem nova execução da aplicação ou envio de e-mail nesta rodada. [Registro](registros/registro-v3.1.1-2026-10-23-imp-roteiro-caixa-preta-fun-cobertura-mvp-01.md) · [roteiro](testes-caixa-preta/mvp-01.md) · [resultados](testes-caixa-preta/resultados.md).

## Testes de caixa preta por etapa — v3.1.1 — 2026-10-23

**Objetivo/aceite:** testar o sistema em partes pelo Atlas, nesta entrega MVP01; cada funcionalidade passa a exigir teste de caixa preta com ID, etapa, caminho e esperado. DOCS_DIR: docs. Main/base2186586; Git limpo na abertura. Versão funcional3.1.1 preservada (documentação).

**Situação:**62 testes preparados para Telas01–05/72; nenhum executado/relatado. Processo permanente, roteiro e histórico de resultados criados. Evidência Brevo/segredo de20/10 corrigida na etapa01/fichas03/04 do Atlas. Demais MVPs/expansões ainda não detalhados. Sem alteração funcional, banco ou operação externa.

**Validação:** fontes/contratos conferidos, IDs e links locais verificados, sintaxe dos scripts e diff conferidos. Autorrevisão documental; nenhuma aprovação manual atribuída. Context7 dispensado: sem geração de código ou consulta tecnológica; Octocode indisponível na sessão, sem pesquisa avançada necessária. Superpowers de planejamento proporcional e verificação aplicados; configuração das ferramentas preservada.

**Contador:**158; último marco100/próximo200. **Unidade documental:** incorporada ao commit de publicação descrito no marco acima, com inclusão comprovada no objeto Git. Pendência de commit encerrada; sem comprovação de deploy. Trabalho anterior consta no commit2186586; nenhuma pendência anterior acrescida por suposição.

**Bloqueios:** nenhum para entregar roteiro; execução depende do usuário e ambiente. **Próximo passo:** executar os testes e enviar ID/resultado; registrar em resultados.md, investigar falhas e manter histórico de retestes. **Índice:** [processo](testes-caixa-preta/readme.md) · [MVP01](testes-caixa-preta/mvp-01.md) · [resultados](testes-caixa-preta/resultados.md) · [registro](registros/registro-v3.1.1-2026-10-23-imp-roteiro-caixa-preta-fun-cobertura-mvp-01.md).

## Entrega e publicação GitHub autorizada — v3.1.1 — 2026-10-23 — cadastro com e-mail existente

**Objetivo/aceite:** conta existente avisa no formulário, sem prometer confirmação; cadastro válido/pendente e destino interno preservados. DOCS_DIR: docs. Branch main, base 6ecebdc; árvore limpa antes desta entrega.

**Alterações/decisões:** ação trata códigos explícitos e usuário ofuscado sem sessão/identidades; resposta sem usuário falha. Alerta e opções existentes reutilizados. Sem consulta administrativa ou migração. Indicação pública de existência no cadastro atende ao pedido; recuperação/reenvio continuam neutros. Atlas Tela 02, percurso e cobertura atualizados. PATCH compatível; manifestos 3.1.1.

**Validações:** regressão reproduzida antes do ajuste; 36 testes focados e 142 gerais desktop/mobile aprovados; tipos e build padrão Turbopack aprovados; Visão global do Atlas aprovada; autorrevisão e revisão independente sem achados necessários. Serviço externo isolado nos testes da ação real; sem prova online ou recebimento externo nesta tarefa.

**Contador:** 157; último marco 100/próximo 200. **Unidade de publicação:** correção de cadastro com e-mail existente, testes, Atlas, versão e registros incorporados ao commit que contém este estado. Commit e push de todas as alterações autorizados pelo usuário em 23/10/2026; verificar conteúdo do commit e igualdade com origin/main no fechamento. Nenhuma outra unidade pendente conhecida.

**Ferramentas:** Superpowers depuração, entendimento proporcional, TDD, revisão e verificação; Context7 Supabase consultado, sem versão específica do cliente no catálogo, complementado com cliente instalado e fonte oficial Auth. Octocode 19.1.0 já configurado, ferramenta indisponível nesta sessão; buscas locais delimitadas como alternativa. Nenhuma instalação/configuração alterada.

**Bloqueios:** nenhum para entrega local. **Próximo passo:** verificar commit/push autorizado e depois conferir o aviso no site quando o deploy correspondente estiver confirmado. Publicação GitHub não comprova deploy ou recebimento externo de e-mail. Nenhuma operação em conta real nesta tarefa. **Índice:** [registro](registros/registro-v3.1.1-2026-10-23-imp-cadastro-fun-email-existente.md) · [histórico](historico.md) · [Brag](../brag/brag.md) · [Atlas](../wireframes/atlas/index.html#tela-02) · [cobertura](../wireframes/cobertura.md).

## Publicação concluída — v3.1.0 — 2026-10-23

**Objetivo e aceite:** exclusão da própria conta, opção vermelha e frase exata APAGAR CONTA. Acesso/identificação removidos; histórico compartilhado preservado como Conta excluída; sucessão/encerramento existentes. DOCS_DIR: docs. Main, base129a333, remota sincronizada antes da entrega. Usuário autorizou publicação em produção em23/10/2026.

**Validação local concluída:** 130 testes gerais, dois novos fluxos autenticados desktop/celular e dez autenticados existentes aprovados; 143 verificações SQL (38 novas/105 existentes); tipos e build padrão Turbopack aprovados. Build autenticado webpack em cópia SHA-256 também passou. Capturas inspecionadas; verificador específico e Visão global aprovados. Verificador legado MVP05 falha em seletor oculto de Tela12, não modificada. Autorrevisão e revisão independente concluídas, P2 da agenda corrigido.

**Publicação:** projeto Netlify noslife confirmado; Supabase pyvohqgcwkcfzbtkmbvx conferido com nove migrações, dry-run com somente20261023120000. Migração remota aplicada com sucesso, agora dez. Referência de preservação de15 tabelas capturada por contagens/hashes, sem conteúdo pessoal. Código8afecb27da700bc064112713dea0268a5caf0d93 publicado no GitHub e no Netlify, deploy6adae350fa2928885a0de2c8, produção em https://noslife.netlify.app. Build Netlify ready, sem erro; hash do deploy corresponde ao código. Prova online desktop/mobile aprovada: frase, cancelamento, exclusão, proteção posterior, sucessão, momentos e agenda. Quatro contas descartáveis removidas; dados anteriores preservados nas15 tabelas comparadas antes da migração e após a limpeza. Nenhuma conta real apagada.

**Contador:**155; último marco100/próximo200. **Unidades prontas para commit:** implementação incorporada ao commit8afecb2; evidências finais incorporadas ao commit documental que contém este estado. Confirmar conteúdo/hash após a operação; nenhuma outra pendência conhecida.

**Próximo passo:** uso acompanhado da opção publicada; tratar separadamente política operacional de retenção/backups e futuras contas com arquivos. Não apagar conta real para testar. Sem bloqueio da entrega. Verificador legado MVP05 permanece com seletor de navegação oculto, fora desta mudança. **Ferramentas:** Superpowers entendimento/planejamento/TDD/depuração/revisão/verificação; Context7 Supabase; skill netlify-deploy. Octocode19.1.0 configurado, ferramenta indisponível nesta sessão; não houve pesquisa avançada entre repositórios ou nova instalação.

**Índice:** [registro](registros/registro-v3.1.0-2026-10-23-imp-conta-fun-exclusao-propria.md) · [contrato](funcionalidades/exclusao-conta.md) · [plano](planos/exclusao-conta-2026-10-23.md) · [galeria](../wireframes/comparacoes/v3.1.0-2026-10-23-exclusao-conta/index.html) · [modais](funcionalidades/modais-interface.md) · [histórico](historico.md) · [Brag](../brag/brag.md).

## Publicação integral autorizada — v3.0.6 — 2026-10-21

**Objetivo/escopo:** publicar todas as alterações pendentes com descrição abrangente. Main, base0813046; remota sincronizada antes da operação. Unidades: execução local1e6fb0d, destaque da administração1c8be96 e menu Mais complementar no commit que contém este registro. Fontes, Atlas, testes, manifestos e registros incluídos conforme seus assuntos. DOCS_DIR:docs; versão vigente3.0.6.

**Validação:** tipos, dez testes de lógica/interface pública, verificação isolada do menu, sintaxe do Atlas, build padrão Turbopack e autorrevisão aprovados. Suíte autenticada não reexecutada; inspeção autenticada pendente. Limpeza definitiva anterior bloqueada, compilações antigas isoladas fora do aplicativo e não versionadas. Sem alteração de banco, dependências ou segredos. Push não confirma deploy. [Registro abrangente](registros/registro-v3.0.6-2026-10-21-02-imp-publicacao-github-fun-consolidacao-ajustes.md).

**Continuidade:** confirmar hash remoto/conteúdo dos três commits no fechamento; depois conferir versão publicada em celular e com pessoa administradora. **Contador:**154; último marco100/próximo200. **Unidades prontas para commit:** pendências dos marcos abaixo incorporadas aos commits desta publicação; nenhuma outra unidade conhecida. Superpowers de verificação aplicado. Não há nova configuração tecnológica ou pesquisa avançada exigindo Context7/Octocode. Marcos abaixo preservam o estado histórico de cada entrega.

## Menu Mais complementar à barra inferior — v3.0.6 — 2026-10-21

**Resultado:** Mais deixa de duplicar Início/Acordos/Agenda/Pessoas no contexto do Núcleo; grupos vazios removidos. Barra inferior, navegação desktop, busca e demais áreas preservadas. ApplicationShell, teste autenticado existente e Atlas alinhados; manifestos3.0.6. DOCS_DIR:docs. [Registro](registros/registro-v3.0.6-2026-10-21-imp-menu-mobile-fun-atalhos-complementares.md).

**Validação/limites:** renderização isolada do componente falhou antes e passou após o ajuste; tipos, quatro testes públicos reais e sintaxe do Atlas aprovados; autorrevisão do diff. Asserções autenticadas adicionadas, não executadas; sem build ou nova inspeção autenticada. Próximo passo: conferir Mais em Núcleo no celular e atalhos desktop. **Contador:**153; último marco100/próximo200. **Unidades prontas para commit:** navegação complementar (`fix(navegacao): remover atalhos duplicados do menu Mais no celular`), destaque de administração e registros anteriores de execução local. Sem commit/push/deploy. Superpowers brainstorming/TDD proporcional/verificação aplicados; sem API nova ou pesquisa avançada exigindo Context7/Octocode.

## Destaque da administração — v3.0.5 — 2026-10-21

**Resultado:** selo verde com texto em tom terracota e escudo decorativo para “Você administra este Núcleo.”; condicionado ao papel admin da sessão existente. Mensagem de participante preservada. Página e Atlas alinhados; manifestos3.0.5. DOCS_DIR:docs. **Validação:** tipos, seis testes de lógica e sintaxe do Atlas aprovados, autorrevisão/diff. Sem inspeção visual autenticada ou build novo. [Registro](registros/registro-v3.0.5-2026-10-21-imp-inicio-fun-destaque-administracao.md).

**Continuidade:** conferir selo com administrador e ausência do selo com membro em desktop/celular. **Contador:**152; último marco100/próximo200. **Unidades prontas para commit:** destaque de administração (`fix(inicio): destacar indicação de administração do Núcleo`) e registros anteriores de execução local. Sem commit/push/deploy; trabalho preexistente preservado. Superpowers brainstorming e verificação proporcionais; sem nova integração, documentação tecnológica ou pesquisa avançada que exija Context7/Octocode.

## Execução local com layout atual — v3.0.4 — 2026-10-21

**Objetivo/resultado:** corrigir next start com layout antigo e garantir npm run dev. Causa comprovada: build local de15/10 em .next; código fonte já atual. Servidor antigo encerrado; compilações geradas isoladas fora do aplicativo em ../.codex-obsolete-next-2026-10-21. Novo build Turbopack/TypeScript aprovado. npm run dev já funcionava e foi validado sem alterar scripts. Servidor de desenvolvimento deixado na porta3000; diagnóstico produção3210 encerrado. DOCS_DIR:docs; versão3.0.4 preservada (operação local/documentação).

**Evidências/limites:** produção local: três rotas HTTP200/revisão3/sem marcadores antigos; dev: quatro testes de interface aprovados e21 capturas/7rotas/1440,640,390px sem overflow; Conta desktop inspecionada. Sem nova prova autenticada. Exclusão definitiva bloqueada automaticamente com blocked by policy; cópias antigas isoladas não servidas, sem contorno do controle. Fonte, dependências, banco e segredos preservados. [Registro](registros/registro-v3.0.4-2026-10-21-02-imp-execucao-local-fun-layout-atual.md). README explica dev versus build/start.

**Continuidade:** npm run dev para desenvolver; build/start para produção local. Tipos/build e testes proporcionais concluídos; autorrevisão operacional. **Contador:**151; último marco100/próximo200. **Unidade pronta para commit:** registros de execução local; sugestão `docs(dev): esclarecer execução local e registrar recompilação do layout atual`. Sem commit/push/deploy nesta rodada. Superpowers de depuração/verificação aplicados; Context7 consultado (16.3.6 não indexada; referência16.2.9). Não houve pesquisa avançada exigindo Octocode. A publicação anterior0813046 foi confirmada em origin/main e não permanece pendente.

## Publicação autorizada do Início — v3.0.4 — 2026-10-21

**Objetivo:** commit e push do propósito e da participação no cabeçalho, incluindo Atlas, manifestos e registros. Branch main, base c1fff28; origin/main sincronizada antes da publicação. Autorização explícita do usuário. DOCS_DIR: docs.

**Validação:** npm run typecheck, seis testes de lógica nucleus-home.spec.ts com configuração temporária sem servidor, sintaxe do Atlas e revisão do diff aprovados. Sem build ou inspeção visual autenticada nesta rodada. Unidade incorporada ao commit que contém este registro; sem outra unidade pronta pendente. **Contador:**150; último marco100/próximo200. Próximo passo: confirmar hash local/remoto após o push e conferir visualmente o Início publicado quando o deploy estiver pronto. Push não comprova deploy. [Registro](registros/registro-v3.0.4-2026-10-21-imp-inicio-nucleo-fun-proposito-e-participacao.md). Superpowers de verificação aplicado. Marcos abaixo preservam o estado nas datas registradas.

## Início do Núcleo — v3.0.4 — 2026-10-21

**Resultado:** propósito cadastrado no cabeçalho e participação na linha abaixo; removido diálogo “O que nos reúne”. Dados e permissões existentes preservados; Atlas e manifestos alinhados. DOCS_DIR: docs. Critérios locais atendidos, sem publicação.

**Validação:** tipos, seis testes de lógica da Home e sintaxe do Atlas aprovados; autorrevisão do diff. Servidor local lento na tentativa inicial; sem build ou inspeção visual autenticada. Próximo passo: conferir administrador/participante, móvel e propósito longo. **Contador:**149; último marco100/próximo200. **Unidade pronta para commit:** propósito e participação no Início; sugestão `fix(inicio): destacar propósito e participação no Núcleo`. Sem commit/push/deploy. Superpowers brainstorming/TDD proporcional/verificação aplicados; nenhuma API nova ou pesquisa avançada requerendo Context7/Octocode. [Registro](registros/registro-v3.0.4-2026-10-21-imp-inicio-nucleo-fun-proposito-e-participacao.md). Marcos abaixo são históricos.

## Marco operacional anterior

## Publicação GitHub — v3.0.3 — 2026-10-21

**Objetivo/situação:** consolidar registros Brevo/recuperação e publicar em origin/main com descrição abrangente do conjunto já desenvolvido. Base 69c6eb8, sem divergência remota. Fontes/layout/Atlas e deploys anteriores preservados; versão3.0.3. DOCS_DIR:docs. Autorização explícita para commit/push.

**Validações e continuidade:** autorrevisão documental, links locais e diff do índice conferidos no fechamento; igualdade do hash local/remoto e conteúdo do commit conferidos após push. Sem nova suíte funcional, build, envio de e-mail ou mudança de banco. Unidade documental incorporada ao commit que contém este registro; pendência Brevo abaixo substituída por esta publicação. Contador148; último marco100/próximo200. [Registro](registros/registro-v3.0.3-2026-10-21-imp-publicacao-github-fun-consolidacao-entrega.md). Próximo passo: validar troca completa de senha com conta própria; sem bloqueio para publicação dos registros. Superpowers de verificação aplicado; nenhuma consulta de biblioteca ou pesquisa avançada necessária.

## Estado atual — envio Brevo — v3.0.3 — 2026-10-20

**Objetivo/resultado:** substituir Gmail SMTP pela Brevo sem serviço paralelo no app. Remetente `sintagmasoftware@gmail.com` verificado; chave `Nós - Supabase Auth` ativa, sem expiração fixa (política Brevo: 90 dias de inatividade). Host/porta/login/segredo configurados no Supabase e conferidos; confirmação de cadastro obrigatória e limite Auth 30/hora. Recebimento de confirmação e recuperação na entrada comprovado pelo usuário; chave Brevo com uso registrado. Recuperação bloqueava por falta de `AUTH_RECOVERY_SECRET`: criado como secreto só em produção no Netlify e aplicado pelo deploy `6ad820c79cbacbaabe97e70f`, commit `69c6eb8`, publicado em 20/10 às 23:18:19 (Brasília), build/TypeScript e varredura de segredos aprovados. Fontes funcionais iguais a `8b529e8`; sem alteração de esquema.

**Validações/limites:** cadastro descartável pela API Auth e pedido de recuperação pelo formulário HTTPS, com envio registrado. Dois recebimentos externos confirmados; troca completa de senha pelo link ainda pendente, sem afirmar recuperação integral certificada. Fixture removida por API administrativa e ausência conferida. Gmail não permite autenticação de domínio próprio e pode ter remetente reescrito pela Brevo. Tentativas SMTP diretas e respostas de upsert do conector Netlify não foram usadas como prova; configuração efetiva conferida no painel e no envio real. Sem nova suíte local ou revisão independente, pois não houve alteração de fontes.

**Continuidade:** [registro operacional](registros/registro-v3.0.3-2026-10-20-03-imp-envio-brevo-fun-autenticacao-email.md). Guia Gmail marcado como histórico; não reaplicar o script antigo. Próximo passo: validar links com conta própria, sem usar a fixture removida. Demais limites do piloto permanecem. **Contador:**147; último marco100/próximo200. **Unidade pronta para commit:** registros de SMTP Brevo/recuperação; sugestão `docs(auth): registrar SMTP Brevo e recuperação em produção`. Nenhum commit/push nesta operação. Ferramentas: painéis Brevo/Supabase/Netlify, API Supabase e conector Netlify, Context7 Supabase/Netlify, Superpowers de verificação/depuração e skills de configuração/deploy Netlify. Os marcos abaixo conservam as condições verificadas nas suas datas.

## Marcos anteriores — validações e autorizações nas datas registradas

## Produção publicada e verificada — v3.0.3 — 2026-10-20

**Objetivo/situação:** publicação integral concluída em [noslife.netlify.app](https://noslife.netlify.app/conta), com Atlas/documentação atualizados. Deploy6ad7eeb747e9c9a82835d3b5, fonte8b529e8e15785d0cd20732ef8fba9ff2bea9760a/main, publicado em20/10/2026 às19:44:44 (Brasília). Build real npm run build → Next16.3.6/Turbopack e TypeScript aprovados; Runtime Netlify5.16.3/Node24. Nova prova HTTPS com duas contas temporárias:27 rotas autenticadas, login/logout e preferência por formulários reais; Núcleo, convite, acordo, participação, momento e evento por RPCs (funções remotas). Nove grupos aprovados. Fixtures removidas e fingerprints de oito tabelas preservados. Nove migrações existentes; nenhuma aplicada nesta entrega.

**Git e versão:** main; fonte implantada8b529e8; publicação automática ativa. Fechamento documental em commit próprio com [skip netlify], sem diferenças funcionais em relação à fonte publicada. Versão vigente3.0.3; DOCS_DIR:docs. Sem alteração de esquema remoto.

**Validações:** revisão independente sem P1/P2; tipos/build webpack/128 testes locais; build Turbopack real aprovado no Netlify; Atlas73 telas/207 ações/365 estados/41 referências/20 contextos modais; nove grupos online/27 rotas e limpeza confirmados. Autorrevisão e links locais no fechamento. Prints da Conta e confirmação do deploy na galeria.

**Decisões/limites:** modais seguem inventariados; ampliações continuam esboços. SMTP (envio de e-mail), recebimento externo, recuperação completa, backup/restauração e certificação integral do piloto não foram comprovados nesta rodada. Esboços e progressão individual continuam pendentes; Atlas usa exemplos offline, sem gravação no banco.

**Continuidade:** [registro operacional](registros/registro-v3.0.3-2026-10-20-02-imp-deploy-netlify-fun-publicacao-producao.md) · [galeria](../wireframes/comparacoes/v3.0.3-2026-10-20-producao-netlify/index.html) · [Atlas](../wireframes/atlas/index.html) · [histórico](historico.md) · [Brag](../brag/brag.md). Próximo passo: revisão do site publicado pelo usuário. Sem bloqueio funcional conhecido. Contador146; último marco100/próximo200. Fechamento documental integra o commit autorizado que contém este registro; nenhuma unidade funcional pendente da publicação.

**Ferramentas:** Superpowers deploy/revisão/verificação aplicados; Netlify autenticado e consultado, painel e site inspecionados. Context7/Octocode disponíveis conforme registros anteriores; nenhuma mudança de biblioteca/configuração ou pesquisa avançada nesta publicação operacional.

## Publicação abrangente autorizada — v3.0.3 — 2026-10-20

**Objetivo:** commit/push da reconstrução integral, ajustes de Conta/Kanban, correção TLS e registros/Atlas/testes. Branch codex/novo-layout, base de44ca8; sem merge/deploy/operação de banco. DOCS_DIR: docs. Versão vigente3.0.3 pela correção de colisões da Agenda na revisão final.

**Situação:** inclusão dos804 caminhos comprovada no commit inicial e41d2058f81e90781b2b9646ae1eded49a5009fe, árvore 4edb38434da2bef47a63c9eb30aef3cfabc06e2e, idêntica ao índice preparado. Controle incorporado à mesma unidade antes do push normal autorizado. Revisão independente detectou eventos longos sobrepostos na mesma faixa; correção por intervalos visuais/faixas estáveis, altura definida e nome acessível completo, reconferida sem novos achados. Detalhe conserva o texto integral.

**Validações:** três testes novos e tipos aprovados; Atlas MVP/Global/percurso05/fidelidade aprovados (73 telas/207 ações/365 estados/20 contextos modais, sem erros ou rede externa). Build webpack3.0.3 e128 testes gerais aprovados em cópia local;128 arquivos de fontes/recursos e cinco configurações idênticos.905 referências locais sem destinos ausentes; diff --check aprovado.34 materiais históricos movidos conservam conteúdo (30 idênticos em bytes/quatro com fins de linha normalizados). Backend local encerrado; testes autenticados anteriores são evidência histórica3.0.0 e não uma nova execução.

**Contador:**145; último marco100/próximo200. **Unidades prontas para commit:** nenhuma pendência desta entrega. Reconstrução visual, TLS, Conta, Kanban e Agenda incluídos no objeto Git conferido acima; as pendências dos marcos anteriores ficam substituídas por esta prova. **Próximo passo:** push normal autorizado da branch codex/novo-layout e confirmação de igualdade entre hash local/remoto; revisão do aplicativo pelo usuário. Nenhum merge ou deploy incluído. [Registro da publicação](registros/registro-v3.0.3-2026-10-20-imp-publicacao-layout-fun-consolidacao-interface-e-agenda.md). Marcos abaixo são históricos.

## Setas do fluxo de Acordos — v3.0.2 — 2026-10-20

**Objetivo/situação:** concluído localmente: três setas (topo, centro, base) por intervalo no Kanban do aplicativo, sem alterar as dimensões da grade. Versão vigente 3.0.2; DOCS_DIR: docs. Branch codex/novo-layout/base de44ca8; amplo trabalho anterior preservado.

**Arquivos/decisão:** agreements-workspace.tsx e agreements-layout.css. Centro em 50%, base a 23px; largura20px ocupa o intervalo existente. Ícones decorativos, sem clique; última coluna e Essência isolada sem setas. Ocultação intermediária e lista mobile preservadas.

**Validação:** tipos aprovados; dez ensaios de geometria com CSS real e estrutura representativa, cinco larguras/duas alturas. Autorrevisão focal; sem revisão independente, build ou jornada autenticada nova. Sem bloqueio. [Registro](registros/registro-v3.0.2-2026-10-20-imp-kanban-acordos-fun-setas-fluxo.md).

**Contador:**144; último marco100/próximo200. **Unidade pronta para commit:** ajuste de setas do Kanban; sugestão: fix(acordos): alinhar setas no topo centro e base do kanban. Pendências anteriores permanecem registradas nos marcos abaixo. Nenhum commit/push/deploy. **Próximo passo:** revisar Acordos no aplicativo; publicação somente quando autorizada. Ferramentas locais suficientes; sem consulta de biblioteca ou instalação adicional.

## Restauração pontual da árvore na Conta — v3.0.1 — 2026-10-20

- +**Versão vigente:**3.0.1. **DOCS_DIR:**docs. Branch codex/novo-layout, referência de44ca8; amplo trabalho anterior preservado e sem commit/push/deploy.
- +**Objetivo e aceite:** restaurar somente a ilustração original em /conta sem sessão, dentro do layout novo. Autorização explícita do usuário permite essa exceção pontual à remoção visual anterior. Tamanho280px no computador/160px no celular; frases10s e funções preservadas. Sem alteração de modais.
- +**Situação e arquivos:** concluído localmente. application-shell.tsx reutiliza Next Image e imagem original; layout-system.css dimensiona a ilustração; product-ui.js/product.css sincronizam Atlas01/02. getUser e showTree={!user} preservados; recuperação, boas-vindas e outras rotas não recebem a árvore restaurada.
- +**Validação:**12 testes de layout/reflexões aprovados no servidor local3000 em operações somente leitura; tipos e sintaxe do Atlas aprovados, inspeção em1440/640/390px sem overflow. Atlas01/02 computador/celular e ausência em72 conferidos. Autorrevisão focal/diff. Servidor isolado3100 não respondeu em120s; alternativa temporária documentada. Sem nova jornada autenticada ou build de produção nesta alteração visual.
- +**Evidências e próximo passo:** [registro](registros/registro-v3.0.1-2026-10-20-imp-conta-fun-restauracao-arvore.md) e [galeria com nove prints](../wireframes/comparacoes/v3.0.1-2026-10-20-conta-arvore/index.html). Atualizar /conta para revisão. Aplicativo3000 mantido. Fontes e galerias anteriores preservadas. Regra permanente de modais continua no [inventário](funcionalidades/modais-interface.md).
- +**Contador de interações concluídas:**143, a partir de142. Último marco de over-engineering100; próximo200. **Pendências de commit:** unidade visual3.0.0 e correção TLS anteriores mantidas; restauração pontual da árvore em3.0.1 pronta como unidade separável. Sugestão: fix(conta): restaurar ilustração da árvore no layout novo. Nenhum commit criado.
- +**Ferramentas:** Superpowers entendimento/TDD/verificação proporcionais; Context7 Next16.2.9 (catálogo disponível; projeto16.3.6 preservado), imagem responsiva e preload. Pesquisa local delimitada; sem necessidade de pesquisa avançada Octocode ou instalação adicional.
- +## Marco anterior — reconstrução integral validada em18/10/2026
-

## Marcos históricos — a referência atual é o primeiro bloco deste documento

## Reconstrução do Layout novo — v3.0.0 — 2026-10-18

**Versão vigente:** 3.0.0. **DOCS_DIR:** docs. **Git:** codex/novo-layout, referência de44ca8; alterações preexistentes e reorganização dos protótipos preservadas. Sem commit/push/deploy.

**Objetivo e aceite:** remover a apresentação antiga de todas as rotas; reconstruir interiores e modais conforme telas/layout-novo, preservar funções reais e sinalizar todo esboço. Aplicativo e Atlas usam somente a composição viva nova; documentos/galerias antigos continuam históricos. Não reintroduzir o primeiro layout sem nova solicitação.

**Regra permanente:** identificar modais no Atlas, nas fichas e documentações, com título, gatilho, origem, conteúdo, permissão, integração real/esboço, resultado e fechamento. Navegação para rota não é modal. [Contrato e inventário](funcionalidades/modais-interface.md).

**Situação:** entrega local concluída, revisada e validada; manifestos/build3.0.0, galeria e limpeza conferidos. Shell/entrada, Núcleos/Início, Agenda/Pessoas/Convites, Acordos/detalhes e controles reconstruídos. CSS antigo e dependências de fontes antigas removidos. Modais nativos, ícones fortes coloridos, movimento reduzido, foco/retorno e estados compartilhados.

**Validações:** 122 testes gerais aprovados; 94 cenários autenticados consolidados (66 da rodada ampla, 24 corrigidos/reexecutados, dois de registros consecutivos e dois de fidelidade protegida; rodadas focais adicionais aprovadas). Tipos, build webpack dos fontes finais e análise de CSS aprovados. Atlas: 73 telas, 207 ações, 365 estados, 41 referências históricas, 20 contextos modais e três rotas protegidas comparadas, sem erros ou chamadas externas. Visão global, MVP e percurso da proposta aprovados.

**Evidências:** 170 capturas do aplicativo (85 capturas de modais, 27 rotas autenticadas, sete páginas públicas e larguras de 390/640/768/1024/1440 px), 176 do Atlas (86 telas/contextos e 90 capturas de modais), 40 da referência e 20 anteriores: 406 imagens e 20 comparações por área/dispositivo. Modais têm título, gatilho e origem no manifesto; a captura é recortada no diálogo.

**Decisões vigentes:** páginas/ações validam sessão, vínculo e papel; shell é apresentação. Revalidação preserva códigos/feedback, e sucessos renovam só o formulário pertinente com identidade persistida. Semana é funcional; mês/dia/recorrência/externos são futuros. Árvore/Memórias/Conexões/Perfis/Manifesto/Cuidado e evolução individual continuam esboços, sem persistência ou progresso fictício.

**Arquivos principais:** src/app/globals.css e layout-system.css; src/shared/components/application-shell.tsx, ui/action-dialog.tsx e route-state.tsx; páginas de src/app; features agreements/calendar/controls/invitations/onboarding/auth/preview; Atlas product-ui.js/product.css/atlas.js; scripts de captura/galeria e testes. Inventário completo no registro.

**Ferramentas e limites:** Superpowers entendimento/plano/execução/depuração/revisão/verificação; checklist React e Context7 React/Next/Playwright consultados conforme versões. OctocodeCLI19.1.0 já disponível; pesquisas locais delimitadas complementam a navegação. Testes autenticados somente no Supabase local. Traces desativados por NOS_DISABLE_TRACE=1 devido trava de gravação no Windows; padrão preservado. Build em cópia C: comparada por SHA-256 para contornar trava no G:. Sem certificação de novo deploy, banco remoto, SMTP/recebimento externo ou login pessoal.

**Fechamento:** 406 PNGs válidos e únicos;20 comparações/filtros/busca/celular aprovados;1.431 links locais sem destinos ausentes. Três fixtures residuais e três cópias temporárias removidas;zero contas de teste e zero Núcleos da galeria após a limpeza. Supabase local encerrado com backup. **Próximo passo executável:** usuário revisar aplicativo3000, documentação3400 e referência4177 mantidos; depois, com autorização, preparar os commits atômicos. Sem bloqueios funcionais conhecidos no escopo validado.

**Contador de interações concluídas:** 142, a partir de141. Último marco de over-engineering100; próximo200. **Unidades prontas para commit:** reconstrução integral do Layout novo com Atlas/modais/esboços/frases10s, testes e documentação; correção TLS local separável. Nenhum commit criado. Sugestão visual: feat(layout): reconstruir o Nós integralmente no novo layout.

**Índice:** [registro v3.0.0](registros/registro-v3.0.0-2026-10-18-imp-reconstrucao-layout-novo-fun-interface-e-modais.md) · [plano](planos/reconstrucao-layout-novo-2026-10-18.md) · [galeria](../wireframes/comparacoes/v3.0.0-2026-10-18-layout-novo-integral/index.html) · [modais](funcionalidades/modais-interface.md) · [frontend](../../README.md#arquitetura-e-decisões-técnicas) · [histórico](historico.md) · [Brag](../brag/brag.md) · [Atlas](../wireframes/atlas/index.html).

## Correção de login local e auditoria de banco — v2.0.2 — 2026-10-18

**Objetivo e aceite:** restaurar comunicação local com Auth e conferir contratos de banco sem modificar dados. **Versão vigente:**2.0.2. **DOCS_DIR:** docs. Branch codex/novo-layout, base de44ca8; mudanças anteriores preservadas.

**Causa e entrega:** Node 24.15.0 rejeitava a cadeia TLS com UNABLE_TO_VERIFY_LEAF_SIGNATURE. Scripts dev/start passam a usar node --use-system-ca, preservando validação de certificado. Servidor reiniciado e mantido em http://127.0.0.1:3000. Nenhum segredo/configuração global ou banco alterado.

**Validações:** GET Auth 200 com certificados do sistema; formulário local chega ao Auth sem falha de transporte. Dez testes de autenticação/rotas e análise de tipos aprovados; autorrevisão e git diff --check aprovados. Auditoria remota somente leitura: nove migrações presentes, 15 tabelas com RLS, 26 RPCs com permissões esperadas e 27 consultas com colunas autorizadas. Credencial do cofre existente usada sem exposição.

**Limites e próximo passo:** usuário deve confirmar login com sua própria conta após atualizar /conta; não foi testada sua senha. Sem escrita nas funções, criação de contas, nova migração ou deploy. Esboços e evolução individual continuam pendentes conforme marco visual. Build/start de produção não repetidos.

**Contador de interações concluídas:**141; último marco100, próximo200. **Unidades prontas para commit:** unidade visual anterior com frases de 10s; correção do transporte TLS local, separável como fix(auth): corrigir conexão TLS local com o Supabase. Nenhum commit/push/deploy realizado.

**Ferramentas e índice:** Superpowers depuração/verificação e Context7 Node24; pesquisas locais delimitadas, sem necessidade de pesquisa avançada Octocode nesta correção. [Registro v2.0.2](registros/registro-v2.0.2-2026-10-18-imp-conexao-supabase-fun-correcao-login-local.md) · [histórico](historico.md) · [frontend](../../README.md#arquitetura-e-decisões-técnicas). Demais índices preservados nos marcos anteriores.

## Ajuste concluído — frases da Conta — v2.0.1 — 2026-10-18

**Objetivo e aceite:** cada frase de /conta dura 10 segundos; pausa, retomada, sorteio e movimento reduzido preservados. **Versão desse marco:**2.0.1. **DOCS_DIR:** docs. Branch codex/novo-layout, base de44ca8; alterações anteriores preservadas, sem commit/push/deploy.

**Arquivos e decisão:** account-reflections.tsx usa 10_000 ms, alinhado às animações existentes de 10s; testes, manifestos e README atualizados. Sem mudança de dados ou dependências.

**Validações recentes:** teste de limite falhou antes da correção nos dois dispositivos; após o ajuste, oito testes de frases e análise de tipos aprovados. Autorrevisão pontual e git diff --check aprovados. Sem bloqueios; build não repetido.

**Contador de interações concluídas:**140; último marco de over-engineering100, próximo200. **Unidade pronta para commit:** migração integral do Layout atual com ajuste das frases para 10 segundos, testes, Atlas e registros. Pendência anterior mantida; nenhum commit efetuado.

**Próximo passo executável:** conferir /conta e a galeria e, mediante autorização, preparar a publicação da unidade visual. **Ferramentas:** ferramentas existentes reutilizadas, sem instalação adicional. **Índice adicional:** [registro v2.0.1](registros/registro-v2.0.1-2026-10-18-imp-frases-conta-fun-duracao-dez-segundos.md). Plano, histórico, galeria e ferramentas da migração estão no marco abaixo; suas validações pertencem à entrega v2.0.0.

## Marcos históricos anteriores

As versões e pendências abaixo preservam as datas de seus registros; o primeiro bloco deste documento é a referência atual.

## Entrega local concluída — Layout atual — v2.0.0 — 2026-10-18

**Objetivo e aceite:** migrar todas as famílias de rotas para a referência telas/layout-novo, preservar funções e dados reais, oferecer esboços explícitos e manter navegação, responsividade, acessibilidade e Atlas coerentes. **Situação:** implementado, revisado e validado localmente. **Versão desse marco:**2.0.0. **DOCS_DIR:** docs. **Git:** branch codex/novo-layout, base de44ca8; trabalho local sem commit/push/deploy. Reorganização preexistente dos protótipos preservada.

**Entrega:** estrutura compartilhada lateral/inferior, entrada pública, Núcleos/Início, agenda, pessoas/convites, Acordos em Kanban/Painéis/lista e detalhes/registro/termos/gestão, configurações/privacidade/conta/ajuda/saída, carregamentos/erros/404. Ícones fortes coloridos, feedback e animações com movimento reduzido. Sem nova dependência ou migração.

**Decisões vigentes:** apresentação cliente recebe conteúdo de servidor; validações de sessão, vínculo, participação e administração permanecem nas páginas/ações. Os seis esboços protegidos de Árvore/Memórias/Conexões/Perfis/Manifesto/Cuidado e notificações não persistem nem enviam dados. Categorias atuais de Acordos não comprovam evolução individual; critérios das passagens Proposta → Hábito → Experiência → Essência continuam pendentes. Desenhos/galerias anteriores são históricos.

**Arquivos principais:** src/shared/components/application-shell.tsx; src/app/layout-system.css; OnboardingShell; src/app/nucleos; src/features/agreements; src/features/preview; testes de layout/navegação e verificadores do Atlas. Fontes do protótipo indicadas em telas/layout-novo; origem antiga em telas/layout-inicial.

**Validações:**122 testes gerais aprovados;87 cenários autenticados consolidados e1 dispensa prevista após reexecução dos seis casos corrigidos.26 rotas positivas com títulos conferidos,62 capturas autenticadas e21 públicas, incluindo390/640/768/1024/1440px; negativas de vínculo e rascunho não persistido. Tipos e build webpack2.0.0 aprovados após manifestos na cópia local comparada por SHA-256; JSONs alinhados.841 alvos Markdown e165 PNGs únicos conferidos. Atlas73 telas/207 ações/365 estados, MVP/Global/proposta aprovados; zero erros/rede. Revisão independente e autorrevisão, achados corrigidos. Galerias históricas preservadas. Zero contas temporárias routing/invite/peer e zero Núcleos da galeria após limpeza.

**Limites e bloqueios:** nenhum bloqueio desta entrega local. Os módulos e passagens futuros permanecem pendentes; novo deploy/banco remoto/SMTP/recebimento externo não certificados. A referência e o Atlas são ilustrativos. A galeria não representa uma medição pixel a pixel de arquivos históricos.

**Próximo passo executável:** usuário revisar visualmente a aplicação e a galeria; mediante autorização, preparar commit/push desta unidade. A evolução funcional seguinte requer definir critérios, consentimento e dados das três passagens individuais antes de alterar o banco.

**Contador de interações concluídas:**139, a partir de138. Último marco de over-engineering100; próximo200. **Unidade pronta para commit:** migração integral do Layout atual, funcionalidades existentes preservadas, seis esboços, testes, Atlas e registros. Sugestão: feat(layout): migrar todo o Nós para a nova experiência visual. Não remover esta pendência apenas por diretório limpo; comprovar inclusão no objeto Git quando houver autorização.

**Ferramentas:** Superpowers entendimento/planejamento/execução com subagentes/TDD/depuração/revisão/verificação/fechamento e checklist React. Context7 Next16.2.9, versão16.3.6 ausente do catálogo e preservada. OctocodeCLI19.1.0 disponível, grafo parcial complementado localmente. Docker/Supabase usados somente para fixtures locais. Supabase local encerrado com backup após limpeza das fixtures. Aplicativo em http://127.0.0.1:3000 e documentação em http://127.0.0.1:3400 para revisão local.

**Índice:** [registro v2.0.0](registros/registro-v2.0.0-2026-10-18-imp-layout-atual-fun-migracao-integral.md) · [plano concluído](planos/novo-layout-2026-10-18.md) · [galeria](../wireframes/comparacoes/v2.0.0-2026-10-18-layout-atual-tela-01-a-tela-73/index.html) · [histórico](historico.md) · [Brag](../brag/brag.md) · [Atlas](../wireframes/atlas/index.html).

## Publicação Git autorizada — fluxo completo de Acordos — v1.1.0 — 2026-10-18

**Objetivo e autorização:** commit e push da unidade documental que define Proposta → Hábito → Experiência → Essência e sincroniza os documentos e o Atlas. Publicação autorizada pelo usuário nesta interação. Sem implantação do aplicativo, operação de banco ou incremento de versão.

**Situação:** inclusão dos 23 arquivos conferida no commit inicial 385321b4547b169cd658bfb6a8231f5dc1850f47, árvore 24a62597f3c42d40e97003898e13793ce49080bd, idêntica ao índice preparado. Branch main/base 69888b8; fetch origin confirmou divergência 0/0 antes da preparação. Controle incorporado à mesma unidade antes do push normal autorizado.

**Descrição abrangente:** ordem obrigatória e evolução por pessoa; significado das quatro etapas; distinção do ciclo operacional; consentimento, gestão e legado; critérios das três passagens ainda pendentes; visão, fluxo, catálogo, dados, roteiro e Atlas coerentes; histórico de decisões preservado e implementação não presumida.

**Validações desta publicação:** 929 referências locais conferidas; sintaxe dos dois arquivos JavaScript aprovada; verificadores de MVP, visão global e percurso 05 aprovados com 73 telas preservadas e nenhum erro ou chamada externa; git diff --check aprovado. Autorrevisão do diff e revisão independente da unidade documental concluídas. Não há alteração de fontes do aplicativo, migrações, dependências ou manifestos; validação concentrada na documentação e no Atlas.

**Contador de interações registradas:**138:136 da entrega anterior, uma solicitação de redação atendida e esta publicação. Último marco100/próximo200.

**Unidades prontas para commit:** nenhuma pendência desta entrega. A inclusão foi comprovada no objeto Git acima; as referências a esta unidade ainda não commitada nos marcos anteriores ficam substituídas por essa comprovação.

**Próximo passo executável:** confirmar o hash definitivo e a igualdade com origin/main após o push; em seguida, aplicar a redação sugerida no Como funciona do Kanban, conforme solicitação posterior do usuário.

**Índice:** [contrato completo](funcionalidades/fluxo-proposta-habito-experiencia-essencia.md), [registro da unidade e publicação](registros/registro-v1.1.0-2026-10-18-imp-documentacao-acordos-fun-fluxo-proposta-habito-experiencia-essencia.md) e [histórico](historico.md).

## Direção vigente — fluxo completo de Acordos — v1.1.0 — 2026-10-18

**Objetivo e escopo:** documentar a decisão autorizada Proposta → Hábito → Experiência → Essência como ordem obrigatória da evolução da pessoa na prática apoiada pelo Núcleo. Inclui significado das quatro etapas, limites, substituição de categorias independentes, referências conceituais e roteiro/Atlas. Não inclui implementação de fontes do produto, banco, migração ou mudança de votação.

**Critérios de aceite:** sequência e caráter individual explícitos; sem entrada direta em Experiência nem salto para Essência no novo desenho; distinguir evolução de situação operacional; registrar critérios de transição ainda abertos e incompatibilidade do formulário atual; preservar história e inventário; referências e verificadores documentais aprovados.

**Situação:** entrega documental concluída, revisada e validada. Progresso individual e transições ainda não implementados. A versão do aplicativo permanece **1.1.0**; não incrementar por edição documental. **DOCS_DIR:** docs. **Git:** main, base 69888b8; checkout inicialmente limpo. Na entrega documental original não houve autorização de commit/push/deploy; o commit e push desta unidade foram autorizados no marco de publicação acima.

**Decisões:** Proposta é entrada; Hábito e Experiência são degraus da mesma prática; Essência vem depois de Experiência. A pessoa é a referência do avanço; não promover todos por inferência. Aceites individuais e gestão administrativa sem votação coletiva preservados. Critérios antigos de Essência exigem compatibilização; tempo/limiares não foram definidos nesta autorização.

**Bloqueios e pendências funcionais:** fechar as três passagens, confirmação/consentimento, evidências/histórico individual, representação de pessoas em etapas diferentes, exceções e legado. O aplicativo atual ainda permite propor habit/experience diretamente; não está adaptado ao novo percurso.

**Próximo passo executável:** definir com o usuário os critérios das três passagens, seus responsáveis/consentimentos e evidências individuais; depois, detalhar dados, legado e implementação em escopo próprio.

**Validações:**924 referências locais de21 arquivos Markdown alterados/novos conferidas, sem links quebrados; sintaxe dos dois arquivos JavaScript do Atlas e git diff --check aprovados. Verificadores MVP/Visão global/percurso05 aprovados após as correções;73 telas e atribuição única preservadas, sem erros de navegador ou chamadas externas. Autorrevisão e revisão independente concluídas; dois achados do Atlas/roteiro corrigidos e reconferidos. Não executados testes de aplicativo/banco: fontes do produto, migrações, dependências e manifestos preservados.

**Contador de interações registradas:**136, a partir do último valor persistido135. Interações anteriores de laboratório/auditoria dispensadas de documentação não foram reconstituídas ou contadas retroativamente. Último marco de over-engineering100; próximo200.

**Unidade pronta para commit:** documentação do fluxo individual Proposta → Hábito → Experiência → Essência, com referências e Atlas. Sugestão: docs(acordos): definir fluxo individual de proposta a essência. A unidade permanece não commitada; confirmar sua inclusão no objeto Git antes de remover esta pendência.

**Ferramentas desta entrega:** skills locais de planejamento, revisão e verificação disponíveis e aplicadas. Pesquisa documental local; sem necessidade de documentação de bibliotecas ou pesquisa avançada de dependências. Nenhuma instalação/configuração de ferramenta foi alterada.

**Índice desta decisão:** [contrato completo](funcionalidades/fluxo-proposta-habito-experiencia-essencia.md), [registro](registros/registro-v1.1.0-2026-10-18-imp-documentacao-acordos-fun-fluxo-proposta-habito-experiencia-essencia.md), [administração](funcionalidades/administracao-participacao.md), [Testes de caixa preta do comportamento atual](funcionalidades/administracao-caixa-preta.md), [proposta](funcionalidades/proposta-habito.md), [roteiro](planos/mvp.md), [guia do Atlas](../wireframes/guia.md), [cobertura](../wireframes/cobertura.md), [fidelidade](../wireframes/fidelidade.md), [histórico](historico.md) e [Brag](../brag/brag.md).

Os resumos abaixo são marcos anteriores e não autorizam ignorar esta nova direção ou tratar sua implementação como concluída.

## Publicação autorizada — reflexões da Conta e registros operacionais — 2026-10-15

**Escopo:** 200 frases incorporadas em `src`, sem dependência do TXT; uma por vez, 7 segundos, transições/barra sincronizadas, pausa com tempo restante, sorteio por carregamento e novo sorteio a cada ciclo, sem repetição consecutiva na fronteira. Inclui testes e registros operacionais pendentes da correção online do encerramento. Sem novo registro funcional, conforme dispensa documental do usuário. Versão 1.1.0 preservada.

**Validação da publicação:** tipos no repositório e build webpack/114 testes gerais na cópia local aprovados; 126 arquivos de fontes/testes idênticos por SHA-256. A primeira tentativa com servidor dev apresentou expiração de navegação durante compilação/recarga; suíte completa em produção passou. Inspeção visual desktop/celular e revisão independente da funcionalidade concluídas anteriormente nesta entrega. **Situação:** inclusão dos 13 caminhos conferida no commit inicial be5cb387938748e4475cc38c249fd39cd34469b3, árvore 164066adaa4427eb94e8f217e128148c769ceef3 idêntica ao índice preparado, na branch main/base 6efc4c0. Controle incorporado ao mesmo commit antes do push normal autorizado. **Unidades prontas para commit:** nenhuma pendência desta entrega; referências abaixo a registros ainda não commitados são históricas e ficam substituídas por esta comprovação. **Contador:**135; último marco100/próximo200. Próximo passo: confirmar publicação no GitHub; esta operação não certifica novo deploy ou banco remoto. Hash definitivo e igualdade com origin/main serão confirmados no encerramento.

## Estado atual — correção online do encerramento — v1.1.0 — 2026-10-15

**Objetivo/aceite:** investigar e corrigir impossibilidade de encerrar Núcleo existente pelo aplicativo online. **Causa confirmada:** interface6efc4c0 publicada no Netlify, mas função close_nucleus e migração20261015120000 ausentes no Supabase remoto (oito migrações). **Correção:** migração versionada aplicada em transação pela API oficial e cache de esquema atualizado; agora nove migrações, conteúdo idêntico ao arquivo e permissões conferidas. Sem alteração de fontes/versão/deploy manual.

**Validações:** oito grupos online com duas contas temporárias e formulário HTTP publicado: login, preparação de conteúdo, negativa a membro comum, nome incorreto, falta de ciência, encerramento correto, perda de acesso/convite e histórico preservado. Impressões digitais dos dados existentes iguais antes/depois da migração. Limpeza final: um Núcleo/dois vínculos reais preservados, zero contas temporárias closure. Não foi jornada integral por cliques. Autorrevisão operacional; sem nova revisão independente. Context7 PostgREST consultado; Superpowers depuração/verificação aplicados.

**Próximo passo:** usuário atualizar a página e, como administrador, decidir se encerra o Núcleo real. SMTP/recuperação e demais limites do piloto não foram certificados. Branch main/6efc4c00d56b50c45cdb8fba11dd272ae82204f2; publicação Git anterior confirmada, agora banco alinhado à função de encerramento. **Contador:**134; último marco100/próximo200. **Unidade pronta para commit:** somente registros desta correção operacional; sugestão `docs(deploy): registrar correção e validação online do encerramento`. Nenhum novo commit/push. **Índice:** [registro](registros/registro-v1.1.0-2026-10-15-03-imp-correcao-online-fun-encerramento-nucleo.md), [Testes de caixa preta](funcionalidades/administracao-caixa-preta.md), [contrato](funcionalidades/administracao-participacao.md), [histórico](historico.md). Os limites de migração remota nos marcos anteriores descrevem o estado antes desta correção.

**Versão vigente do projeto:** 1.1.0

**DOCS_DIR:** `docs`

**Atualizado:** 2026-10-18

## Publicação Git autorizada — v1.1.0 — 2026-10-15

**Objetivo/aceite:** commit e push abrangentes de todo o trabalho local autorizado. **Situação:** inclusão das89 alterações comprovada no objeto Git inicial; controle incorporado ao mesmo commit antes do push normal autorizado. Branch main/base ebe8237; fetch confirmou igualdade0/0.124 arquivos de fontes/recursos/testes conferidos na cópia por SHA-256; tipos/build webpack e106 testes gerais aprovados novamente. Atlas controles/visão global/MVP aprovados;42 PNGs e200 frases sequenciais conferidos. Sem nova operação de banco/deploy.

**Escopo:** encerramento administrativo, árvore opcional, layout de Conta, rodapé, carregamentos acessíveis, testes/migração, Atlas/galerias, conteúdo editorial e registros operacionais anteriores. Versão1.1.0 preservada. **Contador:**133; último marco100/próximo200. **Unidades prontas para commit:** nenhuma pendência desta entrega: encerramento, árvore opcional, rodapé/carregamentos, conteúdo editorial e registros operacionais incluídos no objeto inicial11707b907cb296e754ebb900670a5bec3e9ead7d, árvorea859683bfc855329e81cdabb1c16bc6e4c5ee974, com89 arquivos conferidos contra o índice. As menções de pendências nos marcos abaixo são históricas e estão substituídas por esta comprovação. Controle incorporado ao mesmo commit antes do push normal; hash definitivo/igualdade remota reportados no encerramento. **Próximo passo operacional:** aplicar a nova migração e verificar a função online mediante autorização; publicação Git não comprova deploy/banco. **Índice:** [registro desta publicação](registros/registro-v1.1.0-2026-10-15-02-imp-publicacao-git-fun-encerramento-interface.md); demais contratos/galerias no marco abaixo.

## Entrega funcional — encerramento administrativo — v1.1.0 — 2026-10-15

**Objetivo/aceite:** administrador encerra para todos, revoga convites e preserva histórico armazenado/contas. **Situação:** unidade funcional local concluída, revisada e validada. Branch main/base ebe8237. DOCS_DIR preservado; alterações locais anteriores reconhecidas e preservadas.

**Arquivos/decisões:** tela73 Pessoas, ação de servidor, formulário compartilhado e retorno a Seus Núcleos; nova função close_nucleus em20261015120000, com validação de administração/nome após trava. Remove vínculos/nomeações e revoga convites, sem apagar conteúdo ou contas, sem sorteio ou reabertura. Atlas73, ficha/percursos/visão global, MVP05, galeria e contratos sincronizados; sem dependências novas.

**Validações:** TDD com falha inicial de função ausente;105 testes SQL (24 novos),10 autenticados desktop/celular, typecheck e build webpack aprovados. Cópia temporária de produção comparada por SHA-256. Atlas73/MVP05 e visão global sem erros/overflow. Revisão independente estática e autorrevisão sem achados pendentes. Verificador histórico de fidelidade exige sessão, tentativa sem cookies não aprovada; fluxo novo conferido em testes autenticados/capturas.

**Ferramentas:** Superpowers entendimento/TDD/depuração/revisão/verificação e checklist React; Context7 Supabase consultado; OctocodeCLI19.1.0 grafo sintático parcial complementado por leitura. Supabase/Docker locais; nova migração aplicada e histórico local alinhado. Nenhuma operação remota.

**Fechamento:** zero contas temporárias routing/administration conferidas no banco; Supabase local encerrado com `backup=true`. Tipos reconferidos na versão1.1.0; manifestos coerentes,11 referências locais da galeria válidas e `git diff --check` aprovado. Verificadores de controles, visão global e MVP aprovados; revisão independente final de Atlas/testes sem novos achados. Serviços de desenvolvimento preexistentes preservados.

**Limites/próximo passo:** publicar código e aplicar nova migração mediante autorização, depois comprovar online. Núcleo real não foi encerrado; produção permanece na versão publicada anterior. Sem tela de arquivo/reabertura ou nova política de retenção. **Contador:**132; último marco100/próximo200. **Unidade pronta para commit:** encerramento administrativo do Núcleo com preservação de histórico; sugestão `feat(nucleos): permitir encerramento administrativo com histórico preservado`. Pendências anteriores de árvore opcional e registros online continuam separadas; nenhum commit/push nesta tarefa.

**Índice:** [registro](registros/registro-v1.1.0-2026-10-15-imp-administracao-nucleo-fun-encerramento-coletivo.md), [contrato](funcionalidades/administracao-participacao.md), [Testes de caixa preta](funcionalidades/administracao-caixa-preta.md), [galeria](../wireframes/comparacoes/v1.1.0-2026-10-15-encerramento/index.html), [histórico](historico.md), [Brag](../brag/brag.md).

## Marco anterior — árvore opcional — v1.0.1 — 2026-10-15

**Objetivo/aceite:** remover painel ilustrado persistente após acesso, preservar árvore em Conta sem sessão e boas-vindas, sem coluna vazia. **Situação:** alteração visual local concluída; versão PATCH. Branch main/base ebe8237. DOCS_DIR preservado.

**Decisões/arquivos:** OnboardingShell showTree=false, coluna 672px; Conta reutiliza getUser existente e exibe árvore apenas sem usuário; subpáginas de segurança recebem shell sem árvore. globals.css, páginas Conta, Atlas product-ui.js/product.css, manifestos e registros sincronizados. Rodapé, loading, auth-form e registros online preexistentes preservados.

**Validações:** tipos, 36 testes Playwright desktop/mobile, 12 combinações públicas em 390/640/1440px (árvore/main/overflow), sintaxe JS, visão global Atlas73 telas sem erros/chamadas externas. Build de produção webpack aprovado (19 páginas estáticas e rotas dinâmicas geradas). Autorrevisão e revisão independente estática sem bloqueio. Não executada nova jornada autenticada com banco.

**Ferramentas:** Superpowers entendimento/TDD proporcional/revisão/verificação; Context7 padrão de renderização condicional compatível (sem React19.3 exato no catálogo); OctocodeCLI19.1.0 grafo parcial complementado por busca local. Sem novas dependências.

**Próximo passo:** conferir com conta confirmada e publicar apenas mediante autorização. Sem operação remota nesta interação. **Contador:**130; último marco100/próximo200. **Unidades prontas para commit:** (1) ajuste visual árvore opcional, sugestão `fix(ui): reservar árvore à entrada e centralizar telas internas`; (2) registros operacionais/alterações locais anteriores continuam pendentes e não foram incorporados em commit nesta tarefa. **Índice:** [registro](registros/registro-v1.0.1-2026-10-15-imp-layout-interno-fun-arvore-opcional.md), [galeria](../wireframes/comparacoes/v1.0.1-2026-10-15-arvore/index.html), [histórico](historico.md), [Brag](../brag/brag.md).

## Marco anterior — deploy online — v1.0.0 — 2026-10-15

**Objetivo/aceite:** tornar funcional o link online com aplicação e banco compatíveis e comprovar o percurso com duas contas descartáveis. **Resultado:** aplicativo publicado em [noslife.netlify.app](https://noslife.netlify.app), Netlify deploy `6ad055c8a42c00493a8198b9`, branch main/commit `ebe823727a1c609e031a0193d8d6f860ef999884`. Versão1.0.0 preservada, sem alteração de fontes. Os marcos abaixo documentam o estado anterior à operação atual.

**Banco:** duas migrações pendentes aplicadas conjuntamente pela API oficial Supabase; oito versões remotas, conteúdo das novas migrações idêntico aos arquivos locais. Um Núcleo e dois membros existentes preservados; criador convertido em administrador. Snapshot seletivo criptografado local antes da operação; não substitui backup integral nem certifica restauração.

**Validações novas:** onze grupos online aprovados: HTTPS/sessão, login de duas contas pelo formulário, convite, nomeação com aceite, páginas reais, preferência salva pelo site, proposta/participação/teste/momento, termos com novo aceite/ativação sem votação, saída com sucessão e autoria oculta, encerramento e logout. Formulários HTTP e chamadas autenticadas ao banco; não alegar execução integral por cliques. Núcleo e contas de teste removidos, zero contas temporárias. Origem/callbacks de autenticação conferidos. Autorrevisão dos registros e diff; nenhuma nova revisão independente nesta operação.

**Pendências/bloqueios:** SMTP próprio ainda desativado pelo adiamento Google; recebimento externo não certificado. `AUTH_RECOVERY_SECRET` ainda ausente no Netlify. Backup/restauração integral, limites/logs completos, termos/política e rotina de direitos/retenção continuam pendentes. HTTPS e duas contas online deixaram de ser pendências. Piloto integral não liberado; uso central com contas confirmadas comprovado.

**Ferramentas:** Netlify via navegador autenticado, Supabase CLI2.118.0 e API oficial com credencial existente no cofre Windows. A CLI travou ao gerar login temporário do banco; API concluiu transação e conferência. Node com certificados do sistema, sem desativar validação TLS. Nenhuma credencial incluída em registros.

**Próximo passo:** usar o link com conta confirmada; retomar SMTP/recuperação após Google liberar e concluir controles operacionais restantes. **Contador:**129; último marco100/próximo200. **Unidade pronta para commit:** registros da implantação e comprovação online; sugestão `docs(deploy): registrar implantação e validação online do MVP 05`. Não houve novo commit/push. **Índice:** [registro operacional](registros/registro-v1.0.0-2026-10-15-02-imp-deploy-online-fun-administracao-participacao.md), [Testes de caixa preta](funcionalidades/administracao-caixa-preta.md), [plano](planos/mvp-05-administracao.md), [histórico](historico.md), [Brag](../brag/brag.md).

## Marco anterior — publicação Git autorizada — MVP05 — v1.0.0 — 2026-10-15

Usuário autorizou commit/push abrangentes desta unidade funcional. Branch main/base9153223, fetch confirmou igualdade0/0.135 arquivos de código/testes/scripts/manifestos/configurações idênticos à cópia de validação; tipos,106 testes gerais/build de produção e seis verificadores Atlas aprovados novamente.167 caminhos literais,80 PNGs e674 referências locais conferidos. Objeto inicial conferido; controle incorporado ao mesmo commit lógico antes do push normal autorizado. Confirmação do hash remoto no encerramento. Nenhuma pendência de commit desta unidade. Inclusão comprovada no objeto inicial3c71eb584952d52dee5172a88127c6823fa88a51, árvore16c01439fb6694f4a7d3854d289aaa740fb91d23 idêntica ao índice preparado;167 caminhos literais,162 arquivos no diff com cinco renomeações integrais e80 imagens. Pendência retirada somente após essa conferência. Controle incorporado ao mesmo commit lógico antes do push normal. Hash definitivo e igualdade remota de main reportados no encerramento. [Registro de publicação](registros/registro-v1.0.0-2026-10-15-imp-publicacao-git-fun-administracao-participacao.md). Sem incremento de versão, deploy ou operação remota de banco/configuração. Contador128; último marco100/próximo200.

## Entrega vigente — MVP05 administração e participação — v1.0.0 — 2026-10-14

**Objetivo/aceite:** implementar as oito respostas consolidadas e substituir votações coletivas por administração e participação individual. **Situação:** unidade funcional local concluída, revisada e validada; piloto ainda não liberado. Base main/9153223, checkout inicialmente limpo. Versão MAJOR pela mudança incompatível do ciclo/permissões; não certifica estabilidade operacional.

**Entregas:** gestão73 /nucleos/[id]/pessoas, administradores equivalentes/nomeação aceita, convites/nome/propósito/remoção; saída71 confirmada, sorteio atômico/fechamento; preferência67 inicialmente desativada, autoria protegida em momentos/agenda/consultas brutas; ajuda70 responsável/canal manual. Acordos sem votação: publicar não aceita, participação própria, administração inicia teste/ativa/encerra, termos versionados/novo aceite/versão esperada, no-op não redefine consentimento, reentrada não recupera aceite. Históricos anteriores somente consulta. Nova migração20261014120000 aplicada SOMENTE local; históricoCLI local sincronizado. Testes SQL antigos preservados em tests-legacy com cinco blobs idênticos ao HEAD.

**Validações:**81 testes SQL oficiais; oito migrações do zero+68 testes administrativos no banco descartável, removido;106 gerais em produção local,81 autenticados/um dispensado por verificação conjunta de duas larguras; tipos/build webpack e seis verificadores Atlas/fidelidade73 telas/365 estados. Autorrevisão e revisão independente reconferidas após correções. Capturas80 (26antes/28depois Atlas +26app) de exemplos/contas temporárias. Validação usa cópia C:/Users/Efraim/AppData/Local/Temp/nos-mvp05-20261013; startup dos testes adaptado a webpack na cópia, sem mudar a configuração do repositório. Ferramentas Superpowers, Context7 Supabase/RLS e OctocodeCLI19.1.0 grafo sintático parcial, complementado por leituras locais. Nenhuma dependência nova.

**Fechamento da validação:** Fechamento local: seis testes finais dos controles aprovados na versão1.0.0; tipos reconferidos com configuração do repositório e135 arquivos idênticos por SHA-256 na cópia de validação. Apenas o startup de Playwright foi adaptado na cópia para produção webpack. Zero contas temporárias das suítes routing/administration/member/cycle/proposal/controls após limpeza. A suíte geral foi executada pela CLI do Playwright (equivalente ao script test) porque o shim npm da cópia retornou código1 sem diagnóstico; CLI direta aprovou106 testes. Sem alteração de gerenciador ou dependências do projeto. Supabase local encerrado com backup=true confirmado; nenhuma conta temporária das suítes permanece.

**Limites/pendências:** item5 adiado pelo Google (SMTP/recebimento, segredo, HTTPS/origens, limites/logs, backup/restauração, duas contas online). Termos/política completos, retenção/rotina operacional de direitos e suporte ainda reservados, sem duração inventada. Contato configurado não comprova atendimento. Dispositivos/e-mail/chat/mídia/expansões permanecem planejados. Inclusão Git desta unidade comprovada na publicação acima; sem deploy manual ou alteração remota de banco/configuração. Código novo requer migração correspondente no ambiente de uso.

**Próximo passo operacional:** aplicar migração/código coordenadamente no ambiente de uso e retomar prova operacional após liberação do Google, conforme autorização e dependências disponíveis. A confirmação do hash de GitHub desta publicação é reportada no encerramento.

**Contador de interações:**127; último marco100, próximo200. **Unidade funcional:** código, migração, testes, Atlas e registros incluídos no objeto inicial3c71eb584952d52dee5172a88127c6823fa88a51; nenhuma pendência de commit desta unidade. Controle incorporado à publicação acima.

**Índice:** [contrato](funcionalidades/administracao-participacao.md), [Testes de caixa preta](funcionalidades/administracao-caixa-preta.md), [plano](planos/mvp-05-administracao.md), [registro](registros/registro-v1.0.0-2026-10-14-13-imp-administracao-nucleo-fun-participacao-individual.md), [Atlas](../wireframes/atlas/index.html#mvp), [comparação](../wireframes/comparacoes/v1.0.0-2026-10-14-mvp-05-administracao/index.html).

## Marco histórico — contratos MVP05 — v0.16.0 — 2026-10-14

**Publicação documental autorizada:** commit/push abrangentes do contrato consolidado, respostas e substituições. main/base30ea405; fetch confirmou igualdade0/0.27 documentos/669 referências locais reconferidos, sem alteração de código/banco/manifestos. Inclusão comprovada no objeto inicial5602093:28 documentos e árvorecb6e4bd383d69f12e82e367e060d980e047dfb6e idêntica ao índice preparado. Controle incorporado ao mesmo commit lógico antes do push normal; hash definitivo/igualdade remota reportados no encerramento. [Registro desta publicação](registros/registro-v0.16.0-2026-10-14-12-imp-publicacao-git-fun-contrato-administracao.md). Sem implementação/deploy novo neste marco.

**Contrato vigente aprovado — oito respostas consolidadas:** múltiplos administradores/poderes equivalentes; nomeação comum aceita; último administrador que sai transfere automaticamente o papel por sorteio entre restantes; último membro encerra Núcleo/revoga convites. Administração organiza/inicia teste/ativa/encerra acordos; participação e mudança de termos exigem escolha/aceite individual. Nenhuma votação coletiva ou cancelamento por saída no modelo novo. Preservar atividades/conteúdo/humor/notas; preferência geral inicialmente desativada, aplicada às saídas futuras sem reidentificar autoria ocultada. Direitos no MVP pelo suporte com titularidade/terceiros protegidos; alerta de saída explica histórico preservado. Responsável Sintagma Software, sintagmasoftware@gmail.com. Item5 operacional adiado pelo Google. [Contrato canônico](funcionalidades/administracao-participacao.md), [registro consolidado](registros/registro-v0.16.0-2026-10-14-11-imp-contrato-administracao-fun-respostas-consolidadas.md). Sem implementação nova, versão0.16.0 preservada; próximo passo é implementar e sincronizar banco/app/Atlas/testes conforme este contrato, não as regras históricas abaixo.

**Publicação Git concluída em 14/10/2026:** v0.16.0 e decisões até pergunta 4 incluídas em30ea40568082942cdf420a71a7ad4ad3043270b2, hash de main no GitHub conferido igual ao local no encerramento.87 arquivos/46 imagens,106 testes/tipos/build/Atlas/revisão aprovados; sem deploy certificado ou operação remota de banco/configuração. [Registro de publicação](registros/registro-v0.16.0-2026-10-14-02-imp-publicacao-git-fun-rastreabilidade-mvp-05.md). Decisões posteriores sobre votação foram substituídas pelo contrato consolidado e incluídas na publicação documental atual; implementação do novo modelo permanece pendente.

**Histórico substituído das respostas antigas5–10; não executar o próximo passo deste parágrafo.** Definir itens1–4 antes de implementar mutações. Decisões: saída livre; preservar atividades; preferência geral oculta autoria mantendo conteúdo/humor/notas; proposta pendente cancela se original sai; teste encerra com história; ativo abre votação nova dos originais associados, maioria absoluta floor(N/2)+1. Sete dias, maioria aprova imediatamente, prazo sem maioria encerra com história; registros permitidos durante votação. Resposta10: outra saída durante votação pendente abre nova rodada dos restantes, sete dias/novos votos, sem reaproveitar antigos. Próxima pergunta: menos de dois originais associados. Revisões, saídas anteriores, criador/último membro, direitos/suporte/termos pendentes. Item5 operacional adiado pelo Google. Sem mudança funcional; versão0.16.0 preservada.

Índice de decisões adicionais: [resposta5](registros/registro-v0.16.0-2026-10-14-03-imp-contrato-saida-fun-cancelamento-proposta.md), [resposta6](registros/registro-v0.16.0-2026-10-14-04-imp-contrato-saida-fun-continuidade-acordo.md), [resposta7](registros/registro-v0.16.0-2026-10-14-05-imp-contrato-saida-fun-eleitorado-continuidade.md), [resposta8](registros/registro-v0.16.0-2026-10-14-06-imp-contrato-saida-fun-prazo-votacao.md), [resposta9](registros/registro-v0.16.0-2026-10-14-07-imp-contrato-saida-fun-registros-durante-votacao.md), [resposta10](registros/registro-v0.16.0-2026-10-14-08-imp-contrato-saida-fun-reinicio-votacao.md).

Contador atual:126; último marco100, próximo200. Unidades pendentes de commit: nenhuma. Contrato consolidado, substituições e registros incluídos no objeto inicial5602093, com28 documentos/árvore conferidos. Retirada da pendência incorporada ao mesmo commit lógico antes do push autorizado. Entrega funcional anterior incluída em30ea405. [Registro das decisões anteriores](registros/registro-v0.16.0-2026-10-14-imp-contrato-saida-fun-definicao-mvp-05.md).

## Marcos anteriores preservados

## Entrega histórica — MVP05 autonomia e proteção — v0.16.0 — 2026-10-13

**Objetivo/aceite:** conferir cinco telas, implementar orientação/controles viáveis, ordenar e reservar futuro. **Situação:** recorte local concluído; MVP05 parcial e piloto não liberado. main/base c40594f, inicialmente limpo. DOCS_DIR acima. MINOR por cinco novas rotas; sem dependência/migração/permissão nova.

**Mudanças/decisões:** Configurações66 → Privacidade67 OU Conta69 OU Ajuda70 →66, entradas por lista12/Início13. Início13 → orientação71 →13. Sessão conferida por página; saída consulta vínculo próprio e contexto do criador. Recuperação com retorno e logout reusados; consultar orientação e logout conservam associação. Sem remoção, transferência, exportação, preferências ou canal fictícios. Atlas/MVP/Visão global/fichas/cobertura/galeria sincronizados:72 telas,16 percursos,38 recortes/34 planejadas.

**Validações:**106 testes gerais em produção local, oito focados anteriores, quatro autenticados finais desktop/mobile com duas contas; tipos/build webpack; MVP05/MVP/Visão global/sintaxe/diff/links/imagens. Dev100/106 com seis timeouts; produção106/106. Isolamento confere conteúdo not-found/noindex devido a streaming200. Autorrevisão e independente: P2 de entradas Atlas corrigido e reconferido; sem achado funcional restante. 46 capturas finais concluídas após aguardar título específico;125 fontes/recursos/testes/manifestos idênticos por SHA-256 e584 referências locais/galeria válidas. Cópia C:/Users/Efraim/AppData/Local/Temp/nos-mvp05-20261013; fontes e manifestos conferidos por SHA-256 no encerramento, somente config de startup adaptada à produção webpack. Sem operação remota.

**Bloqueios/limites:** saída efetiva/transferência/retenção e dependências, procedimentos de direitos, suporte/termos, preferências e sessões granulares aguardam contrato. SMTP/recebimento externo/segredo, limites/logs, backup/restauração e prova online continuam pendentes de validação no ambiente de uso. Não foram provocadas falhas reais de Auth; somente estados locais e acesso legítimo/negado certificados.

**Próximo passo executável:** definir/aprovar contrato de saída (participante/criador/último membro, decisões e histórico), implementar com testes de concorrência/permissão; em paralelo, concluir operação após credenciais disponíveis no ambiente seguro. Não avançar para remoção/exclusão por inferência.

**Contador de interações:**107; último marco100, próximo200. **Unidade da entrega:** incluída no commit atômico de publicação autorizado em 14/10/2026; nenhuma pendência de commit.87 arquivos/46 imagens comprovados no objeto inicial 5572751 e árvore6efcec131b6e924af9d1df056a9a489de7f1e8fc idêntica ao índice preparado. Controle incorporado ao mesmo commit antes do push. Sem deploy manual.

**Ferramentas:** Superpowers entendimento/plano/TDD/depuração/revisão/verificação e React boas práticas. Context7 Next16.2.9 (catálogo sem16.3.6), versão instalada16.3.6 preservada; autorização/streaming. OctocodeCLI19.1.0 grafo sintático parcial para auth/input, complementado por leitura local; ALLOWED_PATHS apenas no processo. SupabaseCLI2.118.0/Docker locais; nenhuma instalação ou alteração remota. Zero contas temporárias routing/controls após limpeza das duas deixadas pela falha de worker; Supabase local encerrado com backup no fechamento.

**Índice:** [registro](registros/registro-v0.16.0-2026-10-13-imp-controles-autonomia-fun-mvp-05.md), [contrato/testes de caixa preta](funcionalidades/autonomia-protecao.md), [plano](planos/mvp-05-controles.md), [MVP](planos/mvp.md), [galeria](../wireframes/comparacoes/v0.16.0-2026-10-13-mvp-05-tela-66-tela-67-tela-69-tela-70-tela-71/index.html), [verificador](../wireframes/tools/verify-mvp-controls.mjs).

## Publicação Git autorizada — MVP 04 — v0.15.2 — 2026-10-13

**Objetivo ativo:** publicar toda a entrega MVP04 em um commit atômico com descrição abrangente. main, base06edf58; fetch confirmou HEAD/origin/main iguais (0/0). Versão0.15.2 preservada. Autorização explícita de commit/push recebida nesta conversa; sem deploy manual ou banco remoto.

**Escopo:** código de agenda/confirmação/feedback/retorno, testes, Atlas/MVP/Visão global/fichas, reservas futuras,26 capturas, contrato/testes de caixa preta/plano/registros/README/manifestos. Revisão independente da implementação sem achado final.119 arquivos idênticos à cópiaC; 102 testes gerais, tipos e build produção webpack aprovados novamente nesta publicação, verificadores Atlas aprovados. Objeto inicial 38815be conferido:55 arquivos,26 imagens e árvore 8acbf677ee936984a7f2929332cc5c14e290cd71 igual ao índice preparado. Inclusão comprovada; pendência retirada e controle incorporado ao mesmo commit local antes do envio. [Registro de publicação](registros/registro-v0.15.2-2026-10-13-02-imp-publicacao-git-fun-rastreabilidade-mvp-04.md).

**Fechamento Git:** push normal autorizado a origin/main, sem força; identificador definitivo/equivalência remota reportados no encerramento. Próximo passo operacional: implantação/prova online quando autorizadas; pipeline automático exige evidência própria. Contador106 (inclui esclarecimento sobre conclusão e esta publicação); último marco100, próximo200.

## Marcos anteriores preservados

## Entrega vigente — MVP 04 — agenda interna — v0.15.2 — 2026-10-13

**Objetivo/aceite:** conferir Telas14/16/15/17 e funções, concluir pendências viáveis, ordenar caminho e reservar futuro. **Situação:** recorte funcional local concluído, revisado e validado. PATCH para confirmação/feedback/retorno e sincronização; sem regra de negócio nova, rota/tabela/dependência/migração. DOCS_DIR acima; main06edf58, Git inicialmente limpo.

**Entrega e arquivos principais:** página agenda, actions, calendar-event-form e novo calendar-event-actions. Confirmação com nome/consequência/ciência também no servidor; abrir/manter não grava; foco entra/retorna. Respostas de presença compartilham processamento e bloqueio dos botões. Links internos para criar/voltar. Edição explica: texto conserva respostas, mudar horário pede nova resposta aos demais e preserva ator/participantes originais. Banco/RPCs/RLS existentes mantidos; leitura por associação, gestão por autor/criador associado, resposta própria de participante original.

**Atlas:** Agenda14 → Novo16 → Evento/respostas15 → Editar17 opcional → Agenda14. Evento existente abre15 diretamente. Quatro estados da mesma rota. MVP/Visão global/fichas/desenhos/cobertura/guias/contrato/testes de caixa preta/galeria sincronizados; novo percurso no fim sem renumerar anteriores.72 telas,15 percursos,33 recortes/39 planejadas. Mês/dia, recorrência, local, Ainda não sei, sugestão de horário, seleção individual/acesso restrito, notificações, histórico/cancelamento com retenção, vínculo com acordo/Experiência/conversa, memória e calendários externos reservados, sem persistência simulada.

**Validações recentes:**102 testes gerais aprovados; seis autenticados finais v0.15.2 em desktop/mobile comprovam confirmação sem ciência recusada, abrir/manter sem gravação, paginação51 futuros+1 passado, retorno sem criar, validação de horário, criação/recusa/aceite, texto preservando respostas, remarcação redefinindo demais, exclusão de evento/respostas e negativa real RPC/RLS em outro Núcleo/sem autoria. Tipo e build de produção webpack aprovados em cópiaC;119 fontes/testes/scripts/manifestos/configs idênticos por SHA-256. Única adaptação de startup --webpack no playwright.config da cópia (junction rejeitada pelo Turbopack), sem modificar config do repositório. Autenticados build/start também webpack. MVP04/MVP geral/Visão global/MVP03, sintaxe e diff conferidos. Galeria26 imagens (16Atlas antes/depois,4MVP,6app), antes real de06edf58. Links locais novos válidos; verificação ampla ignora expressão dinâmica histórica '+src+' do comparador antigo.

**Revisão e ferramentas:** autorrevisão do diff completo e revisão independente funcional/documental sem bloqueio. Linha extra no estado corrigida; referências vigentes do guia/comparações e escolha/pending no plano esclarecidas. Superpowers entendimento/plano/TDD/depuração/revisão/verificação + boas práticas React. Context7 Next16.2.9 padrão de formulários, catálogo sem16.3.6, versão instalada preservada. OctocodeCLI19.1.0 grafo sintático parcial complementado por leitura, sem instalação adicional. SupabaseCLI2.118.0/Docker exclusivamente local; zero contas temporárias routing/calendar após testes. Encerramento local com backup conferido no fechamento.

**Limites/bloqueios:** falha real de rede/banco não provocada; cinco estados Atlas não certificam falhas externas. Página é fotografia da leitura: recarregar após mudança alheia. Sem prova pública, SMTP/e-mail/calendário externo. Etapas01/02 mantêm dependências operacionais próprias. CópiaC:/Users/Efraim/AppData/Local/Temp/nos-mvp04-20261013 mantida para rastreabilidade, dependências por junction à cópia anterior; arquivos ignorados de teste fora do commit. Sem commit/push/deploy/remoto.

**Próximo passo executável:** quando solicitado, revisar/publicar o commit atômico desta entrega e provar ambiente online. Próximo recorte funcional do roteiro: MVP05 controles, quando solicitado. Não iniciar novas integrações sem contrato específico.

**Contador de interações:**106; último marco auditado100 (baixo,13/10/2026); próximo200. **Unidades pendentes de commit desta entrega:** nenhuma. Inclusão de toda a entrega comprovada no objeto inicial 38815be; controle incorporado ao mesmo commit lógico antes do envio. Título: fix(calendar): concluir MVP 04 e confirmação de remoção. Publicação autorizada no marco acima.

**Índice:** [registro](registros/registro-v0.15.2-2026-10-13-imp-agenda-interna-fun-mvp-04.md), [contrato/testes de caixa preta](funcionalidades/agenda-interna.md), [plano executado](planos/mvp-04-agenda.md), [MVP](planos/mvp.md), [Atlas](../wireframes/atlas/index.html#mvp), [galeria](../wireframes/comparacoes/v0.15.2-2026-10-13-mvp-04-tela-14-tela-16-tela-15-tela-17/index.html), [verificador](../wireframes/tools/verify-mvp-agenda.mjs).

## Publicação Git autorizada — MVP 03 — v0.15.1 — 2026-10-13

**Objetivo ativo:** publicar o conjunto completo do MVP03 em um commit atômico com descrição abrangente. main, base48fdd3d; fetch confirmou igualdade HEAD/origin/main, divergência0/0. Versão0.15.1 preservada.

**Escopo e situação:** código/testes/Atlas/MVP/Visão global/22 capturas/contratos/registros/manifestos da mesma entrega. Autorrevisão completa; revisão independente funcional anterior sem achados finais. 102 testes gerais, tipos/build webpack repetidos em cópiaC com109 arquivos idênticos; quatro verificadores Atlas/sintaxe/diff reconferidos. Autenticados/SQL/jornada ampliada já aprovados na implementação, sem alteração funcional posterior. Registro de publicação documenta validações e limites. Objeto inicial a775abd inspecionado: 48 arquivos (22 imagens) e árvore 3d5be254069b073481be7def15e663a4a3220190 idêntica ao índice preparado. Pendência retirada somente após comprovar inclusão; controle incorporado ao mesmo commit local antes do envio. Push normal autorizado, sem deploy manual/migração remota.

**Fechamento Git:** envio normal autorizado a origin/main; identificador definitivo e equivalência remota serão reportados no encerramento. Controle de inclusão comprovado acima. **Próximo passo operacional:** implantação e prova online, quando autorizadas e após conferir as dependências do ambiente. Pipeline automático pode reagir ao push; resultado exige verificação separada. [Registro de publicação](registros/registro-v0.15.1-2026-10-13-02-imp-publicacao-git-fun-rastreabilidade-mvp-03.md).

## Marcos anteriores preservados

## Entrega vigente — MVP 03 — ciclo real de Hábito — v0.15.1 — 2026-10-13

**Objetivo/aceite:** conferir doze telas/estados e funções do ciclo, concluir pendências viáveis, ordenar caminho e reservar ampliações sem contrato. **Situação:** recorte funcional local concluído e validado. PATCH para histórico paginado e correções de navegação/sinalização, sem regra nova/rota/tabela/dependência. DOCS_DIR acima; main em 48fdd3d, checkout inicial limpo.

**Entrega:** revisões concluídas em páginas de vinte, cursor validado created_at/ID, desempate e retorno; pendência independente do cursor, sempre visível e bloqueando nova solicitação. Histórico consultado antes da pendência para evitar estados contraditórios em aplicação/recusa concorrente. Detalhe preserva história após encerrar e reserva reflexões/Impacto/Linguagens/fotos/Essência/Árvore/evento. Consentimento, prazos, votos privados, originais e RPCs existentes preservados.

**Atlas:** principal 18 → 22 → 23 → 24 → 27 → 25 → 28 → detalhe ativo. Legado29 é alternativa sem prazo; revisão30 → ajuste31 OU encerramento32 → acompanhamento33 → detalhe24 (e hub18). Visão global/percursos/fichas/MVP sincronizados. Desenho histórico24 preservado; vivo sinaliza indicadores/evento/reflexões como planejados. Tela32 não presume motivo persistido;33 mostra histórico paginado. Inventário72/33 existentes/39 planejadas preservado.

**Validações:** 102 testes gerais; quatro novos autenticados desktop/mobile (paginação23=20+3 com datas empatadas/pendência antiga e ciclo completo de duas pessoas); SQL quatro arquivos/cinco casos pgTAP; jornada ampliada com quatro originais + externo, maioria3/4, confirmações concorrentes, isolamento, entrada posterior, ativo/ciclos/legado. Tipos e build produção webpack v0.15.1 aprovados em cópia C:, 109 arquivos de fontes/testes/configuração idênticos por SHA-256. Somente startup do verificador ampliado dev→start adaptado na cópia; app/config do repositório preservados. MVP03/MVP geral/Visão global/proposta e sintaxe aprovados, sem erros/chamadas externas. Galeria22 capturas reais: antes de48fdd3d, depoisAtlas/app desktop/mobile. Diff aprovado e 1155 referências mantidas sem ausentes (excluídos protótipo histórico Telas e expressão dinâmica antiga).

**Revisão/limites:** autorrevisão + independente. P2 leitura concorrente corrigido e reconferido; P2 captura vazia corrigido CSS somente da sessão/guarda de altura e recapturado; P3 versões globais alinhadas. Página é fotografia da leitura, atualizar após decisão alheia; banco bloqueia ação obsoleta. Primeiro teste de ciclo falhou no seletor do rádio oculto; clique no texto visível + checked resolveu, sem bypass. Prazos antecipados só em fixtures locais, sem observação longitudinal. Falha real de rede/banco não foi provocada; estados existentes/Atlas conferidos. Publicação/prova online ainda pendentes, SMTP/segredo etapa01 e migração gestão02 têm seus bloqueios próprios.

**Ferramentas:** Superpowers entendimento/plano/TDD/depuração/revisão/verificação + React boas práticas; Context7 Supabase filtros compostos (referência compatível, versão instalada preservada); Octocode19.1.0 grafo parcial complementado por leitura. Next16.3.6 e SupabaseCLI2.118.0/Docker locais, sem instalação adicional. Zero contas temporárias routing/cycle/trial após as jornadas. Supabase stop confirmado com backup, sem reset/migração remota. Nenhum commit/push/deploy. Cópia de validação C:/Users/Efraim/AppData/Local/Temp/nos-mvp03-20261013 mantida fora do repositório: exclusão bloqueada pela revisão automática de permissões, sem motivo adicional informado.

**Unidades pendentes de commit desta entrega:** nenhuma. Inclusão de código/testes/Atlas/capturas/documentação/versão comprovada no objeto inicial a775abd de 48 arquivos; controle incorporado ao mesmo commit lógico antes do push. Título: fix(habits): concluir MVP 03 e acompanhamento do ciclo real. Commit/push autorizados em 13/10/2026; controle no marco acima.

**Próximo passo executável:** implantar e repetir ciclo online com contas autorizadas após conferência das dependências do ambiente; publicação Git foi autorizada separadamente no marco acima. Próximo recorte funcional: MVP04 agenda, mediante solicitação. Não iniciar ampliação de reflexões/mídia/Essência sem contrato próprio. Contador103; último marco100 baixo (13/10/2026), próximo200.

**Índice desta entrega:** [registro](registros/registro-v0.15.1-2026-10-13-imp-ciclo-habito-fun-mvp-03.md), [contrato/testes de caixa preta](funcionalidades/ciclo-habito.md), [plano executado](planos/mvp-03-habito.md), [MVP](planos/mvp.md), [Atlas](../wireframes/atlas/index.html#mvp), [galeria](../wireframes/comparacoes/v0.15.1-2026-10-13-mvp-03-tela-24-tela-28-tela-33/index.html), [verificador](../wireframes/tools/verify-mvp-habit.mjs).

## Publicação Git autorizada — v0.15.0 — 2026-10-13

**Objetivo ativo:** publicar a entrega completa MVP 02 em um commit atômico com descrição abrangente. Branch main, base 5819a52; fetch confirmou HEAD/origin/main iguais, divergência 0/0. Versão funcional 0.15.0 preservada.

**Escopo:** código, migração, testes, Atlas/MVP/Visão global, comparações, contratos, manifestos e documentação da mesma entrega. Nenhuma nova funcionalidade, migração remota ou deploy manual. Pipeline automático do site pode reagir ao push; resultado exige verificação própria.

**Situação/controle:** 102/102 testes gerais, tipos e build produção webpack aprovados em cópia C: por SHA-256; somente startup dev adaptado ao servidor compilado na cópia. Tentativas dev G/C tiveram timeout/limite de junctions/atrasos; fontes/configuração do repositório preservados. Quatro verificadores Atlas/sintaxe, 591 referências e diff aprovados; 59 arquivos sem credenciais/artefatos. Autenticados/banco já aprovados na implementação, sem mudança de fontes e sem repetição nesta publicação. Inspecionar objeto antes de enviar. Objeto inicial inspecionado e inclusão comprovada; controle de pendência incorporado ao mesmo commit lógico. Título: feat(invitations): concluir MVP 02 e gestão segura de convites. Hash final e igualdade remota conferidos após envio; sem force-push.

**Unidades pendentes de commit:** nenhuma desta entrega. Inclusão dos 59 arquivos (19 imagens) comprovada no objeto Git; árvore inicial 2b332e7fcf7d942cd9b37cd1c2ce0dd6acf26a2b idêntica ao índice preparado. Retirada da pendência e controle incorporados ao mesmo commit lógico antes do push autorizado. [Registro de publicação](registros/registro-v0.15.0-2026-10-13-02-imp-publicacao-git-fun-rastreabilidade-mvp-02.md). Controle final: enviar normalmente a origin/main e comparar hash remoto ao HEAD; identificador definitivo/equivalência serão reportados no encerramento. Próximo passo funcional: aplicação autorizada da migração e operação da etapa 01.

## Entrega funcional — MVP 02 — Núcleo compartilhado — v0.15.0 — 2026-10-13

**Objetivo/aceite:** conferir as dez telas e funções da etapa 02, concluir gestão/revogação e ordenar criação/convite/retorno com futuro reservado. **Situação:** recorte funcional local concluído, revisado e validado; aplicação da migração/publicação online pendentes. Conta/SMTP operacional da etapa 01 permanece aberta. DOCS_DIR: docs; main em 5819a52. Alterações documentais de Netlify anteriormente locais foram publicadas por outra sessão nesse commit durante a retomada; preservadas.

**Entrega:** gestão privada do criador em /nucleos/[id]/convites; ativos/expirados/revogados, confirmação/cancelamento, paginação de 20 itens, UTC e lista sem códigos. RPC revalida papel/contexto, revogação preserva data/membros, bloqueios ordenam aceite/revogação e geração simultânea. Cópia explícita/expiração real, acesso pelo Início/convite, retorno Auth e erros/carregamento integrados. Rascunho esclarece criação e convite opcional. Sem novas dependências ou tabelas.

**Atlas:** 12 → 06 → 07 → 08 → 09 → 58 → 59 → 10 → 11 → 13; criador e convidado têm caminhos próprios e opcionais. 09/58 mesma rota; 59 existente. Inventário 72 telas/14 percursos/33 recortes/39 planejadas/186 ações. QR/câmera/link, destinatários individuais, administradores e histórico de aceites reservados. Gestão não inventa categoria Aceitos.

**Validações finais:** 102 testes gerais; rodadas autenticadas 28 e 44 casos, com seis finais de gestão desktop/mobile após fortalecer provas; rodadas se sobrepõem. Supabase local seis arquivos/19 verificações (13 de convites). Concorrência comprovada por conexões em PgSleep/Lock, data antiga conhecida preservada. Tipos e build Turbopack v0.15.0 aprovados. Atlas MVP02/MVP/Visão global/convite/sintaxe aprovados; 586 referências locais/galeria/diff conferidos sem pendência. Capturas reais sem código, loading corrigido; antes real do Atlas somente desktop. Autorrevisão e revisão independente: inconsistência documental e duas provas fracas corrigidas, reconferência sem bloqueio. Falha real de banco/clipboard não foi provocada. Primeira suíte geral teve timeout na compilação inicial G; cache preparado resolveu.

**Ferramentas/ambiente:** Superpowers entendimento/plano/TDD/depuração/revisão/verificação; React boas práticas. Context7 Supabase funções/permissões, Octocode CLI 19.1.0 (grafo sintático parcial complementado por leitura). Next.js 16.3.6 preservado. CLI Supabase 2.118.0, Docker local; migração aplicada via SQL somente no contêiner e histórico alinhado com repair --local. Consulta final: zero contas temporárias dos testes; cópias limpas e Supabase encerrado com backup (stop confirmado). Nenhuma instalação/configuração remota nesta entrega.

**Próximo passo executável:** quando autorizado, revisar/aplicar migração 20261013150000 no ambiente de uso, publicar aplicação e repetir duas contas online. Continuar operação de e-mail da etapa 01 após senha de app Gmail e segredo de recuperação disponíveis. Próximo recorte funcional do roteiro é MVP 03, ciclo real de Hábito, sem iniciar ampliação nesta entrega.

**Unidades pendentes de commit desta entrega:** nenhuma; código, banco, testes, Atlas, galeria e documentos comprovados no objeto Git de 59 arquivos. Título: feat(invitations): concluir MVP 02 e gestão segura de convites. Publicação autorizada no marco acima; sem migração remota ou deploy manual.

**Auditoria de over-engineering — marco 100:** baixo; reutiliza shell/CSS/Server Actions/Supabase/RLS existentes e uma migração, sem nova dependência/tabela/camada genérica. Manter abstrações vinculadas a necessidade real e deixar histórico individual para contrato próprio. Registro detalha evidências. Próximo marco: 200.

**Índice:** [registro v0.15.0](registros/registro-v0.15.0-2026-10-13-imp-nucleo-compartilhado-fun-mvp-02-gestao-convites.md), [contrato/testes de caixa preta](funcionalidades/nucleo-compartilhado.md), [plano executado](planos/mvp-02-nucleo.md), [MVP](planos/mvp.md), [Atlas](../wireframes/atlas/index.html#mvp), [galeria](../wireframes/comparacoes/v0.15.0-2026-10-13-mvp-02-tela-09-tela-13-tela-58-tela-59/index.html), [verificador](../wireframes/tools/verify-mvp-nucleus.mjs).

## Marco operacional anterior — Acesso online Netlify — v0.14.1 — 2026-10-13

**Objetivo ativo/escopo:** conectar https://noslife.netlify.app ao nos-dev para cadastrar e entrar. **Em andamento:** conexão/login concluídos e verificados online; cadastro com confirmação externa depende de SMTP. Versão preservada enquanto a solicitação completa estiver pendente. DOCS_DIR acima; main em a219fb4c49accb59bb0870b8a75e7678ddaf7e63, Git inicialmente limpo.

**Configuração aplicada:** Supabase Site URL online e quatro retornos online acrescentados aos quatro locais existentes, somente auth.site_url/auth.additional_redirect_urls, diff posterior sem divergência. Netlify Production recebeu NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY e APP_ORIGIN, All scopes. Deploy sem cache 6ace48f47aa1bb0b8a70bc68 Published, main a219fb4. Sem alteração no código, migração, commit ou push.

**Evidências:** erro de ambiente não configurado reproduzido antes; login por formulário/Server Action publicado passou com fixture confirmada e isolada (303 /nucleos), sessão por cookies reconhecida (200 Seus Núcleos), saída (303 /conta) e proteção após sair. Conta temporária removida/404 confirmado; nenhum Núcleo criado. Build remoto Netlify completo; testes/tipos locais não repetidos. Autorrevisão, sem revisão independente. Teste HTTP autenticado não comprova apresentação visual autenticada ou recebimento de e-mail.

**Bloqueio/próximo passo:** usuário reconfirmou em 13/10 que Google ainda não liberou senha de aplicativo Gmail. SMTP próprio desabilitado; cadastro público/recebimento/confirmar e-mail ainda não certificados. Quando liberada, executar scripts/configure-gmail-smtp.ps1 com prompt oculto e testar cadastro → recebimento → confirmação → login → recarregar → sair no site. Recuperação completa também depende de AUTH_RECOVERY_SECRET no ambiente servidor do Netlify; não configurado nesta entrega.

**Arquivos/ferramentas:** [configuração parcial](../../supabase/operacao/netlify/supabase/config.toml), [registro](registros/registro-v0.14.1-2026-10-13-03-imp-conexao-netlify-fun-acesso-online.md), [conta](funcionalidades/conta-entrada.md), README/histórico/Brag. Superpowers depuração/verificação/revisão lidos; Context7 Supabase consultado, CLI 2.118.0 autenticada e navegador Netlify autenticado pelo usuário. Sem pesquisa avançada de código/dependências: Octocode não necessário nesta operação. Node 24.15.0 com --use-system-ca após falha de cadeia TLS; verificação de certificados mantida.

**Publicação Git autorizada em 13/10/2026:** commit abrangente da conexão/login online, seguido de push para origin/main. Base a219fb4; fetch confirmou divergência 0/0. Objeto inicial 52c4604 inspecionado: 10 arquivos da entrega incluídos e árvore 0a4131df6dfe142182491df9112ad4ee52db8d25 igual ao índice preparado. **Unidades pendentes de commit desta entrega: nenhuma**, retirada por comprovação de inclusão; controle incorporado ao mesmo commit lógico antes do push. Trabalho paralelo da etapa 02 preservado fora do conjunto. Entrega funcional completa continua em andamento; o deploy validado utiliza a219fb4. Conferir hash final local/remoto após envio; não inferir novo deploy concluído pelo push. [Registro de publicação](registros/registro-v0.14.1-2026-10-13-04-imp-publicacao-git-fun-rastreabilidade-acesso-online.md).

## Conferência MVP etapa 01 — v0.14.1 — 2026-10-13

**Objetivo/escopo:** conferir telas 01, 02, 03, 04, 05 e 72 e funções de acesso do Atlas. Documentação inicialmente dispensada, depois autorizada. Nenhuma etapa seguinte iniciada.

**Situação atual:** código de acesso validado localmente; corrigido P2 de mensagens de indisponibilidade/limite do login e consulta de sessão. Cadastro, confirmação/reenvio, recuperação/revogação, renovação, saída e retorno de convite reconferidos. A etapa 01 continua operacionalmente pendente: Google ainda não liberou a senha de aplicativo do Gmail, confirmado pelo usuário em 13/10. Não confundir configuração preparada com SMTP ativo ou recebimento comprovado.

**Arquivos/decisões:** actions.ts distingue 429/transporte/5xx de credenciais; Conta/raiz preservam motivo da falha de getUser. Formulário/next e mensagens neutras de e-mail preservados. Dois testes de regressão falharam antes e passaram após a correção; um de credenciais permaneceu aprovado. Atlas/MVP/ficha e comparação atualizados. Nenhuma nova rota, migração ou dependência.

**Validações:** tipos e build aprovados; 100 testes gerais computador/celular após corrigir; 14 testes autenticados de sessão antes da correção; jornada real completa de e-mail local aprovada após corrigir, com revogação de outra sessão, link usado, token direto, prova adulterada e limpeza de fixtures. Servidor dev excedeu orçamento; mesma jornada passou com compilação local de produção. Fontes/configuração/testes comparados por SHA-256. Atlas MVP/Visão global/Percurso 03 e sintaxe aprovados; 501 links locais e seis imagens da galeria conferidos. Supabase local encerrado com backup sem reset e servidores de validação encerrados. Preparação Gmail -Check aprovada em leitura. Revisão independente reconferiu o P2 sem outros achados relevantes. Galeria demonstra apresentação via erro=servico; não constitui interrupção de rede real.

**Ferramentas:** Superpowers depuração/TDD/revisão/verificação; Context7 Supabase sobre revogação/expiração; Octocode 19.1.0 com grafo sintático parcial complementado por leitura local. Versões instaladas preservadas. Supabase 2.118.0/Docker somente locais nas jornadas; leitura remota restrita à configuração Gmail.

**Bloqueio/próximo passo:** após Google liberar senha de aplicativo, executar scripts/configure-gmail-smtp.ps1 com entrada oculta e certificar recebimento externo, confirmação/recuperação/retorno/revogação. Conferir origem, URLs autorizadas, HTTPS e segredo no ambiente de uso. Senha não deve ser enviada pelo chat. Não declarar etapa 01 totalmente fechada antes desta prova.

**Git:** main, base 2c7a836. Commit e push da entrega completa autorizados em 13/10/2026. Fetch confirmou divergência 0/0; reconferência de verificações e inspeção do objeto antes do envio. Sem deploy ou alteração remota de configuração/banco. **Unidades pendentes de commit:** nenhuma. Os 29 arquivos da entrega foram comprovados no objeto Git; árvore inicial 935142e09add8e73171ec69acd3d90f901c82e6c idêntica ao índice preparado. Retirada da pendência incorporada ao mesmo commit lógico antes do push autorizado. Título: fix(auth): corrigir falhas de acesso e conferir etapa 01 do MVP. Identificador definitivo e igualdade remota devem ser conferidos no encerramento.

**Índice:** [publicação autorizada](registros/registro-v0.14.1-2026-10-13-02-imp-publicacao-git-fun-rastreabilidade-mvp-01.md), [registro v0.14.1](registros/registro-v0.14.1-2026-10-13-imp-acesso-existente-fun-mvp-etapa-01.md), [contrato](funcionalidades/conta-entrada.md), [MVP](planos/mvp.md), [Atlas vivo](../wireframes/atlas/index.html#mvp), [comparação Tela 01](../wireframes/comparacoes/v0.14.1-2026-10-13-acesso-indisponivel-tela-01/index.html).

## Marco histórico — MVP aprovado e publicação em duas unidades — v0.14.0 — 2026-10-12

**Objetivo/aceite:** registrar a aprovação do MVP, orientar do login existente até todo o projeto e publicar Hábito + MVP em commits separados conforme escolha explícita do usuário. Aprovação do roteiro não conclui funcionalidades nem contratos pendentes. Versão funcional 0.14.0 preservada nesta entrega documental.

**Resultado:** guia MVP acima de Visão global; 13 etapas, 37 telas/estados no primeiro marco e todas as 72 atribuídas sem duplicação. 184 ações reaproveitadas das fichas. Situação real continua 32 recortes existentes/40 planejadas. Fonte compartilhada de telas/desenhos/contratos, filtros/contexto preservados; aviso de cobertura para IDs novos/ausentes/duplicados. Rótulo passa a MVP aprovado.

**Decisão vigente de prioridade:** começar pela etapa 01, reconferir login, confirmação, recuperação/revogação e retorno de convite, incluindo dependências operacionais. Seguir objetivos/dependências/critérios do roteiro, inspecionando visualmente o Atlas vivo com prioridade alta. Necessidade/compreensão e Árvore seguem em 06/07; recomendações anteriores de iniciá-las ficam substituídas como prioridade geral. Não iniciar funcionalidade nesta publicação.

**Manutenção obrigatória:** cada mudança deve conferir sua etapa/dependências e sincronizar aplicativo, MVP, Atlas vivo, Visão global, fichas, percursos, cobertura, registros e comparações. Reuso automático dentro do atlas não sincroniza aplicativo ou priorização humana. Galerias seguem versão-data-assunto-tela e preservam anteriores.

**Validação:** MVP/Visão global/Percurso 05 aprovados; 72 IDs/184 ações, login, fonte compartilhada, teclado, filtros, retorno, celular, hash/impressão, zero erros/rede externa. Revisão independente corrigiu funções sem etapa explícita. Galeria documental acrescentada após aprovação, com antes real e seis amostras; não há rota MVP no aplicativo. Verificações de publicação funcional descritas abaixo.

**Git:** main; Hábito incluído no objeto e árvore conferidos do commit e32ea5013a81de6e2bb76afb0f9122e3dd0b9307. MVP incluído no segundo objeto: 25 arquivos confirmados, árvore inicial 76fafd7569d2f39e604d64c74fc16a8fdeeb597e igual ao índice preparado. **Unidades prontas pendentes de commit:** nenhuma; retirada por prova de inclusão. Título: docs(atlas): aprovar MVP e registrar roteiro completo de implementação. Controle incorporado ao mesmo commit lógico antes do push autorizado dos dois; conferir igualdade remota após envio. Sem deploy.

**Ferramentas/limites:** Superpowers finalização, verificação, revisão e depuração; Context7 Playwright v1.63.0 para esperas de navegação/captura. CLI Supabase 2.118.0 e Docker 29.8.1 usados somente localmente. Nenhuma dependência/instalação/configuração remota nova. SMTP, recebimento externo, origem HTTPS e plataformas continuam com validação própria pendente.

**Índice/retomada:** [plano aprovado](planos/mvp.md), [registro MVP](registros/registro-v0.14.0-2026-10-12-imp-mvp-atlas-fun-roteiro-aprovado.md), [guia viva](../wireframes/atlas/index.html#mvp), [procedimento](../wireframes/guia.md#mvp-aprovado--prioridade-e-manutenção-do-roteiro), [comparação](../wireframes/comparacoes/v0.14.0-2026-10-12-mvp-atlas-tela-01-a-tela-72/index.html), [verificador](../wireframes/tools/verify-mvp-view.mjs). Próximo passo: reconferir etapa 01; nenhum bloqueio para o artefato de planejamento.

## Publicação de Hábito autorizada — 2026-10-12

Usuário autorizou dois commits separados: conferência de Hábito v0.14.0 e depois MVP. Reconferência: tipos/build e 92 testes gerais em cópia local SHA-256; cinco testes autenticados (uma repetição dispensada), banco 5/6 e Atlas aprovados. Capturas de respostas/detalhe corrigidas por espera de conteúdo/URL e refeitas em computador/celular. Volume G teve timeout; cópia local resolveu sem editar fontes/configuração original. Revisão do conjunto não encontrou bug de comportamento; correção de evidência conferida antes do envio. Objeto inicial de Hábito inspecionado: 57 arquivos, árvore ce5387d26f208b02d7730605bc2d4ed9d23fbe24 igual ao índice preparado. Todos os arquivos confirmados no objeto; pendência retirada por essa evidência e controle incorporado ao mesmo commit lógico. Conferir igualdade remota após enviar os dois commits. Sem deploy ou operação remota de banco.

## Entrega funcional anterior — Percurso 05 Uma proposta de Hábito — v0.14.0 — 2026-10-10

**Status:** recorte disponível concluído, revisado e validado localmente. Evolução compatível MINOR 0.13.3 → 0.14.0 pela nova conferência antes do envio. Fluxo guiado 19–21 permanece planejado; não chamar todo o percurso futuro de funcional. Git main, base 56089a5, inicialmente limpo. DOCS_DIR: docs.

**Objetivo/aceite:** comparar telas 18–24 com código/banco, ordenar caminho disponível e futuro; conferir antes de gravar, editar sem perda, preservar campos após erro, manter aceite próprio, unanimidade inicial, recusa e privacidade. Nenhuma nova rota, dependência, migração ou mudança remota.

**Arquivos/decisões:** ProposalForm conserva campos controlados e intercepta o primeiro envio para conferência local; Server Action/RPC existentes validam gravação. 18 → 22 → 23 → 24 é o caminho real, com 18/22/23 na mesma rota. Sequência guiada reservada 18 → 19 → 20 → 21 → 22 → 23 → 24. Atlas mantém categorias e origem histórica explicitamente separada da representação atual. Tela 22 passa a Recorte existente; 72 telas, 14 percursos, 32 recortes e 40 planejadas.

**Validações:** 92/92 testes gerais; 4 casos autenticados desktop/celular e 1 comparador completo aprovados (1 repetição mobile dispensada porque o comparador cobre ambas as larguras); banco 5 arquivos/6 testes; tipos/build; Percurso 05 e Visão global aprovados. Fidelidade: 72 prévias, 184 saídas, 360 estados, 41 referências e 52 layouts, zero erros/chamadas externas no Atlas. Conferência/edição não gravam; aceite e recusa confirmada/cancelada exercitados pela interface. Erro conserva termos; categoria Experiência não herda prazo. Capturas reais/Atlas inspecionadas; rolagem resetada antes de capturar.

**Revisão/limites:** autorrevisão e revisão independente. Dois P2 do Atlas (categorias removidas e atribuição incorreta ao documento aprovado) corrigidos; aviso web P3 também corrigido e conferido pelo verificador. Conferência depende de JavaScript. Bloqueio durante envio não garante idempotência de requisições independentes. Necessidade/compreensão exigem dados, privacidade e destinatários; seleção de participantes, central, notificações e conversa ficam reservadas. Não inferir ativo ou consentimento por silêncio.

**Ferramentas:** Superpowers entendimento/TDD/revisão/verificação; Context7 referência oficial React 19 compatível (versão exata 19.3 não indexada), versão instalada preservada. Octocode CLI 19.1.0 disponível; grafo sintático parcial complementado por leitura local. Supabase CLI 2.118.0/Docker somente locais; sem instalação/configuração nova. Sem commit, push ou deploy.

**Próximo passo executável:** definir contrato de necessidade e compreensão (autoria, persistência, compartilhamento, destinatários e retenção) para desenvolver 19–21 e /novo. **Unidades pendentes de commit desta entrega:** nenhuma; inclusão dos 57 arquivos comprovada no objeto de Git, com código/testes/galeria/versão/documentação. Título: feat(agreements): conferir propostas e sincronizar percurso de Hábito.

**Índice:** [registro v0.14.0](registros/registro-v0.14.0-2026-10-10-imp-proposta-habito-fun-percurso-05.md), [contrato e teste de caixa preta](funcionalidades/proposta-habito.md), [comparação](../wireframes/comparacoes/v0.14.0-2026-10-10-proposta-habito-tela-18-tela-19-tela-20-tela-21-tela-22-tela-23-tela-24/index.html), [verificador](../wireframes/tools/verify-habit-proposal-journey.mjs).

**Conferência final:** tipos/build reconferidos na v0.14.0; 510 links locais dos 11 documentos alterados, 16 seleções/40 carregamentos de imagens da galeria, sintaxe e diff aprovados. Revisão independente reconferiu P2/P3 corrigidos, sem achados materiais restantes, e executou o verificador do Percurso 05. Zero contas temporárias proposal/routing restantes; Supabase local encerrado com backup, sem reset. Servidores de testes encerrados; prévia documental para revisão disponível somente em 127.0.0.1:3435. Falha do seletor de categoria no teste corrigida e repetida em ambas as larguras. Sem commit, push ou deploy.

## Publicação autorizada — padrão e migração das comparações — 2026-10-10

**Escopo:** usuário autorizou commit/push em main das diretrizes de versão e tela, migração das seis galerias e atualização conjunta de referências em documentação, HTML e destinos de captura dos testes. Base dbefcd3, igual a origin/main após fetch (0/0). Versão funcional 0.13.3 preservada. [Registro de publicação](registros/registro-v0.13.3-2026-10-10-06-imp-publicacao-comparacoes-fun-rastreabilidade-migracao.md).

**Verificação desta publicação:** seis galerias/77 arquivos; 71 imagens com hashes idênticos, 76 arquivos integralmente preservados e um HTML com link corrigido. Oito opções de seletores e 18 links HTML locais conferidos sem erro/rede externa; referências ativas antigas ausentes. Configuração autenticada carregou 60 testes com --list, sem executar fluxos nem regenerar imagens. Links documentais/diff aprovados. Sem testes funcionais/tipos/build novos; código do aplicativo, banco e manifestos preservados.

**Controle:** objeto inicial inspecionado, com 101 arquivos da mesma unidade e árvore 4973af998eaf908dcad8d664e40e32473e746a40 igual ao índice preparado. Git reconheceu 76 renomes idênticos e um com ajuste do link HTML. Pendência retirada por prova de inclusão; este controle incorporado ao mesmo commit lógico. Commit identificado pela mensagem `docs(atlas): padronizar galerias com versão e tela e migrar referências`; hash final e igualdade remota conferidos no encerramento. Auxiliares em artifacts, credenciais, caches e resultados de testes excluídos. Sem deploy.

## Diretriz documental — nomes de pastas de comparações — 2026-10-10

**Decisão vigente:** galerias em wireframes/comparacoes/ devem usar `v<versão>-AAAA-MM-DD-assunto-tela_<número>`, por exemplo `v0.13.3-2026-10-10-entrada-convite-tela-10`. Escrever literalmente `tela_` seguido do ID real no atlas com pelo menos dois dígitos; para várias telas, repetir os identificadores no final em ordem numérica. Faixa completa pode usar tela-01-a-tela-72, conforme o padrão. A versão é a da entrega registrada; novas entregas usam a versão vigente/final. Por autorização posterior, as seis pastas históricas foram migradas, preservando evidências e atualizando todos os caminhos. [Padrão completo](../wireframes/comparacoes/readme.md), [registro da migração](registros/registro-v0.13.3-2026-10-10-05-imp-migracao-comparacoes-fun-caminhos-versionados-telas.md), [diretriz de tela](registros/registro-v0.13.3-2026-10-10-04-imp-diretriz-comparacoes-fun-identificacao-tela.md), [decisão anterior](registros/registro-v0.13.3-2026-10-10-03-imp-diretriz-comparacoes-fun-nomes-versionados.md).

**Resultado e validação:** seis pastas/77 arquivos migrados; todas as 71 imagens com hash SHA-256 idêntico. Apenas o HTML de Visão global muda seu link entre galerias. Seis galerias, oito opções de seletores e 18 links HTML locais conferidos no navegador, sem erro/rede externa; busca de referências antigas e alvos de links documentais/diff aprovados. Configuração autenticada do Playwright carregou 60 testes em seis arquivos com --list, sem executar os fluxos ou sobrescrever imagens. Versão 0.13.3, aplicativo e atlas visual preservados; sem testes funcionais/tipos/build novos. Sem commit, push ou deploy nesta interação. Próxima implementação continua conforme a entrega de Entrada por convite abaixo.

**Unidades pendentes de commit:** nenhuma destas diretrizes/migração. Inclusão das seis galerias, referências e registros comprovada pelo objeto Git na publicação autorizada descrita acima.

## Publicação autorizada — v0.13.3 — 2026-10-10

Usuário autorizou commit e push abrangentes da entrega do Percurso 04 em main. Fetch confirmou main/origin/main sem divergência sobre 446d3ee. Conjunto inclui código, testes, Atlas, galeria, versão e documentação; título `fix(invitations): concluir percurso de entrada por convite e sincronizar Atlas`. [Registro de publicação](registros/registro-v0.13.3-2026-10-10-02-imp-publicacao-git-fun-rastreabilidade-entrada-convite.md). Reconferência: 92/92 testes gerais, tipos/build, Percurso 04 e Visão global aprovados; 463 referências locais e diff conferidos. Objeto inicial inspecionado: 34 arquivos, árvore 8166532172f56c9427d51541bc8cde156d963c6a igual ao índice preparado. Pendência retirada por evidência de inclusão; controle incorporado ao mesmo commit lógico antes do envio. Identificador final e igualdade remota conferidos após push no encerramento. Sem deploy.

## Entrega atual — Percurso 04 Entrar por convite — v0.13.3 — 2026-10-10

**Status:** fluxo central concluído, revisado e validado localmente; PATCH 0.13.2 → 0.13.3. Git main, base 446d3ee, inicialmente limpo. DOCS_DIR permanece docs. QR/link/gestão e certificação pública continuam pendentes.

**Escopo e aceite:** conferir entrada autenticada, prévia restrita, decisão de adiar, aceite explícito, associação e acesso ao Início/lista; organizar caminhos no Atlas e reservar QR/gestão como planejados. Consulta não deve criar associação; convite inválido, expirado ou revogado não deve permitir entrada; repetição não duplica vínculo nem muda papel.

**Decisões:** manter código fora de URLs/galerias/registros, sem novo contrato de convite; usar tipo já retornado pela consulta. Agora não volta a Seus Núcleos sem escrever no banco. Sem migração ou operação remota.

**Arquivos principais:** features/invitations, tests/authenticated/invitation-flow.spec.ts, wireframes/atlas e comparacoes/v0.13.3-2026-10-10-entrar-convite-tela-10-tela-11.

**Validação:** 92 testes gerais e 16 testes autenticados de convite aprovados desktop/celular; comparação geral autenticada adicional aprovada (uma repetição mobile dispensada porque o próprio comparador percorre ambas as larguras). 20 testes de navegação aprovados na execução combinada. Tipos/build, sintaxe, Percurso 04 e Visão global aprovados. Fidelidade: 72 prévias, 181 saídas, 360 estados, 41 referências, 52 layouts; zero erros/chamadas externas no Atlas. Autorrevisão e revisão independente somente leitura sem P1–P3. Falhas iniciais de seletor incluindo alerta interno do Next corrigidas e repetidas. Comparador sem sessão foi rejeitado por retornar à Conta; executado corretamente depois com sessão local em memória. Capturas anteriores preservadas e códigos temporários mascarados.

**Ferramentas:** Superpowers entendimento/depuração/TDD/revisão/verificação; Context7 consultado (16.2.9 compatível, versão instalada 16.3.6); Octocode CLI 19.1.0, grafo parcial complementado por leitura local; Supabase CLI 2.118.0/Docker 29.8.1 somente locais. Sem nova dependência, migração, configuração remota ou envio externo.

**Próximo passo executável:** para evoluir esta área, definir contrato de gestão/revogação/status da Tela 59 e implementar com RPC (Remote Procedure Call, chamada de função no banco) autorizada e testes. Para operação pública, retomar preparação Gmail após liberação da senha de aplicativo e certificar recebimento/origem HTTPS. **Unidades pendentes de commit:** nenhuma desta entrega; objeto Git inspecionado e árvore comparada ao índice preparado, incluindo código, testes, Atlas/galeria, versão e documentação. Publicação autorizada no marco acima; sem deploy.

**Índice desta entrega:** [registro v0.13.3](registros/registro-v0.13.3-2026-10-10-imp-entrada-convite-fun-percurso-04.md), [contrato de entrada por convite](funcionalidades/entrada-convite.md), [comparação](../wireframes/comparacoes/v0.13.3-2026-10-10-entrar-convite-tela-10-tela-11/index.html), [verificador](../wireframes/tools/verify-invitation-journey.mjs).

**Conferência final:** tipos e build aprovados novamente na v0.13.3; links locais/imagens e diff conferidos. Capturas antigas permanecem sem alteração. Consulta local confirmou zero contas das fixtures de convite/navegação/Atlas; Supabase encerrado com backup, sem reset. Servidores de teste encerrados. Nenhuma operação remota ou publicação.

## Publicação autorizada e retomada — v0.13.2 — 2026-10-10

Usuário autorizou commit e push abrangentes para main e solicitou retomar neste chat a ativação externa posteriormente. Fetch confirmou main/origin/main sem divergência sobre e7ff9c1. Suíte repetida: 92/92 aprovados; tipos, build, verificador do Percurso 03 e galeria/links reconferidos. [Registro de publicação](registros/registro-v0.13.2-2026-10-10-imp-publicacao-git-fun-rastreabilidade-recuperacao-acesso.md). Objeto Git inspecionado: 40 arquivos, árvore inicial 0573e1e34e0751ad0d17c78c1e893860528ffdd3 igual ao conjunto preparado, incluindo implementação, testes, versão, Atlas, comparações, preparação SMTP e documentação. Pendência retirada após essa prova; controle incorporado ao mesmo commit lógico. Comparar hash remoto após push no encerramento. Sem deploy.

**Retomada neste chat:** gerar a senha de aplicativo após liberação do Google, executar o comando com prompt oculto indicado no [roteiro Gmail](funcionalidades/recuperacao-smtp-gmail.md), certificar recebimento e recuperação externos. Senha comum do Gmail, mesmo criptografada, não substitui a autorização de SMTP. Não foi aplicada configuração SMTP remota.

## Entrega atual — Percurso 03 Recuperar acesso — v0.13.2 — 2026-10-09

**Status:** correções e integração local concluídas, revisadas e validadas; operação pública parcialmente concluída, com Gmail SMTP/recebimento pendentes. PATCH de 0.13.1 para 0.13.2 após as verificações. Objetivo atendido no aplicativo/Atlas: sequência lógica e recuperação funcional, com dependências externas explícitas.

**Escopo/decisões:** rejeitar callback ambíguo antes do Auth; retornar à Conta em modo login com next preservado; explicitar 01 → 04 → 05 → 01 → 12 e callback sem tela própria. Retorno específico de convite continua independente do aceite. Sem dependência, migração ou nova rota.

**Validação:** 92 testes desktop/celular, tipos/build, cinco testes unitários no ciclo de regressão, integração real local e Atlas/Visão global aprovados; autorrevisão e revisão independente do código sem P1–P3. Primeiro servidor de testes excedeu a espera de inicialização e uma execução teve espera insuficiente de Boas-vindas; repetição completa aprovada. Integrador recebeu margem para compilar rotas, passou e limpou contas/e-mails temporários, encerrando servidor. Capturas inspecionadas. Inventário permanece 72 telas/14 percursos/31 recortes/41 planejadas.

**Bloqueio operacional:** usuário criou Gmail sintagmasoftware@gmail.com em 2026-10-09; Google exige fator/dispositivo registrado há pelo menos sete dias para confirmar identidade e liberar senha de app. Preparação concluída: arquivo isolado SMTP e comando com prompt oculto; `-Check` aprovou TOML e acesso remoto, somente leitura. Falta liberação do Google, senha de app no prompt/painel e recebimento externo comprovado. Não registrar senha em documentos ou código. Produção ainda exige origem/segredo e URLs HTTPS corretos.

**Próximo passo executável:** após liberação do Google, gerar senha de app e executar `scripts/configure-gmail-smtp.ps1` na raiz nos, informando-a no prompt oculto; depois validar recebimento e recuperação externos com conta autorizada. **Git:** main, base e7ff9c1; publicação autorizada e objeto inspecionado no marco de 2026-10-10 acima. **Unidades pendentes de commit:** nenhuma desta entrega. Título: `fix(auth): concluir recuperação de acesso e preparar SMTP Gmail`. Sem deploy.

**Ferramentas:** Superpowers entendimento/depuração/TDD/revisão/verificação ativos; Context7 consultado para Supabase, versões do projeto mantidas; Octocode CLI 19.1.0 consultada, grafo sintático parcial complementado com busca local; Supabase CLI 2.118.0 e Docker na integração local, mais `config diff` remoto somente leitura para conferir a preparação SMTP. Sem alteração remota de configuração ou banco. Revisão independente final do script/Atlas e sintaxe PowerShell sem P1–P3.

**Conferência final:** build reconferido na v0.13.2; 419 links locais dos documentos alterados e todas as imagens da galeria aprovados. `.env.local` confere projeto nos-dev, origem, chave pública e segredo de recuperação com tamanho suficiente, sem expor valores. Cache operacional da CLI ignorado por supabase/.gitignore. Supabase local encerrado com backup, sem reset; servidor de prévia da galeria na porta 3400, apenas local.

**Índice:** [registro v0.13.2](registros/registro-v0.13.2-2026-10-09-imp-recuperacao-acesso-fun-percurso-03.md), [contrato Conta e entrada](funcionalidades/conta-entrada.md), [configuração Gmail](funcionalidades/recuperacao-smtp-gmail.md), [comparação](../wireframes/comparacoes/v0.13.2-2026-10-09-recuperar-acesso-tela-04-tela-05/index.html), [verificador Atlas](../wireframes/tools/verify-recovery-journey.mjs).

Os marcos abaixo são históricos e não autorizam publicação da entrega atual.

## Entrega atual — alinhamento visual de Conta — v0.13.1 — 2026-10-07

**Publicação autorizada nesta interação:** commit e push de toda a entrega em main, com descrição abrangente. Fetch confirmou HEAD/origin/main sem divergência sobre cfcd57f02af87540b746bf3b0bfce87caf165d53. Suíte sem backend repetida: 88/88 aprovados. [Registro da publicação](registros/registro-v0.13.1-2026-10-07-02-imp-publicacao-git-fun-rastreabilidade-conta-visual.md). Objeto Git inspecionado: 33 arquivos e árvore inicial fe98a545957ca6bd6e51d47380bce4e52ccd5e46 idêntica ao conjunto preparado. Pendência retirada após essa prova; atualização incorporada ao mesmo commit lógico. Conferir hash remoto após push no encerramento. Sem deploy.

**Objetivo atendido:** alternar cadastro/login sem deslocar horizontalmente a composição nem baixar a árvore/frases no cadastro; remover Conheça o Nós e preservar o link superior. PATCH visual; contratos de autenticação preservados.

**Escopo/arquivos:** page.tsx de Conta, globals.css, AuthForm, teste existente de entrada, representação/ficha do Atlas e galeria. Referência vertical derivada da altura do login; reserva da barra de rolagem restrita a Conta; respiro inferior de 60px preserva a composição. Conta autenticada conserva centralização. Sem dependência nova.

**Validação:** 24/24 testes de Conta desktop/celular, tipos e build aprovados; medição em seis tamanhos de 320 a 1440px confirmou mesma posição nas duas abas e ausência de transbordamento horizontal. Atlas de Conta, seis telas em duas larguras, e Visão global de 72 composições aprovados. Autorrevisão e revisão independente; achado P2 de escopo CSS corrigido, sem achados materiais restantes. Capturas inspecionadas. Limitação preexistente: verify-fidelity.mjs espera /comecar público, incompatível com proteção da v0.13.0; não corrigido fora do escopo.

**Ferramentas:** Superpowers depuração/revisão/verificação aplicados. Context7 consultado para useLayoutEffect no React; versão exata 19.3 não indexada, complementada pela referência oficial compatível e compilação local. Busca avançada com Octocode dispensada neste ajuste delimitado. Sem migração ou deploy; commit/push autorizados nesta interação, conforme controle acima.

**Git:** main, base cfcd57f. Unidade commitada e objeto inspecionado: aplicativo, teste, versão, Atlas, galeria e documentação completos. **Unidades pendentes de commit:** nenhuma desta entrega. Controle incluído no mesmo commit lógico; envio autorizado nesta interação e hash remoto conferido no encerramento. Título: `fix(conta): estabilizar abas e remover link duplicado`.

**Próximo passo executável:** conferir /conta no navegador habitual alternando as abas e redimensionando a janela; conferir retorno pelo link superior. Próxima evolução funcional continua o contrato de dados de Nossa Árvore. Nenhum bloqueio do recorte visual.

**Índice desta entrega:** [registro v0.13.1](registros/registro-v0.13.1-2026-10-07-imp-conta-fun-alinhamento-visual.md), [contrato de Conta](funcionalidades/conta-entrada.md), [galeria antes/depois/Atlas](../wireframes/comparacoes/v0.13.1-2026-10-07-conta-alinhamento-tela-01-tela-02/index.html).

Os marcos abaixo são históricos; a publicação autorizada da v0.13.0 não autoriza publicar esta nova entrega.

## Publicação autorizada — v0.13.0 — 2026-10-07

Usuário solicitou commit e push abrangendo toda a entrega. Main e origin/main iguais após fetch; base 71310978b56fb1b425b163bba04b89a5f18d270a. Conjunto: navegação/sessão, Seus Núcleos, testes, atlas/galeria, contratos e continuidade. [Registro da publicação](registros/registro-v0.13.0-2026-10-07-06-imp-publicacao-git-fun-rastreabilidade-navegacao.md). Suíte sem backend repetida: 88/88 aprovados; 44 testes autenticados da entrega preservados, 813 links e diff conferidos; Objeto do commit inspecionado: 82 alterações com renomes reconhecidos, árvore inicial 86556e8d92ac93a10e5dd9823a9c37132413b078 idêntica ao conjunto preparado. Pendência removida após essa prova; controle incorporado ao mesmo commit. Envio autorizado; comparar HEAD com main remoto após push no encerramento. Sem deploy.

## Entrega vigente — navegação protegida e Seus Núcleos — v0.13.0 — 2026-10-07

**Objetivo atendido:** todo /comecar e /nucleos exige sessão validada; visitante vai ao login e retoma somente destino interno permitido. Raiz/login sem destino específico abre Seus Núcleos para pessoa autenticada. Tela 12 real consulta vínculos sob RLS, com páginas de 20, vazio/carregamento/erro e seleção explícita. Remove rascunho pré-login conforme aprovação do usuário.

**Decisões:** expiração com renovação válida mantém sessão; inválida/não renovável pede login; falha do Auth bloqueia com 503 sem afirmar logout. Proteção de ações/consultas e RLS preservada. POST expirado usa protocolo de redirecionamento do App Router, sem executar criação. Atlas/Visão global/fichas/percursos/comparações sincronizados: 72 telas, 41 planejadas, 31 recortes, 14 percursos.

**Validação:** 88 testes sem backend e 44 autenticados (desktop/celular), tipos/build de produção aprovados; Atlas: 72 prévias, 180 saídas e 360 estados e Visão global aprovados. Autorrevisão e revisão independente sem achados materiais restantes. Testes de token/cookies, renovação, retorno, isolamento, paginação e envio após expiração. [Registro](registros/registro-v0.13.0-2026-10-07-05-imp-navegacao-protegida-fun-sessao-seus-nucleos.md), [contrato](funcionalidades/navegacao-sessao.md), [galeria](../wireframes/comparacoes/v0.13.0-2026-10-07-sessao-navegacao-tela-01-tela-06-tela-12-tela-13/index.html).

**Ambiente:** Supabase local temporário encerrado sem reset e config original restaurado; fixtures/cópias de teste removidas. Portas alternativas resolveram faixa reservada do Windows; cópia C: por SHA-256 resolveu disco/caminhos entre volumes. Sem credenciais persistidas, alteração remota de banco ou migração. Publicação Git tratada no marco acima. Código revisado em main sobre 71310978b56fb1b425b163bba04b89a5f18d270a.

**Próximo passo executável:** testar manualmente na aplicação local o acesso sem login, login com destino e seleção de Núcleo. Para lançamento, conferir SMTP/remetente, segredo e retornos HTTPS no ambiente escolhido. Próxima implementação planejada: fontes/contrato da Tela 38 Nossa Árvore. Nenhum bloqueio desta entrega.

**Unidades pendentes de commit:** nenhuma desta entrega. Inclusão de implementação, testes, atlas, galeria e registros comprovada por inspeção do objeto Git e igualdade com a árvore preparada. Publicação autorizada no marco acima; controle incluído no mesmo commit lógico. Marcas anteriores abaixo são históricas.

**Ferramentas:** Superpowers de depuração, entendimento, testes, revisão e verificação aplicados. Context7 consultado para Supabase SSR e Next; versão instalada 16.3.6 complementada pela documentação/código locais. Octocode CLI 19.1.0 consultado para dependentes do retorno de autenticação; grafo parcial por aliases complementado com buscas locais delimitadas. Playwright, Supabase CLI 2.118.0 e Docker usados somente na integração local.

**Conferência de encerramento:** 809 links locais, dez imagens da galeria em 1440/375 pixels, diff e tipos na v0.13.0 aprovados. Último P3 documental da Tela 72 corrigido e Visão global reconferida. Galeria/atlas servidos localmente em http://127.0.0.1:3400/comparacoes/v0.13.0-2026-10-07-sessao-navegacao-tela-01-tela-06-tela-12-tela-13/index.html; processo de prévia local, sem publicação.

**Git — marco histórico de Visão global:** main; publicação autorizada de Visão global e procedimentos a partir de 7a1fedc21c90e62b2e644bf80e85c7929fce42f5, igual a origin/main após fetch. Conjunto commitado e objeto inspecionado; commit identificado pela mensagem `docs(atlas): adicionar visão global e padronizar sincronização e comparações`. Hash definitivo e main remoto conferidos no encerramento. Versão 0.12.0 preservada; sem deploy.

## Publicação autorizada — Visão global — 2026-10-07

**Escopo:** publicar um commit lógico com a aba, renderização compartilhada, sequência e ramificações, navegação/filtros, teste permanente, galeria com seis capturas e procedimento de sincronização/comparações. Inclui guia, cobertura, procedência, README, frontend, andamento, histórico e Brag. [Registro de publicação](registros/registro-v0.12.0-2026-10-07-04-imp-publicacao-atlas-fun-visao-global-procedimentos.md).

**Controle:** fetch confirmou ausência de divergência (0/0). Objeto do commit inspecionado: os 24 arquivos da entrega estão incluídos e a árvore inicial coincide com o índice preparado (965eace6228b75ebaae0b3f321bb2541e5f55f1a). Pendência removida após essa confirmação; atualização deste controle incorporada ao mesmo commit lógico. Conferir objeto final e HEAD contra main remoto após o push. Artefatos locais, credenciais, dependências e resultados de execução excluídos. Publicação Git não equivale a deploy.

**Validação desta publicação:** 108/108 testes desktop/mobile repetidos; Visão global, fidelidade geral (72 prévias/178 saídas/360 estados) e seis telas de Conta em duas larguras aprovadas novamente. Sem erro JavaScript/rede externa no atlas. Tipos/build do aplicativo não repetidos, pois código funcional e manifestos estão intactos.

## Entrega vigente — Visão global do atlas — 2026-10-07

**Objetivo atendido:** aba Visão global acima de Todas as áreas; leitura começa em Conta e reúne todas as 72 telas em oito áreas, com os 13 percursos existentes e suas alternativas/condições. Desenhos, textos, situações, pendências e saídas reutilizam as mesmas fontes e componentes do atlas por áreas. São 30 recortes existentes e 42 telas planejadas; nenhum status funcional foi promovido nesta entrega.

**Decisão permanente:** consultar o Atlas vivo com prioridade alta antes de toda mudança; avaliar o impacto em todas as telas e sincronizar aplicativo, atlas, fichas, percursos, cobertura e pendências no mesmo conjunto lógico. Toda criação ou alteração deve acrescentar uma galeria datada em comparacoes/, preservando evidências anteriores. Reuso sincroniza automaticamente as visões do atlas; a correspondência com o aplicativo exige alteração e conferência explícitas. [Procedimento obrigatório](../wireframes/guia.md#visão-global-sincronização-e-comparações--procedimento-permanente), [índice de comparações](../wireframes/comparacoes/readme.md).

**Arquivos principais e evidência:** [mapa vivo](../wireframes/atlas/index.html#visao-global), global-view.js/global-view.css e renderização compartilhada em atlas.js; [teste permanente](../wireframes/tools/verify-global-view.mjs), [galeria antes/depois](../wireframes/comparacoes/v0.12.0-2026-10-07-visao-global-tela-01-a-tela-72/index.html) e [registro v0.12.0](registros/registro-v0.12.0-2026-10-07-03-imp-visao-global-atlas-fun-sequencia-sincronizacao-comparacoes.md). Teste demonstrou igualdade das 72 composições, atualização de dados e tela nova, filtros, teclado, celular, hash e impressão por CSS. Fidelidade e seis telas reais de Conta em duas larguras reconferidas. Capturas inspecionadas; revisão independente reconferiu o P2 corrigido de alternância com filtros, sem achados materiais restantes no escopo revisado. Sem erros JavaScript ou chamadas externas no atlas.

**Limites e retomada:** v0.12.0 preservada; src/, banco e manifestos intactos. Suíte funcional, tipos e build do aplicativo não repetidos nesta alteração exclusiva de atlas/documentação. Sem bloqueio para este artefato. Próximo passo funcional: fechar fontes e contrato de Nossa Árvore antes dos indicadores; dependências operacionais de autenticação permanecem registradas na entrega de Conta abaixo. Usar Visão global para localizar o contexto e conferir a ficha e o desenho vivo antes de implementar.

**Unidades pendentes de commit:** nenhuma desta entrega. Inclusão de Visão global, renderização compartilhada, teste, comparações e procedimento documental comprovada pela inspeção do objeto Git. Publicação autorizada nesta interação; resumo no marco acima.

## Entrega vigente — Conta e entrada — v0.12.0 — 2026-10-07

**Objetivo atendido:** toda a área Conta e entrada do Atlas vivo, incluindo as telas 01–05 e a Entrada afetiva opcional 72. Conferência inicial localizou duas telas planejadas e ações pendentes; a auditoria completa identificou também a tela 72 no fim do inventário. Todas agora têm rotas/ações integradas, sem login social ou aceites jurídicos fictícios.

**Escopo e resultado:** raiz abre Conta; cadastro segue para confirmação visual com reenvio; recuperação e redefinição de senha reais; prova assinada vinculada a sessão validada por 15 minutos; revogação global após senha nova e novo login; retorno de convite preservado. /boas-vindas é opcional, sem espera. Atlas/aplicativo compartilham identidade, composição, textos, campos e ações. Decisão permanente do usuário em 2026-10-07: qualquer mudança visual ou funcional em um lado deve atualizar o outro e apresentar as diferenças.

**Evidência:** 108 testes desktop/mobile; tipos/build; jornada local com e-mails, PKCE e token direto, senha antiga negada, nova aceita, refresh token de outra sessão revogado, link reutilizado/cookie adulterado rejeitados e limpeza de fixtures. Atlas: 72 prévias, 178 saídas, 360 estados, 13 percursos, 41 referências; seis telas em duas larguras comparadas. Sem erro JavaScript/rede externa. Autorrevisão e revisão independente; três P2 corrigidos e leitura final sem achados materiais.

**Configuração:** Supabase CLI 2.118.0 atualizou somente dois campos no nos-dev: retornos de confirmação/recuperação (incluindo next) e mínimo de senha oito. Diff remoto posterior: zero mudanças nessas propriedades; 11 campos não declarados preservados. AUTH_RECOVERY_SECRET criado somente em .env.local ignorado pelo Git. Não certificado SMTP/domínio/remetente de produção, nem executada jornada autenticada remota. Não houve commit, push Git ou deploy do app.

**Arquivos e continuidade:** [contrato da área](funcionalidades/conta-entrada.md), [plano executado](planos/conta-entrada.md), [registro v0.12.0](registros/registro-v0.12.0-2026-10-07-imp-conta-entrada-fun-recuperacao-integrada.md), [comparação antes/atlas/aplicação](../wireframes/comparacoes/v0.12.0-2026-10-07-conta-entrada-tela-01-tela-02-tela-03-tela-04-tela-05-tela-72/index.html). Configuração e roteiro operacional no contrato. Atlas passa a 42 telas planejadas e 30 recortes existentes.

**Próximo passo executável:** conferir SMTP/remetente e segredo/URLs HTTPS no ambiente destinado ao lançamento. Telas e integração da área implementadas; dependências operacionais não equivalem a telas ausentes. Próximo módulo planejado permanece Nossa Árvore: fechar fontes/contrato antes dos indicadores. Esta entrega substitui a continuidade que priorizava Árvore como tarefa ativa; marcos abaixo são históricos.

**Unidades pendentes de commit:** nenhuma desta entrega. Objeto do commit inspecionado e árvore comparada ao índice preparado; inclui implementação, atlas, galeria, testes, registros e revisão documental de segurança anteriormente pendente. Credenciais/artefatos de execução excluídos.

## Publicação autorizada — v0.12.0 — 2026-10-07

Usuário autorizou commit/push abrangentes para main, incluindo a revisão documental de segurança anteriormente pendente. Base e origin/main iguais após fetch; segredo e artefatos ignorados. [Registro de publicação](registros/registro-v0.12.0-2026-10-07-02-imp-publicacao-git-fun-rastreabilidade-conta-entrada.md). Conferir objeto do commit e hash remoto antes de concluir. Sem deploy incluído na autorização.

**Controle da publicação:** suíte repetida com 108/108 aprovados. Objeto inicial e árvore preparada conferidos; captura histórica da tela 72 corrigida após inspeção visual e incorporada ao mesmo commit. Conjunto final: 74 arquivos. Push normal autorizado para origin/main; comparar hash remoto ao HEAD no encerramento e reportar resultado. Removida pendência de commit após comprovar inclusão dos arquivos, sem novo desenvolvimento ou deploy.

## Revisão documental — autenticação e segurança v2.8 — 2026-10-06

Incremento solicitado pelo usuário concluído na [especificação v2.8](../regra-de-negocio/projeto-nos-v2.8-autenticacao-e-seguranca.md). Requisitos originais mapeados para status e critérios de aceite; corrigidas distinções de sessão/bloqueio, arquitetura mobile e anonimização. Recuperação, login social, biometria, direitos dos titulares e controles operacionais permanecem pendentes de implementação. Política de senha de 15 caracteres e prazos são propostas, sem alteração do código ou da configuração do Auth.

[Registro da revisão](registros/registro-v0.11.0-2026-10-06-imp-revisao-autenticacao-fun-contratos-seguranca.md). Edição v2.8 e versão funcional 0.11.0 mantidas. Validação documental por confronto com código/migrações, fontes oficiais, links e diff; sem testes funcionais novos. Alterações locais sem commit, push ou deploy nesta interação. A próxima implementação de Nossa Árvore permanece como continuidade; futuros recortes de autenticação devem seguir os contratos e critérios da v2.8.

## Publicação atual — fidelidade e prioridade visual do atlas — 2026-10-05

**Autorização e escopo:** usuário solicitou commit e push de toda a correção visual e sua orientação documental, com descrição abrangente. Fetch confirmou main sem divergência. Publicar layouts aprovados, identidade, comparação viva/histórica, recursos locais, importação/verificação, sinalização e prioridade alta. [Registro de publicação](registros/registro-v0.11.0-2026-10-05-02-imp-publicacao-atlas-fun-fidelidade-prioridade-visual.md).

**Validação final:** 84/84 testes desktop/mobile, tipos e build aprovados novamente. Atlas: 72 prévias, 173 saídas, 360 estados, 41 referências e 52 layouts/28 telas, sem erro JavaScript ou chamadas externas. Sinais de 72 fichas e rotas dos 27 recortes reconferidos; fonte renomeada R100 idêntica. Revisão independente de publicação sem achados materiais; recursos temporários/credenciais fora do conjunto. Código funcional, banco e versão 0.11.0 preservados.

**Controle de publicação:** objeto do commit inspecionado, com árvore idêntica ao conjunto preparado e 33 arquivos, incluindo renomeação R100. Nenhum arquivo de execução temporária ou credencial incluído; pendência de commit removida após essa confirmação. Conferir HEAD contra main remoto após o push e reportar o identificador na conclusão; publicação Git não comprova deploy. 714 links locais e diff aprovados na consolidação final.

**Retomada:** consultar Tela 38 no Atlas vivo, fechar contrato de Nossa Árvore e manter desenho/ficha/pendências sincronizados com a próxima implementação.

## Marco — sinalização e prioridade alta do atlas vivo — 2026-10-05

**Objetivo atendido:** conferidas as 72 telas; situações e pendências coincidem entre fichas, inventário, miniaturas e inspeção. As 27 bases funcionais apontam para rotas presentes no código; 45 telas continuam Planejadas. Origem aprovada e Recorte existente não confirmam todas as ampliações do desenho. [Registro](registros/registro-v0.11.0-2026-10-05-imp-prioridade-atlas-vivo-fun-orientacao-visual-implementacao.md).

**Decisão permanente — prioridade alta:** antes de criar, implementar, alterar ou revisar qualquer tela, abrir o modo Atlas vivo e conferir obrigatoriamente seu aspecto, hierarquia, paleta, fontes, ícones, abas, navegação e estados, além da ficha. Guiar a interface prioritariamente por ele; o desenho histórico é comparação. Comparar resultado real e atlas antes de concluir, registrar divergências necessárias e atualizar desenho/contratos/pendências no mesmo recorte. Seguir o [procedimento obrigatório](../wireframes/guia.md#prioridade-alta-do-atlas-vivo--decisão-de-2026-10-05). Essa prioridade visual preserva regras vigentes, segurança e consentimento.

**Validações:** cruzamento no navegador das 72 fichas/miniaturas com cobertura.md e presença das rotas existentes; verificação completa do atlas aprovada novamente (72 prévias, 173 saídas, 360 estados, 52 layouts, 41 referências), sem erro JavaScript ou chamadas externas. 709 links locais e git diff --check aprovados; autorrevisão e revisão documental independente sem achados materiais. Alteração atual somente documental, sem nova versão funcional. Continuidade, README, frontend, guia e procedência atualizados.

**Próximo passo:** abrir Tela 38 no Atlas vivo e sua ficha, fechar contrato de Nossa Árvore e implementar somente o recorte aprovado com dados reais. Correção visual anterior e sua orientação documental continuam pendentes do mesmo conjunto lógico de commit; nenhum push/deploy realizado.

## Marco — fidelidade visual e UX do atlas — 2026-10-04

**Objetivo atendido:** corrigida a simplificação excessiva, incorporando as 28 telas aprovadas de nos-app.dc.html em 52 layouts/variações e as oito composições de Conta/onboarding baseadas no código. As três rotas solicitadas foram comparadas ao app local, incluindo paleta exata, títulos, nove tipos, descrições e SVG. Conta permanece primeira; 72 telas, 45 planejadas e 27 recortes existentes. [Registro da entrega](registros/registro-v0.11.0-2026-10-04-imp-fidelidade-visual-atlas-fun-referencia-ux-aprovada.md), [atlas](../wireframes/atlas/index.html), [procedência e manutenção](../wireframes/fidelidade.md).

**Decisões:** aplicação como referência da entrada; documento como base visual dos demais módulos. Modo vivo atualiza contratos; modo histórico preserva composição com aviso de exemplo. Regras atuais prevalecem sobre níveis, força, assinaturas e promoção antigos. Ponte permanece privada, sem chat; destinos e autoria respeitados. Importação gera HTML/SVG local, sem support.js ou dependência nova. Renomeação preexistente para nos-app.dc.html preservada, com links atualizados.

**Validações recentes:** 72 prévias, 173 saídas, 360 estados, 41 referências, 52 layouts/28 telas, três rotas e nove ícones; rascunho, convite, abas, teclado, filtros, 12 percursos, mobile/web, movimento reduzido e impressão CSS. Zero erros JavaScript/rede externa. Capturas inspecionadas; revisão independente e reconferência sem achados materiais remanescentes. Scripts em wireframes/tools. Tipos/build/suíte funcional não repetidos: app, banco e manifestos preservados.

**Situação Git:** HEAD b853bbaafc2b87aeca7324246f96ce391de55b24, main; correção atual ainda não commitada ou publicada. A autorização e o envio de 2026-10-03 pertencem ao marco anterior. Versão funcional continua 0.11.0; esta edição não cria versão de desenvolvimento.

**Bloqueios e próximo passo:** nenhuma pendência para o artefato corrigido. Permanecem contratos das telas planejadas e composição web dos módulos aprovados só em móvel. Continuar manutenção do atlas junto às entregas e fechar o contrato da Tela 38 — Nossa Árvore antes de implementar indicadores.

## Publicação autorizada do atlas — 2026-10-03

Usuário autorizou commit e push abrangendo o atlas, sua manutenção contínua e a reorganização dos materiais. Branch main; fetch confirmou ausência de divergência a partir de e3643b6. [Registro de publicação](registros/planejamento-2026-10-03-publicacao-wireframe-github.md).

**Validação final desta publicação:** 84/84 testes Playwright desktop/mobile, tipos e build aprovados novamente; atlas verificado com 72 prévias/saídas, 360 estados e 12 percursos sem erro JavaScript; 617 links locais de toda a documentação e README sem alvo ausente. Os 35 renomes têm conteúdo idêntico (R100); manifestos e código de aplicação preservados. Revisão independente final sem achado bloqueante no atlas ou escopo; autorrevisão e diff preparados conferidos. Objeto Git inspecionado: 60 arquivos, incluindo 35 renomes R100, atlas e registros; nenhum arquivo de credenciais ou execução temporária. A comparação de HEAD com o hash remoto será feita após o envio. Esta publicação Git não é deploy do aplicativo.

**Continuidade vigente:** fechar contrato de Nossa Árvore e atualizar a Tela 38 junto à implementação. Regra permanente do atlas vivo continua em vigor; versão funcional permanece 0.11.0.

## Última entrega funcional — Confirmação do Hábito após teste

A v0.11.0 conclui o ciclo de teste e confirmação. Novas propostas de Hábito exigem duração inteira de 7 a 30 dias, informada antes do aceite; o último aceite unânime inicia o teste no banco. Após o prazo, o Sim que alcança floor(N/2)+1 até 150 participantes, ou ceil(N/3) acima de 150, ativa o Hábito em transação. N é o conjunto fixo dos participantes originais da proposta, fotografado no ciclo. Ausências não contam como votos; membros posteriores consultam sem entrar na votação. Saída de participante original bloqueia a operação sem reduzir N.

Hábitos legados precisam de duração explicitamente aprovada por todos, sem retroatividade. Revisão pendente bloqueia confirmação. Ajuste ou encerramento continuam exigindo unanimidade, sete dias de reflexão e aplicação explícita. Ajustar testing ou active inicia novo teste com a mesma duração e votos novos; momentos, ciclos e respostas anteriores permanecem no histórico. O hub distingue Ativos; registro e revisão funcionam também em active. As orientações estão visíveis na proposta, no detalhe, na confirmação e antes do ajuste.

**Validação:** 84/84 testes Playwright desktop/mobile; tipos e build aprovados. Cinco arquivos de banco passaram, incluindo fixtures reais de 150/151 participantes (76/51 votos). Jornada local com cinco contas verificou criação pela interface, prazo, maioria 3/4, simultaneidade, isolamento, entrada posterior, legado, active, ajuste e layout móvel; dados temporários removidos e servidor de teste encerrado. Migração 20261003120000 aplicada localmente e no nos-dev em transação com histórico; 13 assinaturas/corpos normalizados conferidos sem divergência, duas políticas de leitura e helper sem execução direta por authenticated. CLI remota parou na inicialização do papel; editor SQL foi a alternativa. Interface autenticada validada localmente, sem repetição remota. Autorrevisão e revisão independente corrigiram orientação sobre novo teste, âncora documental e limpeza do script.

**Objetivo/critério atendido:** prazo persistido, confirmação explícita proporcional, orientações visíveis, privacidade e histórico preservados. **Bloqueios:** nenhum para este recorte. Publicação pública, progresso, reflexões e Essência continuam fora dele.

**Próximo passo executável:** definir o contrato de dados reais da Tela 07 — Nossa Árvore, confrontando catálogo v2.1 com impacto v1.4 e marcos v1.6. Escolher o recorte sustentado pelos dados existentes antes de implementar níveis, experiência ou indicadores; não usar os números de exemplo do protótipo como integração. A conferência autenticada no nos-dev permanece uma validação complementar da interface. [Registro v0.11.0](registros/registro-v0.11.0-2026-10-03-imp-confirmacao-habito-fun-teste-votacao-proporcional.md); [contrato](funcionalidades/confirmacao-habito.md); [plano executado](planos/confirmacao-habito.md).

## Marco anterior — Revisar Hábito

A v0.10.0 implementa revisão de Hábito em teste: ajuste do combinado ou encerramento consensual. Solicitações não alteram o combinado até unanimidade dos envolvidos originais, sete dias completos desde a criação e aplicação explícita por participante. Recusa preserva o combinado; encerramento conserva momentos e impede novas gravações. Apenas uma revisão pendente por Hábito. A interface consulta prontidão agregada sem revelar votos individuais.

**Validação:** 80/80 testes Playwright desktop/mobile, tipos e build aprovados; três arquivos de teste de banco passaram. Script local com três contas verificou ajuste, prazo, falta de consenso após prazo, recusa, isolamento, histórico, encerramento, concorrência e layout móvel. Dados temporários removidos. Migração 20261002230000 aplicada localmente e no nos-dev; corpos normalizados das quatro funções coincidem. CLI remota parou na inicialização do papel de conexão; aplicação e histórico realizados em transação pelo editor SQL. Interface autenticada testada localmente, sem repetição remota. Revisão independente encontrou ação prematura de aplicação, corrigida com RPC agregada e teste; segunda revisão sem novos achados.

**Próximo passo daquele marco, concluído na v0.11.0:** especificar confirmação do Hábito após teste, com duração de 7 a 30 dias conforme v1.2/v2.4. Definir início/duração, tratamento dos Hábitos existentes sem prazo, consentimento e compatibilidade de acordo ativo. Os sete dias de reflexão da revisão são independentes. [Continuidade detalhada](funcionalidades/confirmacao-habito.md). Essência, progresso e conversa de cuidado continuam dependências próprias. [Registro v0.10.0](registros/registro-v0.10.0-2026-10-02-imp-revisao-habito-fun-consentimento-reflexao.md).

## Marco anterior — registro de momento do Hábito

A v0.9.0 implementa **Registrar momento** com humor, nota opcional, autoria e histórico real no detalhe. A migração cria leitura protegida por RLS e uma função autenticada que exige vínculo, aceite individual e Hábito em teste. Naquele marco, Revisar permanecia sem ação ativa; o recorte foi entregue na v0.10.0. [Registro v0.9.0](registros/registro-v0.9.0-2026-09-29-imp-registro-momento-habito-fun-historico-real.md).

**Situação:** migração `20260929220000` aplicada no Supabase local e no `nos-dev`, com quatro versões alinhadas. `supabase test db` passou; três contas locais verificaram gravação, leitura, isolamento e interface em desktop/celular. A navegação do histórico foi testada com inserção entre páginas. A revisão independente encontrou e permitiu corrigir cursor instável e parâmetro repetido; a conferência final não encontrou achados materiais. Após a instalação dos navegadores, a verificação final aprovou 78/78 testes Playwright, além do sucesso de tipos e build na v0.9.0. **Continuidade desse marco:** recorte de Revisar aprovado em 2026-10-02 e entregue na v0.10.0; a v0.9.0 consta no commit `381a308`.

## Objetivo e situação histórica — v0.11.0

O onboarding web contempla **Escolher caminho** (`/comecar`), **Tipo** (`/comecar/tipo`), **Propósito** (`/comecar/proposito`), **Conta** (`/conta`), **Convite inicial** (`/comecar/convite-inicial/[id]`) e **Entrada por convite** (`/comecar/convite`). A área protegida inclui Home (`/nucleos/[id]`), agenda (`/nucleos/[id]/agenda`), Acordos (`/nucleos/[id]/acordos`), Detalhe do Hábito (`/nucleos/[id]/acordos/[agreementId]`) , Registrar momento (`/nucleos/[id]/acordos/[agreementId]/registrar`) Revisar (`/nucleos/[id]/acordos/[agreementId]/revisar`) e Confirmar (`/nucleos/[id]/acordos/[agreementId]/confirmar`). A migração atual chegou ao `nos-dev`; a interface desta rota foi validada com Supabase local. O app ainda não foi publicado.

**Critérios de aceite da entrega v0.5.0:** exibir nome, tipo, propósito e vínculo reais para participante autorizado; oferecer convite apenas ao criador; manter autenticação e RLS; distinguir ausência de acesso de falha de consulta; informar carregamento, erro e alcance inicial sem simular árvore, agenda ou gratidão. Os fluxos de conta e associação foram testados com contas distintas na v0.4.0.

**Arquivos principais:** `src/app/nucleos/[id]/`, `src/features/nuclei/nucleus-access.ts`, `src/features/nuclei/nucleus-home-details.ts`, `tests/nucleus-home.spec.ts`; base de conta e dados em `src/lib/supabase/`, `src/proxy.ts` e `supabase/migrations/`.

## Entrega concluída — Tela 04 Acordos

O hub privado em `/nucleos/[id]/acordos` está concluído na v0.7.0. O recorte inclui propostas de Hábitos e Experiências com descrição, momento e frequência, respostas individuais, aceite unânime para entrada em teste, recusa explícita, filtros e estado vazio de Essência. Nenhum progresso ou acordo exemplar é simulado. Há link na Home. A migração `supabase/migrations/20260928120000_create_nucleus_agreements.sql` foi aplicada e conferida no `nos-dev`.

**Critérios de conclusão:** revisar o SQL/RLS e o diff, aprovar testes/tipos/build, aplicar a migração em ambiente de desenvolvimento identificado, verificar o fluxo com duas contas e isolamento entre Núcleos, atualizar a versão e os registros após essas evidências.

**Arquivos principais:** `src/app/nucleos/[id]/acordos/`, `src/features/agreements/`, migração acima, `supabase/tests/nucleus_agreements.sql` e `tests/agreement-input.spec.ts`. [Registro da entrega](registros/registro-v0.7.0-2026-09-28-imp-hub-acordos-fun-propostas-consentimento.md).

**Validações recentes:** 78 testes Playwright desktop/mobile, `npm.cmd run typecheck` e `npm.cmd run build` passaram na v0.9.0 em 2026-10-01.

**Continuidade:** a Tela 05 foi entregue inicialmente na v0.8.0 e recebeu histórico na v0.9.0; a ação Revisar da Tela 06 foi integrada na v0.10.0. Publicação pública continua fora de escopo.

## Entrega concluída — agenda interna

Agenda por Núcleo concluída na **v0.6.0**: eventos pontuais com título, intenção opcional, início/fim e fuso; convite aos integrantes atuais; resposta individual; edição/remoção pelo autor ou criador; leitura isolada por RLS. A tela fica em `/nucleos/[id]/agenda`, ligada à Home. O recorte exclui sincronização externa, recorrência e vínculo com outros módulos.

**Arquivos da entrega:** `src/app/nucleos/[id]/agenda/`, `src/features/calendar/`, `supabase/migrations/20260927221149_create_nucleus_calendar.sql`, `tests/calendar-event.spec.ts`, `tests/nucleus-calendar.spec.ts` e [registro da agenda](registros/registro-v0.6.0-2026-09-27-01-imp-agenda-interna-fun-eventos-nucleo.md).

**Decisão:** eventos e respostas são visíveis apenas aos integrantes; operações de escrita passam por RPCs que conferem `auth.uid()` e associação no banco. O calendário interno é a fonte oficial. Integrantes que entrarem depois da criação poderão ler o evento, mas não recebem convite retroativo nesta fatia.

**Validação da entrega v0.6.0:** migração SQL aplicada ao `nos-dev` e confirmada no painel como `20260927221149_create_nucleus_calendar`. Em sessão real, a conta criadora criou, respondeu, editou e removeu um evento; a participante viu o convite sem controles de edição, respondeu e recebeu confirmação. Um segundo Núcleo temporário sem convite foi criado; a participante abriu a agenda original e recebeu 404 na agenda temporária. O segundo Núcleo foi excluído por identificador e nome; o banco retornou exatamente um registro removido e voltou a contar um Núcleo. Revisão independente encontrou dois casos de borda, corrigidos com fallback de fuso e paginação. Na conferência de entrega, a primeira execução paralela teve nove timeouts ao encerrar contextos mobile em disco lento; `npm.cmd test -- --workers=1` aprovou os 64 testes desktop/mobile. `npm.cmd run typecheck` e build de produção passaram. Sem sessão, a rota redireciona para `/conta`.

**Continuidade após a agenda:** a Tela 04 — Acordos foi concluída na v0.7.0; evidência e limites constam em [Entrega concluída — Tela 04 Acordos](#entrega-concluída--tela-04-acordos). A credencial de acesso permanece fora do repositório. Publicação pública exige revisão própria de privacidade e operação.

**Unidades pendentes de commit neste marco histórico:** nenhuma para a correção visual e orientação de prioridade alta; inclusão no commit confirmada por inspeção do objeto e comparação da árvore. Mensagem: `docs(wireframe): alinhar atlas ao app e consolidar prioridade visual`.

**Contador de interações:** 103: 102 persistidas + publicação Git autorizada do MVP 03. Início em 2026-09-25; último marco de over-engineering: 100, baixo, auditado em 2026-10-13; próxima auditoria: 200.

## Ferramentas e execução — v0.10.0

Superpowers: planejamento, TDD, depuração, revisão e verificação aplicados. Context7 consultado para Next.js/Supabase; guias locais do Next.js 16.3.6 complementaram a consulta, pois essa versão não apareceu no catálogo versionado. Octocode CLI 19.1.0 disponível e usado para dependentes de habit-access.ts; ALLOWED_PATHS foi definido somente no processo de consulta. Grafo sintático parcial por imports não resolvidos, complementado com leitura local. Docker reiniciado e Supabase local disponível. CLI Supabase em cache foi usada diretamente; invocação npx não retornou prontamente. Aplicação remota concluída via painel autenticado, sem alteração de credenciais.

- [Plano executado da revisão](planos/revisao-habito.md).

**Conferência final v0.10.0:** tipos e build repetidos após versionamento, manifestos alinhados, 90 links locais sem alvo ausente e diff sem erros de formatação. Consulta local confirmou zero Núcleos temporários do verificador. Este era o estado anterior à autorização Git de 2026-10-03; não houve deploy.

## Decisões vigentes

- TypeScript, React, Next.js e Tailwind para a web; Supabase para autenticação e banco. Capacitor será avaliado depois da web, Android antes de iOS.
- Todos os tipos de Núcleo usam o catálogo existente. Só o identificador validado do tipo viaja na URL; nome e propósito não são colocados na URL nem persistidos antes da criação explícita.
- O servidor valida a sessão com `auth.getUser()`. Funções SQL usam `auth.uid()`, associam o criador na mesma transação e limitam leitura por RLS. O convite exige código completo, expira em sete dias e só entra em vigor com aceite explícito. A interface oculta uma prévia quando o código digitado deixa de corresponder ao código conferido.
- O primeiro convite real teve código exposto em captura/chat e foi revogado no painel. O substituto foi gerado e usado sem reproduzir seu código em documentação ou respostas. Não registrar e-mails, senhas, tokens, códigos ou conteúdo afetivo nos documentos de andamento.
- A v0.4.0 é MINOR pelas novas rotas e integração. A v0.3.0 de Propósito e as versões anteriores permanecem registradas historicamente. A edição v2.8 da especificação de segurança é versão documental, independente da versão do aplicativo.
- A v0.5.0 é MINOR pela primeira Home do Núcleo. A página consulta apenas o vínculo próprio e o Núcleo sob RLS; tipo, nome e propósito vêm do banco. A ação de convite deriva do papel `creator`.
- A v0.6.0 é MINOR pela agenda interna. Eventos e respostas pertencem ao Núcleo; leitura exige vínculo sob RLS e alterações passam por RPCs autenticadas. Árvore e gratidão ainda exigem contratos e permissões próprios.
- A v0.7.0 é MINOR pela Tela 04 Acordos. Propostas pertencem ao Núcleo, respostas são individuais e a unanimidade é necessária para iniciar teste; uma proposta não equivale a acordo ativo. Essência e progresso não são simulados.
- A v0.8.0 é MINOR pelo recorte inicial da Tela 05 e sua nova rota. O detalhe lê exclusivamente Hábito em teste e a resposta própria; dados de acompanhamento ainda indisponíveis são explicados sem simulação.
- A v0.9.0 é MINOR pela ação real de Registrar momento, nova rota, histórico e contrato persistido. Notas são visíveis ao Núcleo; somente participante que aceitou pode gravar. Revisão foi integrada na v0.10.0; este é o limite histórico da v0.9.0.
- Cada mudança tem registro datado em `registros/`, com versão, Imp. e Fun. no título e arquivo. O monitoramento automático continua cancelado.

## Evidências e limites

- Supabase `nos-dev`: migração remota `20260927173656_create_nuclei_and_invitations`, três tabelas, quatro funções e RLS verificados no painel. O SQL local tem o mesmo número de versão.
- Fluxo real: uma conta confirmada criou Núcleo e vínculo `creator`; outro convite ativo substituiu o revogado; conta diferente conferiu e aceitou. Consulta agregada no banco confirmou **um `creator` e um `member`**. Antes do aceite efetivo, o navegador convidado recebeu página não encontrada após F5; depois, ambos os navegadores mantiveram o resumo visível após F5. Isso valida o acesso positivo e a negativa anterior para a conta ainda não associada.
- Houve uma primeira tentativa que redirecionou para o resumo sem criar `member`; a recarga da conta convidada mostrou página não encontrada. A segunda tentativa, com sessão convidada confirmada, criou o vínculo. A causa exata da primeira tentativa não foi reproduzida; a função de aceite já tratava de forma idempotente quem pertencia ao Núcleo. O registro conserva a investigação sem atribuir causa não demonstrada.
- Verificações locais após os ajustes finais: `npm.cmd run typecheck`, 46 testes Playwright desktop/mobile, `npm.cmd run build` e `git diff --check` passaram. Foram conferidos 71 links locais sem alvo ausente; `package.json` e lockfile coincidem na v0.4.0.
- A revisão independente estática apontou uma prévia que permanecia visível após editar o código e documentação defasada. A prévia foi vinculada ao código exibido, os registros foram atualizados e a revisão de confirmação não encontrou achados remanescentes. A autorrevisão do diff não encontrou outro problema no escopo.
- Na v0.5.0, 52 testes Playwright desktop/mobile, `npm.cmd run typecheck` e `npm.cmd run build` passaram. Os testes novos cobrem tipo, papel, convite e distinção entre sessão ausente/expirada e falha do Auth; a suíte confirma que a rota continua exigindo conta. O novo layout não foi revalidado com sessão real do Supabase nesta interação. A revisão independente apontou a classificação de erro do Auth, corrigida com teste de regressão. Revisão do diff e `git diff --check` constam no [registro](registros/registro-v0.5.0-2026-09-27-imp-home-nucleo-fun-resumo-protegido.md).
- Na entrega v0.4.0, a CLI falhou no transporte à Management API e a migração foi aplicada pela API autenticada; naquela etapa, Docker inativo impediu teste local do SQL. Esses impedimentos de ambiente foram resolvidos para a v0.7.0. Expiração real de sete dias, limites de envio de e-mail, SMTP próprio, rate limiting operacional, recuperação de senha, Home completa e empacotamento nativo permanecem fora das entregas atuais. Não tratar o app como pronto para publicação pública.

## Continuidade e commit

- A Home v0.5.0, a agenda v0.6.0, Acordos v0.7.0, a Tela 05 v0.8.0 e o registro de momento v0.9.0 estão registrados no Git. O ambiente local foi validado com contas no Supabase local e migração aplicada ao `nos-dev`. Publicação pública segue condicionada a SMTP, limites operacionais e privacidade.

## Estado das ferramentas

Superpowers disponível e aplicado. Context7 ativo, consultado nesta entrega para Next.js/Supabase; a versão instalada Next.js 16.3.6 foi conferida nos guias locais. No marco v0.9.0, Octocode MCP não estava exposto; a CLI 19.1.0 em cache foi conferida, mas a consulta de grafo naquela sessão falhou ao interpretar JSON no PowerShell; buscas locais precisas complementaram a investigação. Playwright disponível. Docker 29.8.1 funcional; Supabase local iniciado nesta entrega. CLI Supabase 2.118.0 autenticada e vinculada ao `nos-dev`; a exceção específica para `api.supabase.com` no Avast eliminou a interceptação HTTPS. Não guardar token no repositório.

Pesquisa externa de ferramentas em 2026-09-29 consultou projetos e documentação oficiais. Candidatos priorizados: Supabase CLI + pgTAP para contratos/RLS; Renovate ou Dependabot para atualizações controladas; Sentry para observabilidade após lançamento; axe-core integrado ao Playwright para acessibilidade. Lighthouse CI, Gitleaks e CodeQL são opções condicionais de CI/segurança; nenhum foi instalado ou configurado. Não adicionar essas ferramentas até a etapa funcional apropriada.

## Índice

- [v0.13.3 — Publicação do padrão e migração de comparações](registros/registro-v0.13.3-2026-10-10-06-imp-publicacao-comparacoes-fun-rastreabilidade-migracao.md).
- [v0.13.3 — Migração de galerias e referências](registros/registro-v0.13.3-2026-10-10-05-imp-migracao-comparacoes-fun-caminhos-versionados-telas.md).
- [v0.13.3 — Identificação da tela nos nomes das comparações](registros/registro-v0.13.3-2026-10-10-04-imp-diretriz-comparacoes-fun-identificacao-tela.md).
- [v0.13.3 — Diretriz de nomes versionados de comparações](registros/registro-v0.13.3-2026-10-10-03-imp-diretriz-comparacoes-fun-nomes-versionados.md).
- [v0.13.0 — Publicação da navegação](registros/registro-v0.13.0-2026-10-07-06-imp-publicacao-git-fun-rastreabilidade-navegacao.md).
- [v0.13.0 — Navegação e sessão](registros/registro-v0.13.0-2026-10-07-05-imp-navegacao-protegida-fun-sessao-seus-nucleos.md).
- [Contrato de navegação e sessão](funcionalidades/navegacao-sessao.md).
- [v0.12.0 — Publicação de Visão global e procedimentos](registros/registro-v0.12.0-2026-10-07-04-imp-publicacao-atlas-fun-visao-global-procedimentos.md).
- [v0.12.0 — Visão global, sincronização e comparações](registros/registro-v0.12.0-2026-10-07-03-imp-visao-global-atlas-fun-sequencia-sincronizacao-comparacoes.md).
- [Procedimento permanente de comparações](../wireframes/comparacoes/readme.md).
- [v0.11.0 — Fidelidade visual do atlas](registros/registro-v0.11.0-2026-10-04-imp-fidelidade-visual-atlas-fun-referencia-ux-aprovada.md).
- [v0.11.0 — Prioridade alta do Atlas vivo](registros/registro-v0.11.0-2026-10-05-imp-prioridade-atlas-vivo-fun-orientacao-visual-implementacao.md).
- [v0.11.0 — Publicação de fidelidade e prioridade visual](registros/registro-v0.11.0-2026-10-05-02-imp-publicacao-atlas-fun-fidelidade-prioridade-visual.md).

- [Histórico](historico.md): eventos relevantes em ordem cronológica.
- [Brag document](../brag/brag.md): contribuições verificáveis.
- [Primeira tela](funcionalidades/escolher-caminho.md): escopo e continuidade.
- [v0.1.0 — Escolher caminho](registros/registro-v0.1.0-2026-09-24-imp-tela-escolher-caminho-fun-entrada-nucleo.md).
- [v0.2.0 — Tipo de Núcleo](registros/registro-v0.2.0-2026-09-25-01-imp-tela-tipo-nucleo-fun-selecao-vinculo.md).
- [v0.2.0 — Versionamento e rastreabilidade](registros/registro-v0.2.0-2026-09-25-02-imp-documentacao-versionada-fun-rastreabilidade.md).
- [v0.2.0 — Registro histórico](registros/registro-v0.2.0-2026-09-25-03-imp-padronizacao-registro-historico-fun-rastreabilidade.md).
- [v0.3.0 — Propósito do Núcleo](registros/registro-v0.3.0-2026-09-27-imp-tela-proposito-nucleo-fun-rascunho-local.md).
- [v0.4.0 — Autenticação, criação e convite](registros/registro-v0.4.0-2026-09-27-imp-integracao-supabase-fun-criacao-convite.md).
- [v0.5.0 — Home do Núcleo](registros/registro-v0.5.0-2026-09-27-imp-home-nucleo-fun-resumo-protegido.md).
- [v0.6.0 — Agenda interna do Núcleo](registros/registro-v0.6.0-2026-09-27-01-imp-agenda-interna-fun-eventos-nucleo.md).
- [v0.7.0 — Tela 04 Acordos](registros/registro-v0.7.0-2026-09-28-imp-hub-acordos-fun-propostas-consentimento.md).
- [v0.8.0 — Tela 05 Detalhe do Hábito](registros/registro-v0.8.0-2026-09-29-imp-detalhe-habito-fun-consulta-proposta-teste.md).
- [v0.9.0 — Registro de momento](registros/registro-v0.9.0-2026-09-29-imp-registro-momento-habito-fun-historico-real.md).
- [v0.6.0 — Análise de Genkit, AI SDK e Mastra](registros/registro-v0.6.0-2026-09-29-imp-analise-frameworks-ia-fun-apoio-conversas.md).
- [v0.6.0 — Pesquisa de ferramentas para a stack](registros/registro-v0.6.0-2026-09-29-imp-pesquisa-ferramentas-stack-fun-qualidade-operacao.md).
- [Frontend web](../../README.md#arquitetura-e-decisões-técnicas): stack, segurança e próximos passos.
- [Estado anterior](estado-atual.md): referência histórica.
- `README.md`: protocolo do andamento.

## Planejamento atual — wireframe completo — 2026-10-03

Antes da próxima implementação, foi produzido um guia visual com Conta como Tela 01: 72 desenhos, oito áreas, 12 percursos e as 37 interfaces do catálogo cobertas. **45 telas planejadas** e **27 recortes existentes**, com limites e pendências individuais. [Abrir atlas](../wireframes/atlas/index.html), [guia de uso e decisões](../wireframes/guia.md), [inventário e pendências](../wireframes/cobertura.md), [registro de planejamento](registros/planejamento-2026-10-03-wireframe-completo.md), [decisão de manutenção contínua](registros/planejamento-2026-10-03-manutencao-wireframe-organizacao-telas.md).

**Versão funcional preservada em 0.11.0.** Usuário determinou que esta tarefa não registra versão de desenvolvimento. Nenhuma mudança nas rotas, contratos persistidos ou manifestos. A entrada Conta primeiro pertence ao planejamento; o app atual mantém / → /comecar. Na criação inicial, Git conferido em main, HEAD e3643b6, sem envio remoto. A publicação posterior está registrada acima.

**Critérios e validação:** primeira tela Conta; cobertura integral; permissões e decisões abertas sinalizadas; destinos íntegros. Playwright verificou 72 prévias, saídas, 360 estados, busca, filtros, teclado, 12 percursos, modo web, impressão CSS e ausência de transbordamento horizontal a 375 px; zero erros JavaScript. Capturas inspecionadas. Revisão independente identificou navegação principal em fluxos focados e autoria incorreta no caminho de desejos alheios; ambos corrigidos e reconferidos pelo revisor. Verificação do atlas repetida após correções. Não houve nova validação funcional do app nem exportação de PDF.

**Ferramentas desta tarefa:** Superpowers de entendimento, revisão e verificação; Playwright local. Context7 disponível, sem consulta necessária para desenho offline em tecnologias nativas. Octocode MCP não exposto; sem pesquisa avançada de dependências nesta tarefa, buscas locais delimitadas suficientes. Nenhuma instalação ou dependência nova.

**Próximo passo executável:** wireframe aprovado como referência viva; incorporar ajustes futuros junto às entregas e fechar fontes/contrato da Tela 38 — Nossa Árvore, conforme documento de continuidade já existente, antes de implementar. Bloqueio de implementação: indicadores de crescimento ainda sem contrato; não bloqueia o material de planejamento.

## Marco anterior — Tela 05 Detalhe do Hábito na v0.8.0

O recorte inicial da Tela 05 foi concluído na v0.8.0: a rota `/nucleos/[id]/acordos/[agreementId]` lê apenas propostas de Hábito em `testing` pertencentes ao Núcleo autenticado. O hub liga esses itens ao detalhe, que apresenta descrição, momento, frequência, data UTC e resposta própria. Naquele marco, histórico e reflexões, calendário de prática, progresso, revisão, impacto, linguagem de cuidado e evento associado não tinham dados reais. O histórico de momentos chegou na v0.9.0. [Registro v0.8.0](registros/registro-v0.8.0-2026-09-29-imp-detalhe-habito-fun-consulta-proposta-teste.md).

**Validação:** teste da rota sem sessão passou em desktop e móvel após falhar antes da implementação; 78 testes Playwright, tipos e build passaram na conferência de 2026-10-01. Revisão independente apontou indicação do fuso, corrigida. Supabase local e três contas temporárias verificaram acesso autorizado, link do hub, isolamento entre Núcleos, categoria/estado e leitura apenas da resposta própria. Dados temporários removidos. A nova tela não foi testada no `nos-dev`.

**Continuidade daquele marco:** a ação de registro e o histórico foram entregues na v0.9.0. Revisar Hábito em teste foi entregue na v0.10.0 com consenso e reflexão; acordo ativo ainda exige confirmação após teste. Conferir permissões da matriz v2.5, regras dos fluxos v2.2 e contratos v2.4 antes de expor ação ativa. Progresso, árvore e evento associado dependem de contratos próprios. A publicação pública permanece fora de escopo.

## Regra permanente — wireframe vivo — decisão de 2026-10-03

O usuário determinou que o wireframe será mantido continuamente para refletir **todo o desenvolvimento atual e futuro**. Ele passa a ser a referência visual viva do produto; a criação inicial não encerra sua manutenção. Esta decisão amplia o uso anterior como planejamento das próximas telas, sem criar uma nova versão de desenvolvimento nesta atualização documental.

- Ao planejar ou alterar telas, rotas, navegação, regras, permissões, dados ou estados de interface, consultar o atlas e atualizar os desenhos e fichas afetados no mesmo conjunto lógico da entrega.
- Ao concluir cada recorte, confrontar o wireframe com o comportamento real: atualizar situação, ações, destinos, contratos, permissões, limitações e pendências. Elementos futuros continuam identificados como planejados; não marcar uma tela inteira como concluída quando só um recorte existe.
- Manter coerentes [atlas e fichas](../wireframes/atlas/index.html), [guia](../wireframes/guia.md), [cobertura e pendências](../wireframes/cobertura.md) e o registro da entrega. Atualizar a referência funcional do atlas quando a versão real do aplicativo mudar; isso não significa incrementar a versão apenas para editar o wireframe.
- Preservar os IDs existentes sempre que possível; acrescentar telas e registrar substituições ou consolidações sem perder a referência às interfaces antigas. Conferir destinos, links, estados e apresentação das partes alteradas; ampliar a verificação se a mudança afetar renderização ou navegação compartilhada.
- Em retomadas, conferir as fichas relevantes contra o código e as evidências atuais. Diferenças devem ser corrigidas ou sinalizadas explicitamente antes de considerar a entrega concluída.

**Protótipo e materiais de origem:** pasta movida pelo usuário para [docs/Telas](../telas/layout-inicial/nos-app.dc.html). HTML, PDF, imagens e extrações permanecem como fontes históricas; o atlas vivo acompanha a evolução. Não recriar a pasta antiga na raiz.

## Publicação Git — 2026-10-03 — v0.10.0

Usuário autorizou commit e push com descrição abrangente. [Registro desta preparação](registros/registro-v0.10.0-2026-10-03-imp-publicacao-git-fun-continuidade-confirmacao.md). Próximo passo documentado com fontes, decisões pendentes e critérios observáveis; sem nova funcionalidade iniciada.

**Validação para publicação em 2026-10-03:** 80/80 testes Playwright, três arquivos de teste do banco, checagem de tipos e build aprovados novamente; 121 links locais sem alvo ausente e diff sem erro de formatação. Revisão independente final sem novos achados de implementação.

## Retomada da confirmação — 2026-10-03

Objetivo ativo: definir o contrato da confirmação do Hábito após teste, próximo passo da v0.10.0. HEAD e main remoto conferidos diretamente em e315b12f37b6c94718c1d56d4b73c7d4b722b14a; diretório inicialmente limpo. Instruções AGENTS.md fornecidas na conversa aplicadas; o arquivo permanece removido pelo commit remoto anterior.

Proposta concreta em [confirmação do Hábito](funcionalidades/confirmacao-habito.md#proposta-de-recorte--retomada-em-2026-10-03): duração escolhida de 7 a 30 dias, início no último aceite, novo ciclo consensual para legado sem datas, confirmação unânime após prazo, reutilização da revisão e compatibilidade de active. **Aguarda aprovação; escolhas ainda não são decisões vigentes.** Próximo passo executável: confirmar o recorte, planejar esquema/migração e implementar com testes dos contratos. Sem código, migração ou mudança de versão nesta retomada.

Superpowers using-superpowers, brainstorming e verification-before-completion lidos. Octocode CLI 19.1.0 operacional para consulta local, grafo parcial complementado por leitura precisa. Context7 exposto, sem consulta nesta etapa de regras de negócio. Validação documental e autorrevisão do diff; resultados funcionais acima pertencem à entrega anterior.

- [Registro desta retomada](registros/registro-v0.10.0-2026-10-03-imp-retomada-confirmacao-fun-proposta-contrato.md).

- [v0.11.0 — Confirmação com votação proporcional](registros/registro-v0.11.0-2026-10-03-imp-confirmacao-habito-fun-teste-votacao-proporcional.md).
- [Plano de confirmação executado](planos/confirmacao-habito.md).

**Conferência final da v0.11.0:** tipos e build repetidos após manifestos; git diff --check aprovado na configuração real do repositório; 491 links locais e suas âncoras sem alvo ausente. Revisão independente de confirmação aprovou as correções e indicou cabeçalho documental P3, corrigido e conferido. Sem achados materiais remanescentes.

- [Próximo recorte — Nossa Árvore](funcionalidades/nossa-arvore.md): fontes, base real, lacunas e critérios de aceite.

- [Publicação Git e continuidade da v0.11.0](registros/registro-v0.11.0-2026-10-03-02-imp-publicacao-git-fun-continuidade-arvore.md).

**Conferência final da v0.12.0 — 2026-10-07:** tipos e build aprovados após proteção dos logs de callbacks; revisão independente desse ajuste sem achados. Seis telas em duas larguras reconferidas sem diferenças de rótulos/títulos/subtítulos/cor/fonte e sem transbordamento. 428 links nos 46 documentos locais modificados/novos e 171 links do atlas sem destino ausente; `git diff --check` aprovado. Aplicativo compilado disponível em http://127.0.0.1:3000; galeria/atlas em http://127.0.0.1:3400, processos locais desta sessão, sem publicação.

## Retomada — 2026-10-02

Código, documentação e Git conferidos: HEAD e referência local origin/main coincidem em 381a308; não houve fetch. Alteração preexistente deste documento preservada. Próxima entrega proposta: revisão do Hábito em teste com ajustes ou encerramento consensual, histórico preservado e reflexão de sete dias. Recorte aprovado na interação seguinte e implementado na v0.10.0; consulte a entrega atual.

- [Registro de retomada](registros/registro-v0.9.0-2026-10-02-imp-retomada-projeto-fun-escopo-revisao.md).
