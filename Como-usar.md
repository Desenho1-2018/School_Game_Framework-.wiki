| Data | Versão | Descrição | Autor(es) |
|:----:|:------:|:---------:|:-----:|
|16/06/2018|1.0|Criação do documento|Iolane Andrade|
|16/06/2018|1.1|Contextualização e ferramentas|Iolane Andrade|
|16/06/2018|1.2|Como usar|Iolane Andrade|
|17/06/2018|1.3| Como usar no código; Gerador de fases de coleta de itens |Iolane Andrade|
|17/06/2018|1.4| Como usar no código; Class Password |Kleber Brito|
|18/06/2018|1.5| Como usar no código; Class Main Menu|Mateus Roriz, Rudmar Rodrigues |
|18/06/2018|1.5| Como usar no código; Class Enemy |Mateus Roriz, Rudmar Rodrigues |
|18/06/2018|1.5| Arrumando  Como usar no código | Taynara Carvalho |
|18/06/2018|1.6| Como usar no código: QuestionScreen | Lucas S. Souza |



## Contextualizando 

<p align = "justify"> O produto foi desenvolvido em java, com a utilização da IDE Eclipse. o School Game Framework é voltado para a criação de jogos de estratégia de perguntas e respostas e coleta de itens. Este tutorial está baseado no uso da IDE Eclipse. </p>

Implementados até o momento:

- [x] Alternative
- [x] Level State Machine
- [x] Scenario
- [x] GameObject
- [x] Enemy
- [x] GameOverMenu
- [x] MainMenu
- [x] Question
- [x] ResultScene
- [x] ScoreScreen


- [x] EnemyReacts
- [x] Level
- [x] Player
- [x] LevelCollect


## Pré Requisitos do Framework

* Java versão 8 ou superior
* Biblioteca JPlay 3.0
* Recomendação da IDE utilizada do projeto: Eclipse (versão utilizada: Oxygen)


## Como usar?

<p align = "justify">  Para a utilização do produto é necessário adicionar o <b>.jar </b> <i>School_Game_Framework-</i> em <i>Referenced Libraries</i>. Para isso siga

```Referenced Libraries > Build Path > Configure Build Path```

<img src="https://raw.githubusercontent.com/wiki/Desenho1-2018/School_Game_Framework-/imgs/t2.png">

Seguindo, selecione o botão  ```Add External JARs...``` , localize o arquivo e clique em ```Apply and Close```

<img src="https://raw.githubusercontent.com/wiki/Desenho1-2018/School_Game_Framework-/imgs/t3.png">

## Como usar no código

### Gerador de fases de coleta de itens

Modelada de acordo com um Template Method, o Gerador de fases de coleta de itens define o comportamento de uma fase de coleta de itens e capaz de inserir n-objetos na fase e suas posições. Segue o exemplo do uso do gerador de fases de coleta de itens:

<img src="https://i.imgur.com/Zvs5e0Q.png">

[Clique aqui para ampliar a imagem](https://i.imgur.com/Zvs5e0Q.png)

Na imagem abaixo temos a visão padrão de uma fase de coleta de itens com dois objetos:

<img src="https://raw.githubusercontent.com/wiki/Desenho1-2018/School_Game_Framework-/imgs/uso-Level-2.png">

### Class Password 
A classe password ela extends de Scenario, ou seja, caracterizando-se como uma das telas do game, mas contendo uma característica especial: ao final de cada nível do jogo, o jogador será redirecionado para a tela de Score e nessa tela será exibido a menção obtida naquela disciplina e a senha para a próxima fase (caso tenha obtido menção igual ou superior a MM). Essa senha recebida tem como aspecto principal se caracterizar como uma espécie de continue, ou seja, poder dar prosseguimento da fase ao qual o jogador parou, digitando a senha correspondente na tela de password presente no menu principal . Essa classe poderá ser customizável e consequentemente estendida, devido ao fato da senha poder ser personalizada de acordo com o gosto do desenvolvedor. Na imagem abaixo podemos ver o método private void goPassword().

![Password](https://github.com/kleberbritomoreira10/GCS---SCT/blob/master/foto%20(2).jpg)
[Clique aqui para visualizar em tamanho maior](https://imgur.com/a/dafACr7)

Esse método tem como intuito avaliar um password, e estabelecer a partir desse password a qual fase do jogo o jogador será redirecionado. Um possível exemplo de implementação é mostrado a seguir, em que o password é aquele exibido na tela de Score e em this.nextScenario é atribuído o cenário correspondente ao qual esse determinado password levará:

    private void goPassword() {	
      switch(password) {
        case("levell"):
          this.nextScenario = "Level1";
        break;
        case("introd"):
          this.nextScenario = "IntroductionScene";
        break;
        case("finish"):
          this.nextScenario = "FinishScene";
        case("libnew"):
          this.nextScenario = "LevelC1";
        break;
        default:
          this.nextScenario = "PasswordMenu";
      }
    }

### Class Main Menu 

A classe Main Menu herda da classe Scenario, por tanto ela se comporta como uma das telas do jogo, mas com a capacidade de permitir que um desenvolvedor personalize aspectos do menu sem muito esforço. Entre as possibilidades de customização o desenvolvedor pode customizar o titulo do jogo, como nome do jogo, e a cor e fonte que será usada para escrita e a sua localização na tela. Também é possível customizar a imagem de fundo usada, como é possível customizar o número e o comportamento das opções que aparecem no Menu Principal.
Abaixo um exemplo do código usado para se estanciar a classe:
![MainMenu](https://i.imgur.com/irRwc1s.png)
[Clique aqui para visualizar em tamanho maior](https://i.imgur.com/irRwc1s.png)

### Class Enemy

A classe Enemy é uma extensão de GameObject onde pode-se definir as características de um personagem não jogável ao jogo, enemyType, damage, lifePoints, speed e reactionType, cada uma delas pode influenciar positivamente ou negativamente um jogador, por suas funções variadas e dinamicidade, foi escolhido o padrão Strategy a ser aplicado para esta classe, onde a classe Enemy carrega todas as informações necessáias para um inimigo, a classe EnemyReacts define as reações possíveis para uma interação do personagem não jogável com o personagem do jogador e a partir desta, é possível criar vários tipos de inimigos a medida que for necessário.
Para criarmos um inimigo utilizamos dos seguintes comandos:
![Enemy](https://i.imgur.com/DKffCjL.png)
[Clique aqui para visualizar em tamanho maior](https://i.imgur.com/DKffCjL.png)

E após criado, os personagens não jogáveis aparecem no jogo da seguinte forma
![Enemy](https://i.imgur.com/d5tPwhr.png)
[Clique aqui para visualizar em tamanho maior](https://i.imgur.com/d5tPwhr.png)

### Classe LevelQuestion

A classe LevelQuestion é responsável pelo tipo de fase questão. A fase questão possui o desafio de perguntar 3 questões
de múltipla escolha. Logo tal classe necessita das classes: Question, Alternative, ResultScreen, ScoreScreen, Score.

![Imgur](https://i.imgur.com/XPRve2B.png)

**Classe LevelQuestion**

A classe LevelQuestion é uma extensão de Level. Possui um array list para receber 3 questões.

**Classe Question**

A classe Question é uma classe que possui uma string responsável pelo Enunciado(statment) da questão e um array list para 4 alternativas.

**Classe Alternative**

A classe Alternative é uma classe que possui uma string como alternativa e um booleano para a definição se aquela é a alternativa verdadeira ou falsa.

**Classe ResultScreen**

![Imgur](https://i.imgur.com/Z5dTObY.png)

A classe ResultScreen também é uma extensão de level. Possui strings de resultado para serem printadas ao usuário após a resposta de uma questão na QuestionLevel. Por ser constante dentro do código e mudar, somente, os seus textos (texto de acerto ou texto de errado) é um singleton.

**Classe ScoreScreen**

![Imgur](https://i.imgur.com/cC7OUZN.png)

A classe ScoreScreen é uma outra extensão de level. Possui um objeto do tipo Score que pode ir de 0 a 3 (4 níveis de scores) e que seus textos (ou significados) devem ser setados pelos usuários.

**Classe Score**

A classe Score é responsável pelo array list de scores.


### Exemplo de código (comentado) de LevelQuestion

```java

	public static void main(String[] args) {

		//Instanciando a tela onde o jogo vai rodar
		GameWindow gameWindow = new GameWindow(800, 600);
		
		//Instanciando a maquina de estados resposavel por controlar o fluxo das telas
		LevelStateMachine levelStateMachine = new LevelStateMachine();
		
		
		//Instanciando a tela responsavel por mostrar as questoes
		LevelQuestion questionScreen = new LevelQuestion(gameWindow, "QuestionTeste");
		questionScreen.setBackground("src//img//lousa.jpeg"); //Adicionando background a tela de questoes
		questionScreen.setArrowImage("src//img//arrow_button.png"); //Adicionando a seta de selecao das alternativas 
		
		//Instanciando a questao 1
		Question teste1 = new Question("Esta eh a questao 1");
		
		
		//Toda questao possui, necessariamente, 4 alternativas
		//Instanciando alternativas
		Alternative testeA1 = new Alternative(1,"Texto alternativa a1",true);
		Alternative testeB1 = new Alternative(2,"Texto alternativa b1",false);
		Alternative testeC1 = new Alternative(3,"Texto alternativa c1",false);
		Alternative testeD1 = new Alternative(4,"Texto alternativa d1",false);

		//Adicionando as alternativas no arraylist presente em questoes
		teste1.addAlternative(testeA1);
		teste1.addAlternative(testeB1);
		teste1.addAlternative(testeC1);
		teste1.addAlternative(testeD1);

		//Toda tela de questao necessita, necessariamente, de 3 questoes
		//Abaixo desta linha de codigo estao as outras 2 questoes
		//O processo se repete para as proximas 2 questoes
		Question teste2 = new Question("Esta eh a questao 2");
		
		Alternative testeA2 = new Alternative(1,"Texto alternativa a2",false);
		Alternative testeB2 = new Alternative(2,"Texto alternativa b2",false);
		Alternative testeC2 = new Alternative(3,"Texto alternativa c2",true);
		Alternative testeD2 = new Alternative(4,"Texto alternativa d2",false);


		teste2.addAlternative(testeA2);
		teste2.addAlternative(testeB2);
		teste2.addAlternative(testeC2);
		teste2.addAlternative(testeD2);
		
		Question teste3 = new Question("Esta eh a questao 3");
		
		Alternative testeA3 = new Alternative(1,"Texto alternativa a3",false);
		Alternative testeB3 = new Alternative(2,"Texto alternativa b3",false);
		Alternative testeC3 = new Alternative(3,"Texto alternativa c3",false);
		Alternative testeD3 = new Alternative(4,"Texto alternativa c4",true);


		teste3.addAlternative(testeA3);
		teste3.addAlternative(testeB3);
		teste3.addAlternative(testeC3);
		teste3.addAlternative(testeD3);
		
		
		//Apos as questoes criadas e preenchidas pelas alternativas
		//Elas sao adicionadas a tela de questoes
		questionScreen.addQuestion(teste1);
		questionScreen.addQuestion(teste2);
		questionScreen.addQuestion(teste3);
		
		
		//Instanciando o singleton resposavel por printar o resultado
		ResultScene result = ResultScene.getResultInstance(gameWindow, false);
		result.setBackground("src//img//lousa.jpeg"); //Adicionando background em result screen
		
		//Instanciando o singleton responsavel por printar o score (apos aparecerem as 3 questoes)
		ScoreScreen score = ScoreScreen.getScoreScreenInstance(gameWindow);
		score.setBackground("src//img//lousa.jpeg");//Setando o background da score screen
		
		//A tela de score necessita de ser preenchida por 4 niveis de pontuacao
		//Abaixo se preenche o array list com os 4 niveis de pontuacao
		Score testScore = new Score();
		testScore.addScoreType("Nota == Nivel 0");
		testScore.addScoreType("Nota == Nivel 1");
		testScore.addScoreType("Nota == Nivel 2");
		testScore.addScoreType("Nota == Nivel 3");
		
		
		//Adiciona-se o array de score dentro da score screen
		ScoreScreen.addScore(testScore);
		
		//A tela de resultado necessita saber qual e a tela de questoes pra qual ela volta
		//E apos passar pelas 3 questoes da tela de questoes ela precisa saber pra qual tela de score deve ir
		//Logo isso deve ser setado, por exemplo:
		ResultScene.setQuestionScenario("QuestionTeste");
		ResultScene.setScoreScenario("ScoreScreen");
		
		//Como opcional o usuario pode alterar os textos de resposta certa ou errada
		//da result scene
		ResultScene.setCorrectAnswerMessage("Texto de acerto 'VOCE ACERTOU!'");
		ResultScene.setWrongMessage("Texto de Errro 'VOCE ERROU!'");
		
		
		//Apos a instanciacao de todas as telas criadas elas sao adicionanadas
		//levelstatemachine onde passarao pelo fluxo
		//questao1 -> resultado1 -> questao2 -> resultado2 -> questao3 -> resultado3 -> pontuacao final
		levelStateMachine.addScenario(questionScreen);
		levelStateMachine.addScenario(result);
		levelStateMachine.addScenario(score);
		
		//Inicia-se o jogo da tela de questoes com a questao 1
		levelStateMachine.run("QuestionTeste");
		
	}

```
Este exemplo de código funcional pode ser encontrado no seguinte [repositório](https://github.com/Desenho1-2018/LevelQuestion_Example)

Como visto no exemplo acima praticamente todas as telas possuem textos onde o **Usuário Desenvolvedor** instancia somente os objetos e seus significados. Logo as classes são consumidas, somente, sendo todos **Frozen Spots**