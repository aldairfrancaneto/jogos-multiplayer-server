# 🌐 Servidor multiplayer · Health Education Studio

Servidor de salas que permite jogar online os jogos do **[Health Education Studio](https://aldairfrancaneto.github.io/Health-Education-Studio/)**: o professor conduz a partida no projetor e os alunos ou equipes participam pelo próprio aparelho.

## Como funciona

- O professor cria a sala e recebe um **código curto** (ex.: 4K7P).
- As equipes entram com o código e, se a conexão cair, voltam ao mesmo lugar.
- Toda jogada passa pelo servidor, que define a ordem e a repassa a todos: assim, todos os tabuleiros ficam iguais.
- As salas ficam só na memória: se o servidor reiniciar, elas se encerram.

## Usado por

- Jogos de cartas no modo Desafio (2 a 4 equipes)
- Paciente virtual (até 60 aparelhos)
- Grand Prix da Saúde: Circuito DCNT (até 60 aparelhos)

## Tecnologia

Node.js 18+ · Socket.IO 4 · hospedado no Render

## Autor

**Prof. Dr. Aldair de França Neto**: [Lattes](http://lattes.cnpq.br/4010253873678059)

© Todos os direitos reservados.
