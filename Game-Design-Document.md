| Data | Versão | Descrição | Autor |
|----|------|-------------------------------|-----------|
| 31/03/2018 | 0.1 | Criação do documento | Mateus Roriz |

# 1. Visão Geral
## 1.1 Tema / Cenario / Genero
<p align ="justify"> Jogo baseado em batalha de turnos, com estruturas baseadas em labirintos, Inspirado na jornada de graduação de estudantes de Engenharia de Software da Faculdade do Gama.

## 1.2 Resumo das principais mecânicas
* Batalha em Turnos
* Puzzles
* Exploração de Cenário

## 1.3 Plataformas Almejadas
* Linux/GNU
* Windows
* Mac

## 1.4 Modelo De Monetização
<p align ="justify"> Não é planejada a monetização do projeto visto que o mesmo é fruto de um projeto referente a disciplina de Desenho e Arquitetura de Software, portanto será distribuído gratuitamente junto com seu source code no github após o término da disciplina.

## 1.5 Escopo do Projeto
### 1.5.1 Escala de Tempo do Jogo
* O jogo não terá custo de desenvolvimento para a equipe visto que é um projeto de faculdade sem fins lucrativos.
* O jogo deverá ser desenvolvido no intervalo de tempo de quatro meses referentes à duração da disciplina de Desenho de Software.

### 1.5.2 Tamanho do Time
<p align ="justify"> Oito membros:

* Lucas Souza - Programação e Game Design
* Mateus Roriz - Programação e Arte
* Rudmar Rodrigues - Programação e Game Design
* Sannya Arvelos - Programação e Game Design
* Stéfane Bogéa - Programação e Game Design
* Taynara de Jesus - Programação e Game Design
* Emanuel Holanda - Programação e Game Design
* Kleber Brito - Programação e Game Design

## 1.6 Influencias
### 1.6.1 Frânquia Pokémon
* Jogo Eletrônico.
* Os jogos da franquia pokémon influenciam tanto o posicionamento da câmera e ambientação do cenário.

### 1.6.2 Franquia Final Fantasy
* Jogo Eletrônico.
* Os jogos da franquia Final Fantasy  influenciam o sistema de batalha por turnos e itens encontrados no jogo.

### 1.6.3 Faculdade Unb - Gama
* Local Físico.
* A faculdade Unb é a inspiração para a temática do jogo e também serve como o local em que o jogo é ambientado.

## 1.7 The elevator Pitch
<p align ="justify"> Você gostaria de vivenciar a experiência de um estudante de engenharia de software sem ter que se arriscar no complicado mundo acadêmico? Então FGA- the endless game é o jogo certo para você.

## 1.8 Descrição do Projeto(Breve):
<p align ="justify"> O projeto se trata de um jogo de batalha em turnos ligadas a conhecimentos específicos de uma área, neste caso a de matérias referentes ao currículo de estudantes de engenharia de software, que conta com  puzzles em um cenário de câmera top down com visão isométrica, onde jogadores devem achar o final do mapa, que toma um formato de labirinto, para que possam avançar para o próximo cenário, até que passem por um determinado número de cenários e adquiriam o diploma e assim possam terminar o jogo.

## 1.9 Descrição do Projeto(Detalhada):
<p align ="justify"> O projeto Fga - Endless Game será desenvolvido por 8 alunos da matéria de Desenho e Arquitetura de software, sendo orientados pela professora Dra.Milene Serrano durante o seu desenvolvimento. O jogo será desenvolvido em java utilizando a biblioteca Jplay como motor gráfico do projeto.
<p align ="justify"> Além do desenvolvimento do jogo os alunos também aplicarão padrões de projeto durante o desenvolvimento do jogo.
<p align ="justify"> Como metodologia de desenvolvimento será usada uma junção de Scrum, Kanban e RUP.

# 2. O que diferencia esse projeto dos outros?
* Esse projeto é diferente de outros jogos do mesmo gênero por ser desenvolvido como um projeto de faculdade ambientado na faculdade onde estudam.
* Esse jogo será desenvolvido seguindo os parâmetros de desenvolvimento ensinados na matéria de Arquitetura e Desenvolvimento de Software da Faculdade Unb - Gama.
* O objetivo de desenvolvimento desse jogo não é lucrativo. Portanto será distribuído gratuitamente.

## 2.1 Principais Mecânicas de Gameplay
### 2.1.1 Exploração
<p align ="justify"> O jogador deve explorar o cenário para encontrar inimigos e itens para que possa abrir a saída do labirinto para a próxima fase.

### 2.1.2 Resolução de Puzzles
<p align ="justify"> O jogador encontrará puzzles durante as fases que bloquearão o movimento do jogador e devem ser resolvidos por meio de memorização e lógica simples.

### 2.1.3 Batalha em turnos
<p align ="justify"> O jogador enfrentará inimigos em um sistema de batalha por turnos e deverá usar seus conhecimentos referentes ao inimigo que enfrenta para que possa derrotá lo e progredir com o jogo.

# 3. História e Gameplay
## 3.1 História
<p align ="justify"> O jogo conta a história de um aluno recém ingressado na UnB- Fga e deve por meio de seus conhecimentos para sair do labirinto em que se encontra (Faculdade) enfrentando inimigos(Matérias do curso) e finalmente conseguir o tão sonhado Diploma.

## 3.2 Gameplay (Resumo)
<p align ="justify"> O gameplay será baseado na exploração do cenário que possui a forma de um labirinto e possuirá puzzles que impedirão o progresso do personagem caso o jogador não os resolva, o jogador também deverá enfrentar inimigos que tomarão a forma de matérias do curso por meio de batalhas em turno que abordarão conhecimentos referentes a matéria que o jogador está enfrentando.

## 3.3 Gameplay (Detalhado)
### 3.3.1 HUD:
<p align ="justify"> 1. Pontos de vida que o jogador possui no momento ficarão localizados no campo superior esquerdo da tela.
<p align ="justify"> 2. O tempo restante para terminar a fase (quando aplicável) será  localizado no campo superior direito da tela.
<p align ="justify"> 3. Os itens que o jogador possui serão localizados no campo superior esquerdo abaixo dos pontos de vida na tela.

### 3.3.2 Jogador:
<p align ="justify"> O avatar do jogador poderá se movimentar nos eixos horizontal, vertical e diagonal.

### 3.3.3 Colisão:
<p align ="justify"> O avatar do jogador colidirá com paredes e obstáculos localizados no mapa que impedirão seu movimento.

### 3.3.4 Controles:
<p align ="justify"> 1. As setas de movimento controlarão em que direção o personagem se movimenta nos eixos x e y.
<p align ="justify"> 2. A barra de espaço controla a interação do jogador com o cenário e com os menus de batalha.

### 3.3.5 Inimigos:
<p align ="justify"> 1. Cada inimigo terá um banco de perguntas diferentes, que aparecerão em uma ordem aleatória.
<p align ="justify"> 2. A cada resposta que o jogador responder corretamente, a vida do inimigo diminuirá.
<p align ="justify"> 3. Quando a vida do inimigo chegar a zero, a batalha se encerrará.
<p align ="justify"> 4. O jogador deve obedecer uma ordem específica para derrotar os inimigos.
<p align ="justify"> 5. Os inimigos se movimentarão randomicamente em uma área pre-determinada.

### 3.3.6 Cenario:
<p align ="justify"> Quando todos os inimigos forem derrotados a porta para a proxima fase será aberta, permitindo que o jogador avance para a próxima área.

# 4. Recursos Necessários
## 4.1 2D
### 4.1.1 Texturas
<p align ="justify"> A textura do ambiente será feita conforme o desenvolvimento do projeto, mas muito provavelmente serão texturas que representem o ambiente da FGA.

## 4.2 Som
### 4.2.1 Lista de Sons(Ambiente)
* Outside - Os sons ambientes serão selecionados de uma bibliotecas freeware e decididos conforme o projeto for amadurecendo.

### 4.2.2 Lista de Sons (Jogador)
* Lista de sons de movimento jogador - Os sons de movimentação do jogador serão selecionados de uma bibliotecas freeware e decididos conforme o projeto for amadurecendo.

# 5. Créditos
<p align ="justify"> Baseado no template criado por:

* Alec Markarian
* Benjamin Stanley
