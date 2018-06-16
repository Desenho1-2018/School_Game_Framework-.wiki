| Data | Versão | Descrição | Autor |
|----|------|-------------------------------|-----------|
| 13/05/2018 | 0.1 | Criação do documento | Sannya Arvelos |

# 1. Introdução
<p align ="justify"> Os padrões GRASP abrangem uma série de princípios, para a construção de bons softwares, baseados em conceitos de Orientação a Objetos. O GRASP foi criado com o intuito de tornar o código  mais flexível, facilitando a manutenção e a extensibilidade.

<p align ="justify"> O catálogo de princípios GRASP (General Responsibility Assignment Software Principles), parte de análises que procuram definir quais as obrigações dos diferentes tipos de objetos em uma aplicação, estes padrões disponibilizam uma série de recomendações que procuram favorecer a obtenção de sistemas melhor estruturados.

<p align ="justify"> Os padrões GRASP procuram fornecer diretrizes para a construção de aplicações bem estruturadas e que possam ser facilmente adaptáveis diante da necessidade de mudanças. A consequência direta das recomendações propostas por tais padrões é um código melhor organizado, de fácil manutenção e ainda, capaz de ser compreendido por diferentes  desenvolvedores sem grandes dificuldades.

# 2. Criador
<p align ="justify"> O padrão Criador determina qual classe deve ser responsável pela criação de objetos, atribuindo a responsabilidade de criação a classes que realmente fazem sentido ter essa atribuição. Desse modo seu código fica mais fácil de manter e de testar.

<p align ="justify"> A aplicação desse padrão pode diminuir de forma significamente as linhas de código, deixando o código mais limpo e melhor organizado.Um exemplo seria A classe NPc que assume a função de criar diferentes monstros, a classe Wall que como tem as informações para criar uma parede fica responsavel por sua criação. 
<p align ="justify"> Tal padrão é usado constantemente no código com o intuito de aumentar a transparência e entendimento do projeto.


# 3. Alta Coesão
<p align ="justify"> Coesão alta, assim como Baixo Acoplamento, são  princípios que devem ser considerados no projeto de objetos, pois, a má coesão traz acoplamento ruim e vice-versa. Classe com coesão alta tem um número relativamente pequeno de métodos, com funcionalidades relacionadas, e não executa muito trabalho, isso garante que cada classe execute apenas tarefas que estejam diretamente relacionadas.

<p align ="justify"> A coesão alta garante maior clareza e facilidade de compreensão no projeto, bem como, classe altamente coesa pode ser usada para uma finalidade bastante específica e o favorecimento do acoplamento fraco. 

<p align ="justify"> Tal padrão é usado constantemente no código com o intuito de aumentar a transparência e entendimento do projeto. Como por exemplo a classe Introduction, por ser uma classe altamente coesa pode ser usada para uma finalidade bastante específica que seria a introdução do jogo.


# 4. Baixo Acoplamento
<p align ="justify"> Baixo Acoplamento gera maior independência entre as classes, como consequência ela reduz impacto de mudanças no sistema e favorece reuso de classes.

<p align ="justify"> O Baixo Acoplamento consiste em reduzir o acoplamento em pontos de evolução ou de alta instabilidade do sistema. como por exemplo a classe wall que so depende da classe  gameObject.

<p align ="justify"> O Baixo Acoplamento tem vantagem em seu uso tal que as classes são pouco afetadas por mudanças em outras  partes, assim como, as classes são simples de entender isoladamente, permitindo sua reutilização.

<p align ="justify"> Tal padrão é usado constantemente no código com o intuito de aumentar a transparência e entendimento do projeto. Como por exemplo, é visto na classe  GameObject, por desacoplar e modularizar suas subclasses.


# 5. Controlador
<p align ="justify"> A Controladora determina quais objetos são responsáveis por tratar eventos gerados na camada de interface com o usuário, além de delegar responsabilidades a outras classes e coordenar a interação dos principais objetos. Ela funciona como uma fachada para interação com o sistema e determina quais operações o sistema é capaz de realizar e também determina quais mensagens são enviadas ao usuário. 

<p align ="justify"> Por se tratar de uma jogo, nosso sistema tem demasiada interface gráfica, sendo assim tendo muitas classes Controladoras que foram difundidas por entre o código, para controlar o fluxo de dados e nas execuções de atividades realizadas por outras classes.A classe scenario tem como finalidade administrar se o ususario vai realizar uma pergunta, vai fazer reintegração , ou vai para o main menu. 

<p align ="justify"> Tal padrão é usado constantemente no código com o intuito de aumentar a transparência e entendimento do projeto. Como por exemplo, na classe Scenario por delegar um novo elemento de interface com usuário.


# 6. Polimorfismo
<p align ="justify"> As responsabilidade deste padrão, devem ser atribuídas a abstrações e não a objetos concretos, permitindo que eles possam variar conforme a necessidade. O Polimorfismo é um princípios de  Orientação a Objetos, onde as hierarquia são capazes de chamar métodos parecidos mas que executam ações diferentes.

<p align ="justify"> O Polimorfismo foi amplamente utilizado no código com o intuito de aumentar a transparência e entendimento do projeto. Foi usado em quase todo as classes do projeto.Como por exemplo a classe Scenario pois ela  trabalha com tres tipos de objetos diferentes Question , Reintegração ou Main Menu.

# 7. Especialista
<p align ="justify"> O Especialista tem o princípio de determinar quando devemos delegar  a responsabilidade para um outro objeto que seja especialista naquele domínio. NPC que tem a função de criar varios objetos . 

<p align ="justify"> O Especialista mantém o encapsulamento o que favorece o baixo acoplamento. O comportamento fica distribuído entre as classes que têm a informação necessária, isso favorece a alta coesão. Tal padrão é usado constantemente no código com o intuito de aumentar a transparência e entendimento do projeto.

# 8. Referências Bibliográficas
> * SILVA, Ramon F. Disponível em: <http://ramonsilva.net/boas-praticas/grasp/principios-grasp-controller/>. Acessado em 13 de Maio de 2018.
> * SILVA, Ramon F. Disponível em: <http://ramonsilva.net/boas-praticas/grasp/creator-padroes-grasp/>. Acessado em 13 de Maio de 2018.
> * SILVA, Ramon F. Disponível em: <http://ramonsilva.net/boas-praticas/grasp/principios-grasp/>. Acessado em 13 de Maio de 2018.
> * NAKAGAWA, Elisa Yumi. Disponível em: <https://edisciplinas.usp.br/pluginfile.php/2186358/mod_resource/content/1/Aula09_GRASP.pdf>. Acessado em 13 de Maio de 2018.
