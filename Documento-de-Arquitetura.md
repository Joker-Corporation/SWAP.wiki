# Introdução 

## Finalidade
	
Este documento oferece uma visão geral arquitetural abrangente do sistema, usando diversas visões arquiteturais para representar diferentes aspectos do sistema. O objetivo deste documento é capturar e comunicar as decisões arquiteturais significativas que foram tomadas em relação ao sistema. O documento irá adotar uma estrutura baseada na visão “4+1” de modelo de arquitetura, conforme (Kruchten, 1994).

![](http://tassinfo.com.br/wp-content/uploads/2016/04/modelo_4_1.png)

                             Visões 4+1 da arquitetura de software (Kruchten, 1994)
## Escopo
	
O SWAP será um Website, responsável pelo compartilhamento de publicações e serviços oferecidos pelas clínicas próximos em relação ao contexto aplicado, com o objetivo de facilitar as buscas e melhorar a vida do usuário. O documento apresentará toda a parte arquitetural para a implementação SWAP, a fim de tornar claras as características arquiteturais do projeto.

## Definições, Acrônimos e Abreviações

SWAP = Sistema Web de Aconselhamento de Psicológico
MVC = Model, View e Controller

## Requisitos e Restrições da Arquitetura

A arquitetura adotada para esse projeto possui algumas características:
* HTML5
* CSS3
* Padrão MVC
* Java 11
* Modularidade: o código deve ter baixo acoplamento e alta modularidade
* Manutenibilidade: o código deve ser reutilizável

## Visão de Caso de Uso

Uma descrição da visualização de casos de uso da arquitetura de software. A visualização das histórias de usuários é uma entrada importante para a seleção do conjunto de cenários e que são o foco de uma iteração. Ela descreve o conjunto de cenários e/ou os casos de uso que representam alguma funcionalidade central e significativa. Também descreve o conjunto de cenários que possuem cobertura arquitetural substancial (que exercita vários elementos de arquitetura) ou que enfatizam ou ilustram um determinado ponto complicado da arquitetura.

Os cenários do SWAp são:

- Manter Usuário

- Manter Clínica

- Manter Funcionário

- Manter Publicação

- Adicionar Patrocinador

- Manter consulta

- Avaliar site


# Visão Geral

Este documento descreve os limites da arquitetura do sistema Arcoplan Virtual, que será uma aplicação voltada para auxiliar as necessidades da empresa Arcoplan.

#### Este documento está organizado em seções, que estão dispostas da seguinte maneira (Ocultando-se a presente seção):

**Representação da arquitetura** - Esta seção apresenta o modelo de arquitetura padrão que será seguido para o desenvolvimento do sistema.

**Metas e Restrições de Arquitetura** - Esta seção apresenta os requisitos não funcionais do software que irão impactar os objetivos da arquitetura do projeto.

**Visão dos casos de uso** - Esta seção apresenta o diagrama de caso de uso do projeto de forma simplificada, para entender mais sobre cada caso de uso se tem a necessidade de selecionar o caso de uso que o leitor será redirecionado.

**Visão lógica** - Esta seção apresenta como será trabalhado a arquitetura da aplicação bem como a divisão dos pacotes.

## Representação da Arquitetura

O sistema será desenvolvido de acordo com as camadas básicas para o desenvolvimento de aplicações web em java, seguindo o **Padrão MVC** - **Model**, **View** e **Controller**, onde pode ser modelada e implementada da seguinte forma.

* **View** - Representa a camada mais próxima do cliente que roda através dos browsers, em paginas HTML, JavaScript e CSS. É através dela que o usuário poderá fazer as requisições no sistema. 

* **Model** - Representa a camada de negócios da aplicação, nesta camada ficam as classes de negócios e as DAOs, que é um padrão para persistência de dados que permite que ocorra a separação das regras de negócio com as regras de acesso ao banco de dados esse relacionamento será melhor apresentado na camada de dados. 

* **Controller** - Representa a camada onde será executado todos os cálculos e operações lógicas e onde tambem se encontra as servlets e as JSPs . 

A imagem a seguir apresenta como cada camada se comunica.

![Arquitetura MVC](http://i.imgur.com/bobxReu.png)

# Visão lógica

Nesta seção estão representados os subsistemas e pacotes que constituem o modelo de
design do Arcoplan Virtual, e também, sua decomposição em termos de camadas e hierarquia
de pacotes.

## Visão Geral

![](http://imgur.com/1xJO8BN.png)

A Figura acima ilustra o modelo de design arquitetural da aplicação SWAP. A estruturação dos pacotes se dá a partir do padrão MVC (Model-View-Controller), já apresentado nas seções anteriores, sendo View, Controller e Model pacotes de nível superior, dispostos hierarquicamente, que servem como “pilares” arquiteturais. 
O funcionamento da aplicação se dará da seguinte forma: O cliente irá interagir com a camada View, que por sua vez enviará uma requisição por meio do navegador(Browser) para uma Controller especifica que manipulará dados (advindos da Base de dados) de um objeto da camada Model, processando-os e retornando para a View o resultado da operação requisitada pelo cliente.

## Pacotes de Design Significativos do Ponto de Vista da Arquitetura

![](http://imgur.com/wK93PoB.png)

Nesta seção são descritos os sub-pacotes e classes que compõem os pacotes de nível superior ilutrados na Figura{id_figura} acima.

### View
A View é composta por três sub-pacotes: JSP, CSS e JavaScript.

O sub-pacote JSP(JavaServer Pages) é responsável por manter as páginas web baseadas em HTML e XML, separando estes documentos do código Java.

No sub-pacote CSS(Cascading Style Sheets) estão dispostos os arquivos responsáveis por definir a apresentação da páginas web presentes no JSP, funcionando como uma folha de estilo.


Já no JavaScript estão dispotos os scripts que são executados do lado do cliente(client-side) pelos navegadores web e que alterão o conteúdo do documento exibido dinamicamente. 

### Controller
A Controller é composta por: Servelet.

No sub-pacote Servelet estão os arquivos responsáveis por estender as funcionalidades de um servidor. Os arquivos Servelet recebem as requisições do cliente e os redirecionam para uma classe Controller, que por sua vez processa as informações e as repassa novamente ao cliente por meio da View.

### Model
A Controller é composta por: DAO e classes de Modelo

O sub-pacote DAO( Data Access Object) contém os arquivos que irão realizar todas as funcionalidades de banco de dados, tais como obter as conexões, mapear objetos Java para tipos de dados SQL ou executar comandos SQL. Os arquivos da DAO se comunicam com as classe Model persistindo seu estado na Base de dados.