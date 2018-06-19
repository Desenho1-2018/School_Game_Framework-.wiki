| Data | Versão | Descrição | Autor |
|----|------|-------------------------------|-----------|
| 03/04/2018 | 0.1 | Abertura do documento | Stéfane Souza |
| 03/04/2018 | 0.2 | Introdução, Representação da Arquitetura, Restrições e Metas Arquiteturais e Visão Lógica | Stéfane Souza |
| 20/05/2018 | 0.3 | Introdução, finalidade e Diagrama de classe  | Taynara Carvalho |
| 20/05/2018 | 0.4 | Frozen e Hot Spots | Stéfane Souza |
| 18/06/2018 | 0.5 | Estilo Arquitetural | Mateus Roriz, Kleber Brito |
| 18/06/2018 | 0.6 | Atualização Frozen e Hot Spots | Rudmar Rodrigues |
| 18/06/2018 | 0.7 | Atualização Frozen e Hot Spots | Lucas S. Souza |

## 1. Introdução
### 1.1 Finalidade
<p align ="justify"> A finalidade deste documento é apresentar a arquitetura escolhida para a construção do framework do jogo FGA - The Endless Game  Serão expostas as visões arquiteturais utilizadas (frozenspot e hotspots), tendo como objetivo deixar de forma explícita as decisões estabelecidas.

### 1.2 Escopo
<p align ="justify"> FGA - The Endless Game é um jogo de estratégia 2D direcionado para o público-alvo que são os alunos da Universidade de Brasília do Campus Game, especialmente alunos de Engenharia de Software. Este documento foi construído sobre a visão arquitetural para um framework, onde partes do jogo poderão ser utilizada por terceiros, para construir fases de Questões e Coleta personalizáveis e de acordo com a necessidade do utlizador.

## 2. Representação da Arquitetura
### Spots
### 2.1 Frozen Spots

* Alternative: Responsável pelas alternativas utilizadas como respostas as perguntas no jogo.
* Level State Machine: Máquina de estado responsável por controlar as telas do jogo.
* Scenario: Responsável por criar as cenas das fases, controle do personagem e desenhar objetos na tela.
* GameObject: Responsável por montar a base de criação do jogo.
* Enemy: Define as características dos inimigos.
* GameOverMenu: Tela de finalização do jogo.
* MainMenu: Tela de inicialização do jogo.
* Question: Criação das questões a serem respondidas durante o jogo.
* ResultScene: Tela que informa se o jogador acertou ou errou a questão.
* Score: Pontuação de 0 a 3 (quatro níveis de pontuação) que são requeridas por ScoreScreen.
* ScoreScreen: Tela que informa ao jogador sua pontuação após o fluxo de questões.
* Player: Responsável pela criação completa do personagem principal do jogo (movimentação na tela, rapidez do movimento, controle no teclado,...). FrozenSpot pois seu comportamento não é alterado

### 2.2 Hot Spots
* EnemyReacts: Classe responsável por atribuir ao inimigo tipos de reações a colisão com o player.
* Level: Responsável por criar a base de uma fase do jogo.


## 3. Visão Lógica
<p align ="justify"> FGA - The Endless Game será desenvolvido em Java com a utilização da biblioteca JPlay.

### 3.1 Diagrama de Classe

#### Versão 1

![diagrama](https://raw.githubusercontent.com/wiki/Desenho1-2018/School_Game_Framework-/img/diagramadeclasse2.jpg) 

<p align="middle">Figura 1: Diagrama de classes com frozenSpots e hotSpots</p>

[Clique aqui para visualizar a imagem maior](https://raw.githubusercontent.com/wiki/Desenho1-2018/FGA-The-Endless-Game/img/diagramadeclasse2.jpg) 

### 4. Estilo Arquitetural
O estilo arquitetural escolhido para o desenvolvimento do framework foi o Stand-Alone, por projetar uma solução Autossuficiente, da qual não depende de terceiros (servidores especializados) e ser essencialmente um dos estilos arquiteturais mais simples para se desenvolver, tornando assim o framework mais acessível. Não dependendo assim de soluções distribuídas, com comunicações entre clientes e servidores, P2P ou outro. Por outro lado, esse simplicidade limita a arquitetura que dificulta a produção de jogos que podem se comunicar com terceiros. 
