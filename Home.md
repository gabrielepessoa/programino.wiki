Olá, pessoal! :)

Este projeto trata-se de um trabalho de conclusão de curso para obtenção do diploma em Bach. Sistemas de Informação na UFRPE. Carinhosamente, o chamei de **Programinó**. O programinó é um jogo baseado no dominó tradicional, adaptado para abordar o conteúdo de tipos de dados na programação.

Para testar e começar a jogar, seguem algumas instruções que estou usando baseada na lib de dominó que achei. (Por enquanto que não desenvolvo a interface gráfica). 

Você deve ir até o local do código, por exemplo: `C:\Users\gpn\Desktop\TCC\myenv\Scripts\activate`

`python`

`import programino`

`from programino import Head`

`from programino.ia_programino import IAProgramino`

`d = programino.Domino(Head(float),Head(float))` -> Faz com o que o jogo comece com a peça do float, float (como fazemos com o "dozão" no dominó tradicional)

`s = programino.Series(target_score=5)` -> Define o score geral como 5. O time que chegar primeiro nesse score, ganha

`s` -> mostra o score configurado e ambos scores dos dois times

`s.scores` -> Mostra os scores dos dois times

`g = programino.Game.new(starting_domino=d)` -> Começa um novo jogo com a peça inicial passada acima

`g` -> Mostra o jogo em si, as peças que os jogadores ainda tem e de quem é a vez de jogar

`g.hands` -> Mostra todas as peças que os 2 jogadores tem em mãos

`g.hands[0]` -> Mostra todas as peças que o jogador 1 tem em mãos

`g.board` -> Mostra como está o jogo em si

`g.valid_moves` -> Mostra quais são as possíveis jogadas. Mostra as peças e se elas devem ser colocadas a esquerda(true) ou direita(false)

`g.make_move(*g.valid_moves[0])` -> Escolhe qual a peça deve ser usada de acordo com o resultado obtido no comando de valid_moves (a lista começa do zero)


Comandos para acionar a inteligência artificial desenvolvida através do algoritmo de minimax

`from programino.ia_programino import IAProgramino`

`move = IAProgramino().chose_better_move(g)` -> seleciona peça para melhor jogada

`g.make_move(*move)` -> joga a peça que contém a melhor jogada

`g.make_random_move()` -> joga qlqr peça entre as jogadas válidas que estão nas mãos do jogador atual

`g.turn` -> Retorna número do jogador da vez

`g.result`-> Retorna status do jogo (none se em progresso ou qual jogador venceu e com quantos pontos)

`b = programino.SkinnyBoard()` -> Retorna os valores das extremidades da esquerda e direita do tabuleiro do jogo