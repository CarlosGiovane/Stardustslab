# Stardust's Lab

Jogo 3D em um único arquivo, `index.html` (Three.js embutido), publicado pelo GitHub Pages a partir da branch `main`:
https://carlosgiovane.github.io/Stardustslab/

O nome precisa ser `index.html`, em minúsculas.

## Correções de toque (commit 566e65c)

1. **Botões da partida não respondiam ao toque.** O canvas `#jogo` (`z-index:1`) ficava por cima de `#toque` (correr, HAB., AÇÃO) e `#bDuvida`.
   Correção: `z-index:2` em `#toque` e `#bDuvida`.
   Regra: todo controle novo sobre a tela do jogo precisa de `z-index` maior que o dos canvas.

2. **Menu sem resposta (toque e clique).** `lerDesbloq()` era chamada antes da declaração (`const`), o que gerava `ReferenceError` e parava o script antes de ligar os botões.
   Correção: a chamada foi movida para depois das funções de salvar.
   Regra: não usar funções `const` antes da linha em que são declaradas.

3. **Personagem inicial** (não é de toque, corrigido no mesmo commit). O jogo começava com o Patch, que é bloqueado.
   Correção: `escolhido` aponta para o personagem com `inicial:true` (Parafuso).

## Como conferir

- Testar com toque em tela de celular na horizontal: menu, COMO JOGAR, JOGAR, arrastar para mover, AÇÃO, correr, HAB., ❓, pausa e continuar.
- Observar o console: não pode haver erro no carregamento.
- `document.elementFromPoint` no centro de cada botão deve retornar o próprio botão.

Testado apenas em celular simulado (Chromium). O efeito da habilidade (HAB.), o conserto das máquinas e a troca de andar não foram testados.
