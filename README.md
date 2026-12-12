# Técnica do Alpha-Beta

Este projeto implementa o jogo da velha em Java para uma pessoa jogar contra o computador. O usuário joga com `O` e o computador com `X`.

## Como o algoritmo funciona

O programa constrói uma árvore com os tabuleiros que podem surgir a partir das jogadas possíveis. Cada nó representa um estado do jogo e seus filhos representam as jogadas seguintes. A árvore é expandida recursivamente até uma vitória ou até não haver posições vazias.

Os estados finais recebem uma pontuação: `+1` para vitória do computador (`X`), `-1` para vitória do usuário (`O`) e `0` para empate. Em seguida, o programa percorre a árvore de baixo para cima e soma as pontuações dos filhos. Nos nós marcados como `min`, reduz as alternativas a um único filho usando as pontuações acumuladas e verificações de resultados terminais. Quando chega a vez do computador, ele segue o filho que restou para fazer sua jogada.

Essa redução de alternativas busca evitar resultados desfavoráveis. Embora o projeto use o nome Alpha-Beta, a implementação não mantém os limites `alfa` e `beta` do algoritmo clássico: ela faz a seleção diretamente pela comparação de custos na árvore.

#imagens

> Venceu:

<img src="https://github.com/lucasmlima08/Tecnica-do-AlphaBeta/blob/master/img_vitoria.png" width="350" />

> Perdeu:

<img src="https://github.com/lucasmlima08/Tecnica-do-AlphaBeta/blob/master/img_derrota.png" width="350" />

> Consoles:

<img src="https://github.com/lucasmlima08/Tecnica-do-AlphaBeta/blob/master/img_info1.png" width="800" />
<img src="https://github.com/lucasmlima08/Tecnica-do-AlphaBeta/blob/master/img_info2.png" width="800" />
