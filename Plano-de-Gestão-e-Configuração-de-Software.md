| Data | Versão | Descrição | Autor(es) |
|:----:|:------:|:---------:|:-----:|
|04/04/2018|1.0|Criação do documento|Kleber Brito|
## Objetivo
Esclarecer aspectos referentes a gestão de configuração de software do projeto: fatores como tecnologias, ferramentas, politicas de branches, política de commits e política de aprovação. 
## Ferramentas
### Git e GitHub
Será utilizado o Git como ferramenta de versionamento do código e o GitHub como repositório para hospedagem do mesmo.
### Java e JPlay
O projeto utilizará a linguagem de programação Java, versão 9.0 e a biblioteca JPlay, que é uma biblioteca gráfica que tem como intuito auxiliar a criação de jogos em 2D.
### Eclipse
IDE (Ambiente de Desenvolvimento Integrado) utilizada para desenvolvimento do código em java
## Política de Commits
Adota-se para este projeto padrões para o comentário e execução dos commits. O idioma padrão para efetuar commits neste repositório é o português. As mensagens devem ser sucintas e expressarem de forma clara e objetiva a ação do commit.
Como exemplo, considere o trabalho da construção de uma tela inicial da aplicação. O commit deverá ser efetuado como segue:

`git commit -m "Criando a tela inicial "`

Alerte-se ainda para os seguintes aspectos:
* O commit deve iniciar com letras maiúsculas.
* O commit deve iniciar com verbo no gerúndio.

Caso o trabalho tenha sido realizado por mais de um autor. O commit deverá possuir a assinatura das pessoas envolvidas. Nestes casos deve-se utilizar a flag --author ou a opção signed-off-by, de maneira que o trabalho de todos desenvolvedores possa ser refletido por sua contribuição. Como exemplo, nas instruções a seguir:

`git commit --author`

`git commit -s`

## Política de Branches
O repositório possui uma branch master, que possui objetivo de manter a versão estável do projeto. Possui também uma branch para desenvolvimento chamada devel, cujo objetivo é manter-se atualizada. Desta forma nenhum commit deve ser efetuado diretamente nestas branches. As alterações devem ser criadas inicialmente em branchs de funcionalidades ou de configuração e correção, toda branch de nova funcionalidade deve ser criada a partir da branch Master.

## Padrão para criação de branches
Para o desenvolvimento de uma user story, uma nova branch deve ser criada a partir da Master, levando-se em consideração a seguinte nomenclatura: US[ID definido no product backlog]_Nome da user story.
## Padrão para Correção e configuração
Em se tratando de correção de algum tipo de defeito ou configuração de algo novo, deve-se seguir a nomenclatura: FIX_[Nome Da Correção Ou Configuracao]
## Padrão para Issue
Issues também podem ser criadas para tarefas que não estejam inclusas nas histórias de usuário. Caso uma issue não esteja implícita em uma história e sua complexidade justifique a criação de uma nova branch, esta deve ser criada obedecendo a convenção cammel case com o prefixo ISSUE seguida de seu número. Como exemplo, suponha uma issue cujo objetivo seja corrigir a conexão com o banco de dados e seu número seja 8, uma branch para tratar esta issue teria um nome como: ISSUE_08_FixConnectionWithDatabase.
## Política de aprovação
Para cada US realizada deve-se dá um pull com a devel para dessa forma tentar a integração, mesclando assim a nova funcionalidade com as já existentes da melhor maneira possível, resolvendo se houver todos os conflitos. Após executado perfeitamente essa etapa, deve-se abrir um pull request(PR) para a Master, que deverá ser revisado e aceito por uma pessoa que não mexeu com o código da user story em questão. Tais políticas de branches pode ser observado na imagem a seguir.

![Branches](https://github.com/kleberbritomoreira10/GCS---SCT/blob/master/foto%20(1).jpg)

## Referências Bibliográficas
> PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.