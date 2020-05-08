# Sistema Web de Aconselhamento Psicológico

# Introdução

## Finalidade
Este documento tem como objetivo fornecer uma visão geral do sistema SWAP, abrangendo coleta, análise e definição das necessidades e recursos necessários aos envolvidos e usuários finais. As informações contidas neste documento visam estabelecer subsídios para a modelagem do sistema, incluindo desde a descrição do problema ao requisitos do sistema. Os detalhes de como o SWAP  satisfará essas necessidades são descritos na visão geral do produto e em outros requisitos do produto.

## Escopo
Este documento fornecerá uma visão do SWAP, sistema este que será concebido para auxiliar a amostragem dos produtos da empresa SWAP, que atua no ramo de móveis planejados na região do Distrito Federal e entorno.

# Visão Geral
Este documento está organizado em seções, que estão dispostas da seguinte maneira (Ocultando-se a presente seção):

**Posicionamento** – Esta seção fornece informações acerca das oportunidades de negócios, problema da organização e da sentença de posição do produto.

**Descrição dos Envolvidos e dos Usuários** – Esta seção apresenta uma panorama dos usuários e envolvidos no projeto e do ambiente no qual estes estão inseridos. Além de explicitar quais são suas principais necessidades.

**Visão Geral do Produto** - Esta seção apresenta a perspectiva do produto e também suposições e dependências do mesmo.

**Recursos do Produto** - Nesta seção estão listados os recursos de mais alto nível do produto juntamente com uma breve descrição dos mesmos.

**Restrições** - Esta seção apresenta as restrições de design, restrições externas e as dependências do sistema.

**Outros Requisitos do Produto** - Nesta seção estarão referenciados os artefatos que documentam os demais requisitos do produto.

**Requisitos de Documentação** - Nesta seção será disponibilizado um link para a ajuda On-line do ArcoplanVirtual.

# Posicionamento

## Oportunidade de Negócios

A crescente demanda por móveis planejados tem afetado no fortalecimento do mercado desse seguimento e influenciado no surgimento de cada vez mais estabelecimentos com o intuito de suprir essa demanda. Esse aumento de organizações leva a uma maior concorrência fazendo com que cada empresa tenha que procurar uma forma para se destacar.
Nesse contexto, o Arcoplan Virtual tem como proposta apresentar a Arcoplan e seus produtos através de uma interface amigável e interativa capaz de induzir o cliente à compra de um produto de um produto da empresa.

## Descrição do problema

**O problema de:** ansiedade e depressão.

**Afeta:** pessoas abalada mentalmente.

**No qual impacta:** em crises de ansiedade e depressão.

**Uma boa solução seria:** oferecer comodidade para poder  escolher novas rotinas que se adequam ao seu dia a dia, para manter o corpo e mente bem equilibrados.

## Sentença de Posição do Produto

**Para:** o público em geral.

**Que:** tem problemas a longo prazo, como ansiedade, depressão, dificuldades financeiras, convivência estressante com familiares ou no trabalho.

**O SWAP - Sistema de Aconselhamento Psiquiátrico :** uma aplicação web.

**que:** traz posts com dicas, novas rotinas e oferece ajuda especialista, através do nosso Website.

# Descrições dos Envolvidos e Usuários

## Resumo dos Envolvidos

* **Primeiro envolvido**

   **Nome:** Administrador do Sistema.

   **Descrição:** Fornecedor da aplicação Web para solucionar problema com alcance público.

   **Responsabilidades:** 
  
   * Assegurar que o sistema poderá ser mantido.
   * Monitorar o andamento do projeto.
   * Determinar os funcionalidades do sistema.

* **Segundo envolvido**

   **Nome:** Clínica Psiquiátrica

   **Descrição:** Cliente do SWAP, interessado em prover suas consultas.

   **Responsabilidades:** 

   * Guardar informações médicas e pessoais do paciente.
   * permitir acesso para algum profissional da saúde.
   * Manter diagnósticos sempre atualizados.

* **Terceiro envolvido**

   **Nome:** Psiquiatra Especialista.

   **Descrição:** Psiquiatra da Clínica parceira do SWAP.

   **Responsabilidades:** 

   * Disponibilizar post de auto ajuda.
   * Responder formulários de usuários.

* **Quarto envolvido**

   **Nome:** Usuário Cliente

   **Descrição:** Usuário que em optou em adquirir auto ajuda de um especialista.

   **Responsabilidades:** 

   * Acessar as publicações.

* **Quinto envolvido**

   **Nome:** Usuário Final

   **Descrição:** Cliente que terá acesso às publicações do SWAP.

   **Responsabilidades:** 

   * Acessar as publicações.

## Resumo dos Usuários

**Nome:** Cliente Cliente

**Descrição:** Usuário que em optou em adquirir auto ajuda de um especialista.

**Responsabilidades:** 

  * Acessar as publicações.

"**Envolvido:** Dono: por receber o pedido de uma visita do cliente."

**Nome:** Cliente Final

**Descrição:** Cliente que terá acesso às publicações do SWAP.

**Responsabilidades:** 

  * Acessar as publicações.

"**Envolvido:** Dono: por receber o pedido de uma visita do cliente."

## Perfis dos Envolvidos

* **Administrador do Sistema**

   **Representante:** Administrador.

   **Descrição:** Pessoa física ao qual possui domínio gerencial e financeiro sobre as aquisições da SWAP.

   **Tipo:** Especialista no contexto do negócio.

   **Responsabilidades:**

   * Manter o sistema atualizado, com imagens dos projetos já realizados e montados nos ambientes dos clientes.
   * Responder solicitações de visitas aos clientes.
   * Apresentar possíveis mudanças no contexto do negócio.

   **Envolvimento:** Alto

* **Desenvolvedores**

   **Representante:** Caio Villar, Carlos Vinicius, Israel Almeida, João Victor Bueno e João Vitor Oliveira.

   **Descrição:** Equipe de desenvolvimento, gestão e implantação da aplicação.

   **Responsabilidades:** Responsáveis por desenvolver e dar manutenção à aplicação.

   * Analisar problema
   * Coletar requisitos
   * Gerenciar o projeto
   * Controlar mudanças no projeto
   * Modelar solução
   * Desenvolver solução 
   * Testar solução

   **Envolvimento:** Alto

## Perfis dos Usuários

* **Cliente**

   **Descrição:** Cliente Interessado na aquisição dos serviços de projeto/montagem de um movél planejamento e serviços de manutenção dos moveis que foram desenvolvidos pela SWAP.

   **Tipo:** Interessado nas publicações e ofertas de consulta que o site oferece.

   **Responsabilidades:** Responsáveis por desenvolver e dar manutenção à aplicação.

   * Solicitar uma visita técnica, para equipe da arcoplan possuir insumos para planejar o móvel.
   * Solicitar uma visita de manutenção, para que a equipe da arcoplan possa realizar a manutenção em um movél desenvolvido pela empresa. 
   * Consultar catálogo de projetos já realizados pela Arcoplan.
   * Compartilhar em redes sociais projetos realizados pela Arcoplan.
     * **Ex:** Imagens disponibilizados no site como imagens de cozinhas, escritórios, etc.

   **Envolvimento:** Alto

## Principais Necessidades dos Usuários ou dos Envolvidos

Atualmente o sistema que a Arcoplan possui, não trás uma visão ao cliente dos serviços prestados pela empresa e a comunicação entre cliente e empresa é realizada somente por telefone ou contato por e-mail diretamente ao dono da Arcoplan. Deixando então o sistema atual da empresa praticamente sem uso, pois não consegue atrair de forma o cliente a utiliza-lo. A tabela abaixo descreve as necessidades do cliente, bem como a solução atual e uma solução proposta.

| Necessidade | *Prioridade | Solução Atual | Solução Proposta |
| ------------- |:-------------:| ----- | ----- |
| Apresentar informações dos serviços prestados pela empresa | Alta | Sistema apresenta somente imagens, sem detalhes do projeto (Ex: Custo, descrição) | Promover um ambiente mais interativo, ao qual o usuário poss visualizar as caracteristicas do projeto. |
| Possibilitar que o usuário envie uma solicitação de visita | Média | O sistema atual oferece a possibilidade de fazer um orçamento online que não funciona corretamente. | Prover a funcionalidade de solicitar a visita de um funcionário da empresa à residência do cliente, seja para fazer um orçamento ou para fazer manutenção. |
| Entender visão do cliente a respeito dos produtos da Arcoplan | Baixa | Não possui | Registrar comentários e apresenta-los com a aprovação do administrador. |

 *A prioridade das necessidades se dão a partir da importância relativa das mesmas para os envolvidos no projeto. Podendo ser: Alta, média e baixa.

# Visão Geral do Produto

## Perspectiva do Produto

O site irá auxiliar na divulgação dos produtos e trabalhos realizados pela Arcoplan apresentando o conteúdo através de mídias (imagem, vídeo). A aplicação visa também facilitar o contato inicial entre o cliente e a empresa possibilitando a requisição de uma visita para um possível fechamento de contrato. O ArcoplanVirtual terá seu funcionamento independente de quaisquer aplicações externas.

## Suposições e Dependências

O ArcoplanVirtual necessitará de um servidor web para estar disponível aos usuários. Desta forma, para a utilização da aplicação é necessário que a máquina do cliente contenha um navegador web (browser) compatível como os padrões:

  * HTML;
  * JAVA;
  * TCP/IP;
  * ISDN.

O acesso as funcionalidades do sistema dependerão de uma conexão com a internet.

# Recursos do Produto

A seguir é apresentada uma tabela contendo os principais recursos do ArcoplanVirtual.

| Recurso | Descrição |
| ------------- |:-------------:| -----| -----|
| Visualização do catálago de produtos | O sistema fornecerá um catálago de produtos que facilitará a visualização por parte do cliente dos produtos fabricados pela empresa. |
| Solicitação de visitas | O sistema disponibizará um mecanismo de solicitação de visitas técnicas ou de manutenção, para que um cliente possa solicitar a visita de um funcionario da empresa para ir até sua residência. |

# Restrições

# Outros Requisitos do Produto

Os requisitos que não refletem funcionalidades do sistema, tais como: usabilidade, confiabilidade, desempenho e suportabilidade se encontram no documento Especificão Suplementar <Hiperlink>.

# Requisitos de Documentação

## Ajuda Online

A ajuda On-line do ArcoplanVirtual estará disponível através do link: <Link_da_ajuda_online>

