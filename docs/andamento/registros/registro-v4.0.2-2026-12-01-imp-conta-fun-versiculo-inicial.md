# Registro — v4.0.2 — 2026-12-01 — Imp. da Conta com Fun. de exibição do versículo inicial

**Status.** Validado localmente, pendente de commit.

**Objetivo.** Substituir o título do painel público da Conta por “Será que dois andarão juntos, se não estiverem de acordo?”, com “juntos” e “acordo” em tom terracota e a referência “Amós 3:3” abaixo.

**Decisões e arquivos.** O componente account-story inclui o versículo no título existente, com a fonte Georgia e tamanho responsivo de 1,45 a 2,15 rem, além da referência em linha própria. O Atlas espelha o título e o destaque nas fichas 01 e 02, que compartilham o painel. A versão de correção está sincronizada nos manifestos, arquivos de trava, estado e Atlas.

**Integrações e limites.** Ajuste de conteúdo e estilo no painel compartilhado pelos modos públicos da Conta. O Supabase local estava indisponível. A conferência pública usou o servidor direto do Angular.

**Validação e resultado.** Chrome via Playwright em 390 e 1280 pixels na rota /conta e na tela 01 do Atlas. Conferidos antes e depois, texto integral, referência visível, estilo de destaque aplicado e largura sem transbordamento.

**Próximo passo.** Commit atômico quando autorizado.
