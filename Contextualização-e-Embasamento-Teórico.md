| Data | Versão | Descrição | Autor |
|----|------|-------------------------------|-----------|
| 17/06/2018 | 0.1 | Criação do documento | Sannya Arvelos |
| 18/06/2018 | 0.2 | Atualização do documento | Sannya Arvelos |

# 1. Contextualização do Framework
<p align ="justify"> Segundo Zanini, um framework é composto por um conjunto de classes interligadas entre si que generalizam um modelo de domínio. Frameworks se diferenciam de bibliotecas de classes, as quais são compostas de classes isoladas, razoavelmente independentes entre si. Segundo Foote, um framework é definido da seguinte forma: Um framework orientado a objetos é um conjunto de classes que fornece uma fundação para soluções de problemas em um domínio particular. Soluções individuais são criadas estendendo classes existentes e combinando essas extensões com outras classes existentes.

<p align ="justify"> Um “Framework” é o projeto de um conjunto de objetos que colaboram entre si para execução de um conjunto de responsabilidades. Um framework reusa análise, projeto e código. Ele reusa análise porque descreve os tipos de objetos importantes e como um problema maior pode ser dividido em problemas menores. Ele reusa projeto porque contém algoritmos abstratos e descreve a interface que o programador deve implementar e as restrições a serem satisfeitas pela implementação. Ele reusa código porque torna mais fácil desenvolver uma biblioteca de componentes compatíveis e porque a implementação de novos componentes pode herdar grande parte de seu código das super-classes abstratas. Apesar de todos os tipos de reuso serem importantes, o reuso de análise e de projeto são os que mais compensam a longo prazo.[2]

# 2. Embasamento Teórico do Framework
<p align ="justify"> Segundo Maldonado et. al., existem dois tipos de frameworks: caixa branca e caixa preta. No framework caixa branca o reuso é provido por herança, ou seja, o usuário deve criar subclasses das classes abstratas contidas no framework para criar aplicações específicas. Para tal, ele deve entender detalhes de como o framework funciona para poder usá-lo. Já no framework caixa preta o reuso é por composição, ou seja, o usuário combina diversas classes concretas existentes no framework para obter a aplicação desejada. Assim, ele deve entender apenas a interface para poder usá-lo.

<p align ="justify"> Um aspecto variável de um domínio de aplicação é chamado de “ponto de especialização” (em inglês, “Hot spot”). Diferentes aplicações dentro de um mesmo domínio são distinguidas por um ou mais hot spots. Eles representam as partes do framework de aplicação que são específicas de sistemas individuais. Os hot-spots são projetados para serem genéricos – podem ser adaptados às necessidades da aplicação.

<p align ="justify"> “Pontos fixos” (em inglês, “Frozen-spots”) definem a arquitetura geral de um sistema de software – seus componentes básicos e os relacionamentos entre eles. Os frozenspots permanecem fixos em todas as instanciações do framework de aplicação.[2]

* Caixa branca - O reuso é obtido por herança de classes, ou seja, o usuário deve criar subclasses das classes definidas para criar aplicações específicas.
* Caixa preta - O reuso é alcançado através da composição, ou seja, o usuário cria classes do framework diretamente, buscando reutilizá-las.
* Caixa cinza - Um framework dito caixa cinza é uma combinação de caixa branco com caixa preta, onde o usuário reusa através de herança e composição.

# 3. Referências
> * [1] ZANINI, Michel. Framework de desenvolvimento de aplicações Java para Desktop. 2006. Disponível em: <https://projetos.inf.ufsc.br/arquivos_projetos/projeto_610/TCC.pdf>. Acessado em: 17 de Junho de 2018.
> * [2] MALDONADO, José; BRAGA, Rosana; GERMANO, Fernão & MASIERO, Paulo. Padrões e Frameworks de Software. Disponível em: <http://conteudo.icmc.usp.br/pessoas/rtvb/apostila.pdf>. Acessado em: 17 de Junho de 2018.
> * [3] FOOTE, B. Designing to Facilitate Change With Object-Oriented Frameworks. 1988. Disponível em: <http://www.laputan.org/dfc/discussion.html>. Acesso em: 17 de Junho de 2018.
