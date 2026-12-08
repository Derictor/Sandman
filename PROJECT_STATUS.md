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
