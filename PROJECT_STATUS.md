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
