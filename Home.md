Olá, pessoal! :)
O programinó é um jogo baseado no dominó tradicional, adaptado para abordar o conteúdo de tipos de dados na programação.
Para testar e começar a jogar, seguem algumas instruções que estou usando baseada na lib de dominó que achei.

Você deve ir até o local do código, por exemplo: `C:\Users\gpn\Desktop\TCC\myenv\Scripts\activate`

`python`

`import programino`

`from programino import Head`

`d = programino.Domino(Head(float),Head(float))` -> faz com o que o jogo comece com a peça do float, float (como fazemos com o "dozão" no dominó tradicional)

`s = programino.Series(target_score=5)` -> define o score geral como 5. O time que chegar primeiro nesse score, ganha
s -> mostra o score configurado e ambos scores dos dois times

`s.scores` -> mostra os scores dos dois times

`g = programino.Game.new(starting_domino=d)` -> começa um novo jogo com a peça inicial passada acima

`g` -> mostra o jogo em si, as peças que os jogadores ainda tem e de quem é a vez de jogar

`g.hands` -> mostra todas as peças que os 2 jogadores tem em mãos

`g.hands[0]` -> mostra todas as peças que o jogador 1 tem em mãos

`g.board` -> Mostra como está o jogo em si

`g.valid_moves` -> mostra quais são as possíveis jogadas. Mostra as peças e se elas devem ser colocadas a esquerda(true) ou direita(false)

`g.make_move(*g.valid_moves[0])` -> escolhe qual a peça deve ser usada de acordo com o resultado obtido no comando de valid_moves (a lista começa do zero)

`g.turn` -> retorna número do jogador da vez

`g.result`-> retorna status do jogo (none se em progresso ou qual jogador venceu e com quantos pontos)

`b = programino.SkinnyBoard()` -> retorna os valores das extremidades da esquerda e direita do tabuleiro do jogo