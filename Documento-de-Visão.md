# Sistema Web de Aconselhamento Psicológico

# Introdução

## Finalidade
Este documento tem como objetivo fornecer uma visão geral do Sistema Web de Aconselhamento Psicológico, abrangendo coleta, análise e definição das necessidades e recursos necessários aos envolvidos e usuários finais. As informações contidas neste documento visam estabelecer subsídios para a modelagem do sistema, incluindo desde a descrição do problema ao requisitos do sistema. Os detalhes de como o Sistema Web de Aconselhamento Psicológico  satisfará essas necessidades são descritos na visão geral do produto e em outros requisitos do produto.

## Escopo
Este documento fornecerá uma visão da SWAP, sistema este que será concebido para auxiliar a amostragem dos produtos da empresa Joker Corp., que atua no ramo de móveis planejados na região do Distrito Federal e entorno.

# Visão Geral
Este documento está organizado em seções, que estão dispostas da seguinte maneira (Ocultando-se a presente seção):

**Posicionamento** – Esta seção fornece informações acerca das oportunidades de negócios, problema da organização e da sentença de posição do produto.

**Descrição dos Envolvidos e dos Usuários** – Esta seção apresenta uma panorama dos usuários e envolvidos no projeto e do ambiente no qual estes estão inseridos. Além de explicitar quais são suas principais necessidades.

**Visão Geral do Produto** - Esta seção apresenta a perspectiva do produto e também suposições e dependências do mesmo.

**Recursos do Produto** - Nesta seção estão listados os recursos de mais alto nível do produto juntamente com uma breve descrição dos mesmos.

**Restrições** - Esta seção apresenta as restrições de design, restrições externas e as dependências do sistema.

**Outros Requisitos do Produto** - Nesta seção estarão referenciados os artefatos que documentam os demais requisitos do produto.

# Posicionamento

## Oportunidade de Negócios

A crescente demanda por móveis planejados tem afetado no fortalecimento do mercado desse seguimento e influenciado no surgimento de cada vez mais estabelecimentos com o intuito de suprir essa demanda. Esse aumento de organizações leva a uma maior concorrência fazendo com que cada empresa tenha que procurar uma forma para se destacar.
Nesse contexto, o Sistema Web de Aconselhamento Psicológico tem como proposta apresentar seus produtos através de uma interface amigável e interativa capaz de induzir o cliente à compra de um produto de um produto da empresa.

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

   **Descrição:** Cliente da SWAP, interessado em prover suas consultas.

   **Responsabilidades:** 

   * Guardar informações médicas e pessoais do paciente.
   * permitir acesso para algum profissional da saúde.
   * Manter diagnósticos sempre atualizados.

* **Terceiro envolvido**

   **Nome:** Psiquiatra Especialista.

   **Descrição:** Psiquiatra da Clínica parceira da SWAP.

   **Responsabilidades:** 

   * Disponibilizar post de auto ajuda.
   * Responder formulários de usuários.

## Resumo dos Usuários

**Nome:** Cliente

**Descrição:** Usuário que em optou em adquirir auto ajuda de um especialista.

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

   **Descrição:** Cliente Interessado nas consultas oferecidas pelas clinicas através de seus especialistas prontos realizarem consultas e ajudar na elaboração de publicações desenvolvidas para SWAP.

   **Tipo:** Interessado nas publicações e consulta que o site oferece.

   **Responsabilidades:** Responsáveis por desenvolver e dar manutenção à aplicação.

   * Solicitar uma visita técnica, para equipe da Joker Corp. possuir insumos para planejar o móvel.
   * Solicitar uma visita de manutenção, para que a equipe da Joker Corp. possa realizar a manutenção em um móvel desenvolvido pela empresa. 
   * Consultar catálogo de projetos já realizados pela SWAP.
   * Compartilhar em redes sociais projetos realizados pela SWAP.

   **Envolvimento:** Alto

## Principais Necessidades dos Usuários ou dos Envolvidos

| Necessidade | *Prioridade | Features | Liberação planejada |
| ------------- |:-------------:| ----- | ----- |
| Encontrar publicações | Média/Alta | Apresentar consulta a publicações; Apresenta principais publicações; Indicar publicações; Apresenta clínicas parceiras | Integrante do grupo |
| Fornecer dados pra cadastro | Alta/Alta | Manter clínica; Manter especialista; Manter usuário | Integrante do grupo |
| Mostrar publicações | Média/Alta | Apresentar publicação; Informar se publicação foi útil; Implementar seleção de auto ajuda | Integrante do grupo |
| Conectar clínica a usuário | Alta/Alta | Selecionar clínica; | Integrante do grupo |
| Adicionar patrocinador | Alta/Alta | Realizar consulta; Enviar relatório de consulta | Integrante do grupo |
| Agendar consulta | Media/Alta | Selecionar consulta | Integrante do grupo |
| Listar consulta | Media/Media | Exibir consultas marcadas | Integrante do grupo |
| Desmarcar consulta | Media/Alta | Desmarcar todas as consultas; Desmarcar uma consulta | Integrante do grupo |
| Avaliar consulta | Baixa/Media | Formulário de Avaliação | Integrante do grupo |


 *A prioridade das necessidades se dão a partir da importância relativa das mesmas para os envolvidos no projeto. Podendo ser: Alta, média e baixa.

# Visão Geral do Produto

## Suposições e Dependências

O Sistema Web de Aconselhamento Psicológico necessitará de um servidor web para estar disponível aos usuários. Desta forma, para a utilização da aplicação é necessário que a máquina do cliente contenha um navegador web (browser) compatível como os padrões:

  * HTML;
  * CSS;
  * JAVA;
  * TCP/IP;
  * MySQL.

O acesso as funcionalidades do sistema dependerão de uma conexão com a internet.

# Restrições

# Outros Requisitos do Produto

Os requisitos que não refletem funcionalidades do sistema, tais como: usabilidade, confiabilidade, desempenho e suportabilidade se encontram no documento Especificação Suplementar <Hiperlink>.
