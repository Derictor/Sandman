# Estado do projeto — BlackDrs

Data da revisão: 2026-12-08

## ANTES
Textos de classe exibiam DES_BD_* e havia descrições com problemas de concordância.

## AGORA
Checkpoint remoto com alteração local de tradução; 32 imagens e 20 XMLs checados sem referências quebradas detectadas na auditoria. Outras correções textuais estão na branch audit/refino-20261208.

## DEPOIS
Validar idioma in-game e comportamento dos espíritos no mapa; implementar eventos anunciados e ainda ausentes.

## Regras permanentes
- Preservar saves; testar só em campanha descartável.
- Antes de editar: fazer inventário, conferir diferença com o checkpoint e guardar backup.
- Depois de editar: verificar XML, caminhos, modelos, imagens, conteúdo versionado e logs.
- Alterações de mapa 3D = repouso, movimento e reações; habilidades/som de combate = interface de cartas.
- Publicar mudanças em branches experimentais primeiro, nunca afirmar integração in-game sem teste real.
- Encerrar Thea 2 após os testes, deixando o executável fechado.

## Prova de carregamento 08/12/2026
- Primeiro carregamento (cache de itens reconstruído): alertas de filtros ItemCargo vazios para várias entidades oníricas.
- Reteste com cache existente: menu carregou com 0 erros e 0 avisos; os filtros vazios não foram corrigidos e devem ser auditados separadamente em reconstrução do cache.


## Balanceamento dos eventos e cartas iniciais — 2026-12-08
### ANTES
Sandman custava 3 pontos iniciais, domínio Magia, e evento de recrutamento rolava 25% após turno 36.
### AGORA (candidato)
Carta UnlockCost=8, UseCost=4, domínio Intelecto (Marovit/Lada/Nyia). Rolagem de encontro reduzida para 12%; limite de turno 36 preservado.
### DEPOIS
Verificar o menu, custos, datas e disparo de evento; revisar os eventos narrativos secundários para aleatoriedade sem bloquear progressão.


### Ajuste do custo de desbloqueio (conferência visual)
- God Points observados no perfil: 2. Sandman passa a UnlockCost 2 e UseCost 4, domínio Intelecto. Chance no evento 12%, a partir do turno 36.
- Teste da carta por Marovit ainda pendente.


### QA visual — seleção dos sete espaços e raridade (08/12/2026)
- Carregamento real até menu: 0 erros `[Error]`; 13 avisos conhecidos relacionados principalmente a filtros de `ItemCargo` vazios na reconstrução do cache e mensagens de eventos temporais. Log preservado em `auditoria/eventos_iniciais_20261208/GameLog_UI_FINAL_20261208.txt`.
- Nyia: cartas originais FCP de filhote apareceram com custo 2/3 e nome PT-BR; Sandman apareceu bloqueado até desbloqueio por 2 pontos, domínio Intelecto, com custo de uso 4. Cartas do Vampiro exibiram custo de uso 5.
- Svarog: a página 2 de cartas mostrou Yuri (Luz, uso 4, desbloqueio 2) e Helden (Turbulência, uso 3, desbloqueio 1), com disponibilidade condicionada ao gasto voluntário de Pontos Divinos.
- Observação de UX: seleção previamente preenchida com custos antigos mostrou 11/7 e Next bloqueado. Usar Auto-select recalculou para 7/7 e liberou Next; Svarog iniciou 0/7. Reavaliar auto-seleção na troca de deuses/perfis. Não alterar automaticamente o perfil/divindade.
- Não se iniciou campanha. Não se gastaram Pontos Divinos. Saves existentes não foram abertos. Jogo fechado após QA.
- Permanecem SEM TESTE: frequência empírica em turnos reais, chance por evento no gerador de mapas, eventual repetição no cooperativo, consumo/recompensa das escolhas. A filtragem de chances está verificada estaticamente e sem erro de carga, mas não comprova distribuição temporal de longo prazo.

## Checkpoint — seguranca de recrutamento unico (08/12/2026)
- ANTES: IsAvailable sem guarda de game, lock(game) sem null e entrega sem checagem explicita de ownerID.
- AGORA: null guards e verificacao da expedicao dona da recompensa, mantendo chance e turno original. Thea 2 inicializou ate o menu com zero erros e zero warnings; saiu normalmente.
- DEPOIS: testar em partidas descartaveis recrutamento unico, coop e caso de personagem escolhido na carta inicial que desaparece do grupo.
- Detalhes no arquivo AUDITORIA_RECRUTAMENTO_2026-12-08.md.
