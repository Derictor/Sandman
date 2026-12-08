# Auditoria técnica — Sandman (8 dez. 2026)

> Base: main, revisada em branch de auditoria para não alterar a instalação existente. Verificação estática; nenhuma afirmação de teste em Thea 2.

## Corrigido nesta branch

- `DATABASE_SUBRACE.xml`: removida a duplicação de `GraphicMale` e `GraphicFemale` para Black Drs.
- `DATABASE_DES_LOCALIZATION.xml`: corrigidas concordância e clareza das descrições de areia, máscara, pipoca onírica e colar, além do nome `Areia dos Sonhos aprimorada` e `Pipoca Onírica`. Nenhuma chave de identificação foi renomeada.

## Conferências concluídas (estáticas)

- 32 imagens declaradas no manifesto com `Path` / `Path2` existentes.
- Todos os arquivos XML, C# e módulo de história declarados em `info.txt` estão presentes.
- 54 chaves declaradas no arquivo de localização; referências `DES_*` essenciais de personagens, receitas, habilidades e tecnologias sem ausências nas categorias examinadas.
- `BD_Sonhos.xml` tem quatro histórias/eventos: O Sonho de Black Drs, Balas do Matrix, Deus dos Sonhos, Hipnose Coletiva.

## Problemas e oportunidades

### Alto — discrepância da documentação

O texto em `info.txt` cita o encontro `Santuário da Areia Noturna` e a `Formatura do Sonho`, mas nenhuma aventura com esses nomes/efeitos foi encontrada em `BD_Sonhos.xml`. Não anunciar essas funcionalidades como prontas sem implementá-las.

### Médio — pesquisa

`BD_UniqueRecruitment.cs` marca `TAG-BD_TECH_DISCOVERED`, mas é necessário comprovar no motor a integração dessa tag ao desbloqueio de pesquisa; `DATABASE_TECH_ITEM.xml` lista receitas diretamente. Verificar se marcação apenas descritiva ou funcional.

### Médio — tradução e instalação

O conteúdo PT-BR foi registrado em `LOC_LIBRARY-BD_PT Language="English"` como fallback. Validar tanto no jogo em inglês quanto no cenário com mod de tradução PT-BR habilitado. A pasta local informada foi `BlackDrs`; README menciona essa pasta, enquanto o repositório chama-se Sandman. Não confundir nome de pasta com ID de mod.

### Médio — recrutamento e coop

O evento de recrutamento requer turno 36 ou superior e chance de 25% quando elegível. Confirmar ritmo desejado de progressão e resultado em cooperativo. `IsAvailable(GameInstance game)` não guarda explicitamente `game == null`, embora seja chamado após obter a instância; adicionar guarda defensiva em revisão que possa ser compilada/testada.

### Ideias de implementação

- Evento de descanso noturno de verdade: troca de recursos por recuperação mental/moral com verificações de custo, sem recompensa vazia.
- Ritos de sonho com desafios mental/espiritual e resultados alternativos; custo de materiais e consequências claras.
- Convergência com a forja de Yuri somente por evento opcional de pesquisa, sem dependência obrigatória entre mods.
- Melhor feedback visual do efeito de sono e revisão de probabilidades/recompensas para não desbalancear coop.

## Teste em jogo

1. Carregar campanha de teste e verificar classe e tooltips.
2. Verificar quatro eventos e se os itens anunciados aparecem após a escolha, com contagem antes/depois.
3. Verificar receitas de Sandman e artefatos; pesquisar, fabricar, equipar e usar em desafios.
4. Em inglês e em PT-BR, identificar IDs cruas `DES_BD_*`.
5. Em cooperativo, verificar que itens e personagem único pertencem ao jogador/expedição corretos.
6. Encerrar o jogo após os testes; preservar saves normais.
