| Data | Versão | Descrição | Autor(es) |
|:----:|:------:|:---------:|:-----:|
|16/06/2018|1.0|Criação do documento|Iolane Andrade|
|16/06/2018|1.1|Contextualização e ferramentas|Iolane Andrade|
|16/06/2018|1.2|como usar|Iolane Andrade|
|17/06/2018|1.3| Como usar no código; Gerador de fases de coleta de itens |Iolane Andrade|


## Contextualizando 

<p align = "justify"> O produto foi desenvolvido em java, com a utilização da IDE Eclipse. o School Game Framework é voltado para a criação de jogos de estratégia de perguntas e respostas e coleta de itens. Este tutorial está baseado no uso da IDE Eclipse. </p>

FrozenSpots:

- [x] Scenario
- [x] Level State Machine
- [x] Game Object
- [x] Player

HotSpots 

- [x] Level
- [x] Questions
- [ ] ResultScene
- [ ] Password
- [ ] ScoreScreen

## Ferramentas

Ter instalado:

* Eclipse (versão utilizada: Oxygen)


## Como usar?

<p align = "justify">  Para a utilização do produto é necessário adicionar o <b>.jar </b> <i>School_Game_Framework-</i> em <i>Referenced Libraries</i>. Para isso siga

```Referenced Libraries > Build Path > Configure Build Path```

<img src="https://raw.githubusercontent.com/wiki/Desenho1-2018/School_Game_Framework-/imgs/t2.png">

Seguindo, selecione o botão  ```Add External JARs...``` , localize o arquivo e clique em ```Apply and Close```

<img src="https://raw.githubusercontent.com/wiki/Desenho1-2018/School_Game_Framework-/imgs/t3.png">

## Como usar no código

### Gerador de fases de coleta de itens

Modelada de acordo com um Template Method, o Gerador de fases de coleta de itens define o comportamento de uma fase de coleta de itens e capaz de inserir n-objetos na fase e suas posições. Segue o exemplo do uso do gerador de fases de coleta de itens:

<img src="https://raw.githubusercontent.com/wiki/Desenho1-2018/School_Game_Framework-/imgs/Uso-Level.png">

Na imagem abaixo temos a visão padrão de uma fase de coleta de itens com dois objetos:

<img src="https://raw.githubusercontent.com/wiki/Desenho1-2018/School_Game_Framework-/imgs/uso-Level-2.png">




