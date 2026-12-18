**RELATÓRIO TÉCNICO**

**AVALIAÇÃO DE QUALIDADE  
DE SOFTWARE**

Practice Software Testing — Toolshop

Verificação • Validação • Testes Manuais • Postman/Newman • Cypress •
Quality Gate

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| **Identificação**        | **Informação**                                   |
|--------------------------|--------------------------------------------------|
| **Aluno(a)**             | \_Arthur Cezar Felix da Cunha\_                  |
| **Curso / Turma**        | \_Análise e Desenvolvimento de Sistema/TADS040\_ |
| **Disciplina**           | Verificação e Validação de Software              |
| **Professor(a)**         | \_Victor Henrique dos Santos Oliveira\_          |
| **Data da consolidação** | 17 de dezembro de 2026                           |

*Ambiente público de demonstração — resultados limitados ao escopo e às
evidências descritas neste relatório.*

# Controle do documento e premissas

| **Item**                                                 | **Descrição**                                                 |
|----------------------------------------------------------|---------------------------------------------------------------|
| **Produto avaliado**                                     | Practice Software Testing — Toolshop Demo.                    |
| **Aplicação**                                            | https://practicesoftwaretesting.com/                          |
| **Documentação da API**                                  | https://api.practicesoftwaretesting.com/api/documentation     |
| **Versão da API indicada na documentação de referência** | Toolshop API 5.0.0 / OpenAPI 3.2.                             |
| **Data da evidência Newman mais recente**                | 17/12/2026 às 09:17:43 (data/hora visível no painel anexado). |
| **Coleção exibida**                                      | Toolshop - QA Recuperacao.                                    |
| **Environment exibido**                                  | Toolshop - Local.                                             |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>NOTA DE RASTREABILIDADE E INTEGRIDADE DOS
RESULTADOS</strong></p>
<p>Este relatório consolida o relatório de referência
RELATORIO-FINAL-QA.md, o arquivo complementar das Etapas 2 a 5 e as
cinco capturas de tela fornecidas. As três capturas Newman são evidência
visual direta da execução de 17/12/2026. Parte dos resultados manuais e
do Cypress está descrita no relatório de referência, mas os arquivos
brutos correspondentes (logs, screenshots, collection, environment e
projeto Cypress) não foram anexados nesta entrega. Esses resultados são
identificados como registros provenientes do material de referência e
não como artefatos reexecutados ou verificados independentemente nesta
consolidação.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# Resumo executivo

A avaliação priorizou três áreas do Toolshop: catálogo e pesquisa,
cadastro/autenticação e carrinho/checkout. Foram elaboradas três
histórias de usuário, seis critérios de aceitação (quatro em
BDD/Gherkin), três riscos principais, revisão estática, plano de testes,
oito casos de teste, proposta de caixa-branca e matriz de
rastreabilidade.

Na execução Newman apresentada em 17/12/2026, o painel registra 35
requisições, 61 assertions, 7 testes com falha e 0 testes ignorados. A
separação por pastas mostra que as pastas 00 a 04 somam 15 requisições e
32/32 assertions aprovadas. A pasta 05 — Defeitos contém 20 requisições
e 29 assertions, das quais 7 falharam e 22 passaram. As falhas dessa
pasta são verificações de regras de negócio que não foram atendidas pelo
comportamento observado; algumas dependem de confirmação do contrato de
negócio e do corpo completo das respostas.

O material de referência também relata cinco cenários manuais
executados, uma suíte Cypress com cinco cenários e uma regressão de
interface com uma falha intermitente. Como nem todos os logs e
screenshots correspondentes foram fornecidos, tais resultados são
mantidos com ressalva de comprovação documental.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>PARECER DE QUALIDADE CONSOLIDADO</strong></p>
<p>NO-GO provisório para liberação dentro do escopo avaliado. A decisão
decorre dos riscos de integridade de carrinho/pedido e das sete
assertions falhadas na pasta de verificação de defeitos, até que as
respostas completas sejam analisadas, as regras de negócio sejam
confirmadas e os achados críticos sejam corrigidos e retestados. Caso
alguma expectativa da pasta 05 não corresponda a requisito formal ou
aprovado pelo negócio, o caso deverá ser reclassificado após
validação.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# ETAPA 1 — Análise do Produto, Verificação e Validação

## 1.1 Contextualização e identificação do produto

A avaliação foi realizada sobre o Practice Software Testing, também
identificado na interface como Toolshop Demo, uma aplicação de comércio
eletrônico demonstrativa. O objetivo dos testes é avaliar a qualidade
das funcionalidades selecionadas, identificar riscos e defeitos, e
produzir evidências para uma decisão fundamentada de liberação.

A especificação pública da API é utilizada como referência técnica para
endpoints, parâmetros, autenticação e respostas. A interface foi
explorada visualmente nas áreas de catálogo e pesquisa; os demais
resultados de interface são descritos no relatório de referência
fornecido e possuem ressalva quando as capturas originais não estão
anexadas.

## 1.2 Seleção das funcionalidades

| **ID** | **Funcionalidade**                      | **Rotas / recursos observados ou documentados**                                                                    | **Relevância para o negócio**                                                                              |
|--------|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| **F1** | Catálogo, busca e filtragem de produtos | Home (/), detalhes (/product/{id}); GET /products, GET /products/search, GET /products/{productId}.                | Permite descobrir e comparar produtos; falhas podem reduzir a conversão ou apresentar itens inadequados.   |
| **F2** | Cadastro e autenticação de clientes     | /auth/register, /auth/login; POST /users/register, POST /users/login, GET /users/me.                               | Controla a identificação e o acesso à conta, influenciando segurança e continuidade da compra.             |
| **F3** | Carrinho e checkout                     | Detalhes do produto e /checkout; POST /carts, operações de inclusão/consulta/atualização/remoção e POST /invoices. | Concentra a jornada de compra; inconsistências podem gerar pedidos indevidos, valores errados ou abandono. |

## 1.3 Histórias de usuário

### HU-01 — Busca, ordenação e filtragem no catálogo

Como cliente visitante ou autenticado, quero pesquisar produtos por
nome, ordená-los por preço, nome ou classificação CO₂ e aplicar filtros
por categoria, marca, faixa de preço e sustentabilidade, para encontrar
rapidamente a ferramenta adequada às minhas necessidades e ao meu
orçamento.

### HU-02 — Cadastro e autenticação de conta

Como novo cliente ou cliente recorrente, quero cadastrar uma conta
válida respeitando as regras de segurança e autenticar-me com e-mail e
senha, para acessar minha conta com segurança e agilizar minhas compras
na plataforma.

### HU-03 — Gerenciamento do carrinho e checkout

Como cliente interessado em comprar ferramentas, quero adicionar
produtos disponíveis ao carrinho, ajustar quantidades ou remover itens
com recálculo dos valores e avançar pelas etapas de checkout, para
concluir minha compra de forma transparente e sem erros de cobrança.

## 1.4 Critérios de aceitação

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>ORIGEM DOS CRITÉRIOS</strong></p>
<p>Os critérios abaixo são propostos pelo QA para esta atividade, exceto
quando indicado como parcialmente documentado. A documentação pública
descreve endpoints e algumas regras técnicas, mas não formaliza
integralmente os comportamentos de interface e negócio aqui definidos.
Os critérios precisam de validação pelo responsável de negócio.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### CA-01 — Busca por termo válido e por termo sem resultados (HU-01)

Origem: Critério proposto. A interface observada apresenta contagem de
produtos encontrados e estado vazio quando não há resultados.

> Funcionalidade: Busca de produtos no catálogo
>
> Cenário: Busca por termo existente
>
> Dado que o usuário está na página inicial do Toolshop
>
> Quando informa "Pliers" no campo de busca e aciona "Search"
>
> Então o sistema deve exibir os produtos correspondentes ao termo
>
> E cada cartão deve apresentar nome, imagem e informações de produto
>
> Cenário: Busca por termo inexistente
>
> Dado que o usuário está na página inicial do Toolshop
>
> Quando informa "ProdutoInexistenteXYZ999" e aciona "Search"
>
> Então nenhum cartão de produto deve ser exibido
>
> E a interface deve informar que nenhum produto foi encontrado

### CA-02 — Filtros combinados e disponibilidade de estoque (HU-01)

Origem: Critério proposto. Os filtros devem restringir a listagem aos
produtos que atendam simultaneamente aos filtros ativos (categoria,
marca, faixa de preço e sustentabilidade). Um produto sem estoque deve
exibir a condição de indisponibilidade e não permitir inclusão no
carrinho.

### CA-03 — Cadastro e política de senha (HU-02)

Origem: Critério proposto — parcialmente documentado. A documentação de
referência descreve campos de cadastro e política mínima de senha (oito
caracteres, maiúscula, minúscula, número e símbolo), mas mensagens,
obrigatoriedade visual e todos os limites precisam de confirmação.

> Funcionalidade: Cadastro de clientes
>
> Cenário: Cadastro com dados válidos
>
> Dado que o usuário acessa /auth/register
>
> Quando preenche os campos obrigatórios com dados válidos
>
> E informa uma senha com pelo menos 8 caracteres contendo maiúscula,
> minúscula, número e símbolo
>
> E aciona "Register"
>
> Então a API deve retornar HTTP 201
>
> E a interface deve confirmar o cadastro ou encaminhar para o login
>
> Cenário: Cadastro com senha fora da política
>
> Dado que o usuário acessa /auth/register
>
> Quando informa uma senha que não atende à política de segurança
>
> E tenta enviar o formulário
>
> Então o sistema deve impedir o cadastro
>
> E apresentar mensagens claras sobre os requisitos não atendidos

### CA-04 — Autenticação válida e inválida (HU-02)

Origem: Critério proposto — parcialmente documentado. A API documenta
autenticação com token e respostas de sucesso/erro. A mensagem exata de
interface e as regras contra enumeração de usuários são propostas de QA.

> Funcionalidade: Autenticação de clientes
>
> Cenário: Login com credenciais válidas
>
> Dado que existe um usuário cadastrado e ativo
>
> Quando informa e-mail e senha válidos em /auth/login
>
> Então a API deve retornar HTTP 200 e um access_token válido
>
> E o usuário deve acessar a área autenticada
>
> Cenário: Login com credenciais inválidas
>
> Dado que o usuário está em /auth/login
>
> Quando informa senha incorreta ou e-mail não cadastrado
>
> Então a API deve rejeitar a autenticação com HTTP 401
>
> E a interface deve exibir mensagem genérica sem iniciar sessão

### CA-05 — Adicionar, atualizar e remover itens do carrinho (HU-03)

Origem: Critério proposto. A interface e a API devem manter consistência
entre itens, quantidades, subtotais e total geral.

> Funcionalidade: Gerenciamento do carrinho
>
> Cenário: Adicionar e atualizar produto
>
> Dado que há um produto disponível e um carrinho ativo
>
> Quando o cliente adiciona uma unidade e altera a quantidade para 2
>
> Então o item deve permanecer no carrinho com quantidade 2
>
> E subtotal e total devem refletir duas unidades
>
> Cenário: Remover produto
>
> Dado que o carrinho contém ao menos um item
>
> Quando o cliente remove esse item
>
> Então o item deve desaparecer do carrinho
>
> E o total deve ser recalculado ou o estado vazio deve ser exibido

### CA-06 — Limite de quantidade e integridade do checkout (HU-03)

Origem: Critério proposto. A quantidade unitária deve respeitar o
intervalo válido definido para a aplicação (1 a 99, conforme o material
de referência). Valores fora do limite devem ser rejeitados com mensagem
apropriada. O pedido deve exigir carrinho válido e respeitar a
autenticação/identificação e as etapas de checkout aplicáveis.

## 1.5 Riscos de qualidade e impactos para o negócio

| **ID**    | **Risco**                                                                       | **Probabilidade** | **Impacto / Prioridade**                                                                     |
|-----------|---------------------------------------------------------------------------------|-------------------|----------------------------------------------------------------------------------------------|
| **RQ-01** | Inconsistência de quantidade, total do carrinho, estoque ou estado do checkout. | Média (estimada)  | Crítico / P1 — pode gerar cobrança incorreta, pedido inconsistente ou abandono.              |
| **RQ-02** | Falhas de validação, cadastro, autenticação ou autorização.                     | Média (estimada)  | Crítico / P1 — pode impedir acesso legítimo ou permitir operações sem autenticação adequada. |
| **RQ-03** | Divergência em pesquisa, filtros, ordenação ou regras promocionais do catálogo. | Alta (estimada)   | Médio-alto / P2 — pode exibir produtos/preços incorretos e reduzir conversão.                |

### Consequências por funcionalidade

| **Funcionalidade**     | **Impacto operacional**                                                                    | **Impacto financeiro**                                                        | **Experiência do usuário**                                            |
|------------------------|--------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| F1 — Catálogo          | Retrabalho na gestão de catálogo e chamados de suporte.                                    | Perda de conversão e vendas quando produtos/preços/filtros não correspondem.  | Frustração, dificuldade de encontrar ferramentas e menor confiança.   |
| F2 — Cadastro/login    | Sobrecarga do suporte para acesso, bloqueios e recuperação de conta.                       | Perda de novos clientes e recompra; possível custo de incidente de segurança. | Atrito no cadastro, rejeição de login e percepção de insegurança.     |
| F3 — Carrinho/checkout | Pedidos inconsistentes, necessidade de correção manual, estornos e divergência de estoque. | Perda de venda, cobrança indevida, chargeback ou faturamento incorreto.       | Abandono no momento de maior intenção de compra e perda de confiança. |

As probabilidades são estimativas qualitativas utilizadas para
priorização inicial, não frequências medidas. Os impactos representam
consequências potenciais e não prejuízos financeiros efetivamente
ocorridos.

## 1.6 Revisão estática de requisitos, interface e documentação pública

| **ID**    | **Origem / Tipo**                       | **Achado registrado no material de referência**                                                                                                                                          | **Risco / consequência**                                                                       |
|-----------|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| **RE-01** | UI — inconsistência                     | Divergência de identificação de versão entre título da página e rodapé; dado residual de teste em filtro de marcas; chamadas de perfil sem sessão com resposta 401.                      | Ruído de monitoramento, perda de credibilidade e dificuldade de identificar a versão avaliada. |
| **RE-02** | Cadastro — ambiguidade                  | Indicadores de campo obrigatório inconsistentes; nomenclatura diferente para código postal; campos de e-mail/telefone descritos como texto; regra de símbolos da senha pouco delimitada. | Dificulta preenchimento, acessibilidade e definição de testes de valor limite.                 |
| **RE-03** | Checkout/UI — informação ausente        | Limites de quantidade pouco evidentes; botões de ícone sem rótulos acessíveis; inconsistência entre opções de login; exceção de estado nulo relatada no console.                         | Possível falha de navegação, acessibilidade ou estado do carrinho.                             |
| **RE-04** | API — inconsistência                    | Descrições de resposta de erro parecem copiadas entre recursos; códigos e schemas de erro sem detalhamento consistente.                                                                  | Integrações e assertions de contrato podem ser implementadas com expectativas incorretas.      |
| **RE-05** | API/Produtos — informação ausente       | Filtros/ordenação vistos na UI não aparecem integralmente na descrição do endpoint; tipos booleanos de exemplo são heterogêneos e há texto de placeholder no schema.                     | Risco de divergência entre UI e API e de interpretação incorreta dos dados.                    |
| **RE-06** | API — nomenclatura/segurança documental | Parâmetros de rota com nomenclaturas diferentes; marcação de autorização não uniforme em endpoints de escrita.                                                                           | Confusão na integração e interpretação da necessidade de autenticação.                         |

## 1.7 Atividades de verificação e validação

| **Atividade**                                          | **Classificação**    | **Finalidade / saída esperada**                                                       |
|--------------------------------------------------------|----------------------|---------------------------------------------------------------------------------------|
| Revisão de histórias, critérios e documentação OpenAPI | Verificação estática | Detectar ambiguidades, inconsistências, campos ausentes e contratos incompletos.      |
| Inspeção de endpoints, códigos HTTP e schemas          | Verificação          | Conferir parâmetros, respostas, autenticação e estrutura dos dados.                   |
| Testes de contrato e integração UI/API                 | Verificação dinâmica | Verificar comunicação, token, persistência e integridade entre camadas acessíveis.    |
| Inspeção de console e Network                          | Verificação técnica  | Identificar exceções, chamadas indevidas, respostas inesperadas e tempos de resposta. |
| Testes ponta a ponta baseados em CA-01 a CA-06         | Validação técnica    | Verificar se os fluxos atendem às necessidades definidas para o cliente.              |
| Teste exploratório de filtros, limites e checkout      | Validação            | Encontrar comportamentos inesperados não cobertos pelos roteiros.                     |
| Avaliação heurística de usabilidade/acessibilidade     | Validação            | Avaliar clareza, feedback, rótulos, foco e comportamento em viewport menor.           |
| Aceite de negócio / UAT                                | Validação formal     | Depende de PO/stakeholders; não executado neste escopo.                               |

## 1.8 Evidência visual inicial do catálogo

As duas capturas fornecidas mostram a pesquisa por “Pliers”, com
indicação de quatro produtos encontrados, e um estado vazio com a
mensagem “There are no products found.”. A primeira captura também
mostra os controles Sort, Price Range, Search e Filters. Na segunda
captura, o termo pesquisado não está visível; portanto, ela comprova o
estado vazio, mas não permite identificar isoladamente qual entrada o
provocou.

<img src="media/image1.png"
style="width:6.45in;height:3.3825in" />

*Figura 1 — Catálogo com pesquisa por “Pliers”: interface informa quatro
produtos encontrados.*

<img src="media/image2.png"
style="width:6.45in;height:3.35474in" />

*Figura 2 — Estado vazio do catálogo: mensagem “There are no products
found.”; termo não visível na captura.*

# ETAPA 2 — Plano e Estratégia de Testes

## 2.1 Objetivo e escopo

Avaliar tecnicamente as funcionalidades F1, F2 e F3, identificar
defeitos funcionais, de contrato e de usabilidade, preparar testes
repetíveis de API e interface e fornecer evidências para a decisão de
release.

| **Escopo** | **Itens**                                                                                                                                                                                                                 | **Justificativa**                                                                          |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Dentro     | F1: busca textual, filtros, ordenação, paginação, detalhe e indicação Out of stock. F2: cadastro, senha, login e perfil autenticado. F3: criação/alteração/remoção de carrinho, cálculo, quantidade e etapas de checkout. | Maior relevância para descoberta, acesso e conclusão da compra.                            |
| Fora       | Aluguéis, contato, comparação, favoritos, painel administrativo, gateway de pagamento real e OAuth externo. Testes invasivos e testes de carga/estresse no ambiente público.                                              | Fora das três funcionalidades selecionadas ou dependentes de autorização/ambiente isolado. |

## 2.2 Ambiente, ferramentas e massa de dados

| **Elemento**                     | **Definição**                                                                                                                                                             |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Aplicação UI**                 | https://practicesoftwaretesting.com/                                                                                                                                      |
| **API**                          | https://api.practicesoftwaretesting.com                                                                                                                                   |
| **Documentação**                 | https://api.practicesoftwaretesting.com/api/documentation                                                                                                                 |
| **Navegador / inspeção**         | Chromium/Chrome atualizado; DevTools (Console, Network e viewport responsivo).                                                                                            |
| **API testing**                  | Postman + Newman; Collection Runner.                                                                                                                                      |
| **UI testing**                   | Cypress; projeto e versão descritos no material de referência: Cypress 14.5.4.                                                                                            |
| **Documentação / versionamento** | Word/Markdown, Git e GitHub.                                                                                                                                              |
| **Dados de usuário**             | Usuários sintéticos; e-mail exclusivo por execução; senha válida de teste e senhas inválidas controladas.                                                                 |
| **Produtos**                     | Produto em estoque (ex.: Combination Pliers) e fora de estoque (ex.: Long Nose Pliers), selecionados dinamicamente sempre que possível.                                   |
| **Quantidades**                  | Valores-limite propostos: 0, 1, 99 e 100; também quantidade acumulada além de 99.                                                                                         |
| **Environment Newman**           | A captura do Runner mostra “Toolshop - Local”. O arquivo JSON de Environment não foi anexado; portanto, os valores efetivos das variáveis devem ser conferidos no export. |

Variáveis citadas no relatório de referência: baseUrl, userEmail,
userPassword, accessToken, productId, productPrice e cartId. O relatório
informa geração dinâmica do e-mail, captura do token após login e
reutilização de IDs de produto/carrinho entre requisições. A confirmação
da configuração exige o Environment exportado.

## 2.3 Papéis e responsabilidades

| **Papel**               | **Responsabilidades**                                                                                | **Condição no escopo**                                                                     |
|-------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Analista de QA          | Analisar produto, requisitos, riscos, casos, execução, automação, defeitos, métricas e Quality Gate. | Atuação representada neste relatório; evidências de execução são identificadas por origem. |
| Desenvolvimento         | Corrigir defeitos, disponibilizar código e implementar testes unitários/integração.                  | Sem acesso ao código-fonte e sem correções neste escopo.                                   |
| PO / Negócio            | Confirmar critérios propostos, regras promocionais e priorização de riscos; aprovar aceite.          | Não houve UAT formal documentado.                                                          |
| Infraestrutura / DevOps | Manter ambiente isolado, pipeline e autorizar testes de carga/segurança.                             | Ambiente público gerido por terceiros; sem acesso à infraestrutura.                        |

## 2.4 Riscos e prioridades

| **Prioridade** | **Risco**                                              | **Cobertura planejada**                                                                               |
|----------------|--------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| P1 — Crítica   | RQ-01 Carrinho/checkout e RQ-02 Autenticação.          | Testes manuais, exploratórios, API e Cypress; foco em quantidade, totais, sessão e emissão de pedido. |
| P2 — Alta      | RQ-03 Catálogo/pesquisa/filtros.                       | Pesquisa positiva/negativa, marca/categoria, estoque, ordenação e regra promocional.                  |
| P3 — Média     | Achados de acessibilidade, usabilidade e documentação. | Revisão estática e testes não funcionais leves.                                                       |

Riscos do próprio teste: reset ou poluição do ambiente público, ausência
de requisitos formais completos e renderização assíncrona. Mitigações:
massa sintética, IDs buscados dinamicamente, casos independentes e
assertions sincronizadas por estado/interceptação.

## 2.5 Níveis de teste e executabilidade

| **Nível**  | **Aplicação ao Toolshop**                                                                                           | **Executabilidade / dependência**                                                                                                  |
|------------|---------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Unidade    | Funções de cálculo do carrinho, validação de senha, intervalo de quantidade, filtros e tratamento de estado nulo.   | Não executado; requer acesso ao código-fonte e suíte interna (ex.: Jest/Karma/PHPUnit). O relatório propõe os caminhos na Etapa 3. |
| Integração | Contrato REST, propagação de JWT, persistência de carrinho, comunicação UI/API e consultas dependentes de endereço. | Parcialmente executável com Postman/DevTools; integração interna com banco, filas e gateway requer infraestrutura.                 |
| Sistema    | Fluxo completo: busca → detalhe → carrinho → checkout; cadastro → login → conta.                                    | Executável na aplicação pública com limitações para pagamentos reais e OAuth externo.                                              |
| Aceitação  | Aderência a HU-01 a HU-03 e CA-01 a CA-06, com visão do usuário.                                                    | Validação técnica pelo QA é possível; UAT e aceite formal dependem de PO/usuários.                                                 |

## 2.6 Tipos de teste considerados

| **Tipo**                     | **Aplicação**                                                            | **Limitação**                                                                       |
|------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| Funcional                    | Caixa-preta, equivalência, valor limite, regras de negócio e exploração. | Executável manualmente e via API/UI.                                                |
| Usabilidade / acessibilidade | Mensagens, campos obrigatórios, contraste/foco, labels e aria-label.     | Avaliação heurística; painel formal de usuários não disponível.                     |
| Desempenho                   | Observação passiva dos tempos de resposta e renderização.                | Sem carga, estresse, pico ou volume no ambiente público.                            |
| Segurança                    | HTTPS, acesso sem token, login inválido, política de senha.              | Somente verificações não invasivas; sem pentest, SQLi/XSS ofensivo ou força bruta.  |
| Compatibilidade              | Viewport desktop 1280×720 e mobile 390×844 no Chromium.                  | Matriz completa entre navegadores/dispositivos depende de infraestrutura adicional. |

## 2.7 Critérios de entrada, saída, suspensão e retomada

### Critérios de entrada

- Aplicação e API acessíveis.

- Histórias e critérios definidos e revisados como propostas de QA.

- Casos de teste especificados e rastreados.

- Navegador, Postman/Newman e Cypress configurados.

### Critérios de saída

- Oito casos CT-01 a CT-08 especificados com rastreabilidade.

- No mínimo três casos manuais executados com evidências anexadas.

- Collection Postman com no mínimo três endpoints e quatro cenários
  (dois positivos e dois negativos), com Environment, scripts e
  assertions.

- Cypress com pelo menos duas funcionalidades e três cenários
  positivos/negativos com assertions.

- Regressão realizada; defeitos, métricas e parecer consolidados.

### Suspensão e retomada

Suspender diante de indisponibilidade prolongada (5xx/timeout) ou falha
que impeça os fluxos críticos. Retomar quando a UI e a API estiverem
acessíveis e uma consulta simples, como GET /products, responder com
sucesso.

## 2.8 Estratégia de execução

| **Modalidade**        | **Execução planejada**                                                                        | **Justificativa**                                                                  |
|-----------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| Manual / exploratória | Catálogo, estados vazios, filtros, estoque, limites, usabilidade, responsividade e console.   | Percepção visual, mensagens, navegação e descoberta de comportamentos imprevistos. |
| Postman / API         | Produtos, registro, login, perfil, carrinho, quantidade e emissão de pedido.                  | Repetibilidade, cobertura de contrato e validação de autenticação/dados.           |
| Cypress / UI          | Autenticação, produto/estoque e carrinho, com assertions de URL, mensagens, estados e totais. | Validação ponta a ponta da integração entre interface e API.                       |
| Regressão             | Reexecutar a suíte após correções e repetir manualmente fluxos afetados.                      | Verificar correção e identificar efeitos colaterais.                               |

# ETAPA 3 — Especificação e Execução Manual dos Testes

## 3.1 Visão geral da suíte de oito casos

| **ID** | **Caso**                                       | **HU / CA**              | **Técnica / polaridade**                         | **Prioridade** |
|--------|------------------------------------------------|--------------------------|--------------------------------------------------|----------------|
| CT-01  | Busca por termo válido e inexistente           | HU-01 / CA-01            | Caixa-preta; equivalência; positivo e negativo.  | P2             |
| CT-02  | Filtros combinados e produto Out of stock      | HU-01 / CA-02            | Caixa-preta; regras de negócio; negativo.        | P2             |
| CT-03  | Cadastro e política de senha                   | HU-02 / CA-03            | Valor limite; equivalência; positivo e negativo. | P1             |
| CT-04  | Login válido e validação de JWT                | HU-02 / CA-04            | Caixa-preta; positivo.                           | P1             |
| CT-05  | Login inválido e resposta segura               | HU-02 / CA-04            | Caixa-preta; equivalência; negativo.             | P1             |
| CT-06  | Adicionar, atualizar e remover do carrinho     | HU-03 / CA-05            | Caixa-preta; regra de negócio; positivo.         | P1             |
| CT-07  | Limites de quantidade e exploração do checkout | HU-03 / CA-06            | Valor limite; exploratório; positivo e negativo. | P1             |
| CT-08  | Usabilidade, acessibilidade e responsividade   | HU-02/CA-03; HU-03/CA-05 | Não funcional; avaliação heurística.             | P3             |

O material de referência registra cinco casos como executados
manualmente (CT-01, CT-02, CT-05, CT-07 e CT-08) e outros cenários
validados por automação. Neste pacote, as duas capturas do catálogo
estão anexadas; as capturas originais dos demais testes manuais citados
não foram disponibilizadas, portanto a comprovação completa desses casos
permanece pendente.

## CT-01 — Busca por termo válido e inexistente

| **Campo**               | **Descrição**                                                                                                                                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ID**                  | CT-01                                                                                                                                                                                                                 |
| **História e critério** | HU-01 / CA-01 — critério proposto.                                                                                                                                                                                    |
| **Objetivo**            | Verificar busca por termo existente e inexistente, aplicando particionamento de equivalência.                                                                                                                         |
| **Tipo e nível**        | Funcional; caixa-preta; sistema/UI e integração/API.                                                                                                                                                                  |
| **Prioridade**          | Alta — P2.                                                                                                                                                                                                            |
| **Pré-condição**        | Aplicação acessível e catálogo populado.                                                                                                                                                                              |
| **Dados de teste**      | Válido: Pliers. Inválido: ProdutoInexistenteXYZ999 (termo informado no relatório de referência).                                                                                                                      |
| **Passos**              | 1\. Abrir a Home. 2. Pesquisar Pliers. 3. Conferir cartões, nomes e dados. 4. Limpar pesquisa. 5. Pesquisar termo inexistente. 6. Conferir estado vazio.                                                              |
| **Resultado esperado**  | Termo válido retorna produtos relacionados; termo inexistente não apresenta cartões e mostra mensagem de ausência de resultados.                                                                                      |
| **Resultado obtido**    | Relatório-base registra 4 produtos para Pliers e 0 resultados para ProdutoInexistenteXYZ999. As imagens fornecidas comprovam 4 resultados e uma mensagem de estado vazio, mas o termo não aparece na segunda captura. |
| **Pós-condição**        | Catálogo permanece navegável após limpar pesquisa.                                                                                                                                                                    |
| **Status**              | Aprovado conforme registro de execução, com evidência parcial na segunda busca.                                                                                                                                       |
| **Evidência**           | EVI-UI-01 e EVI-UI-02 (Anexo A); execução manual descrita no relatório de referência.                                                                                                                                 |

## CT-02 — Filtros combinados e produto Out of stock

| **Campo**               | **Descrição**                                                                                                                                                    |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ID**                  | CT-02                                                                                                                                                            |
| **História e critério** | HU-01 / CA-02 — critério proposto.                                                                                                                               |
| **Objetivo**            | Verificar filtros de categoria/marca e impedir compra de produto indisponível.                                                                                   |
| **Tipo e nível**        | Funcional; caixa-preta; regra de negócio; sistema/UI.                                                                                                            |
| **Prioridade**          | Alta — P2.                                                                                                                                                       |
| **Pré-condição**        | Catálogo acessível e item Out of stock disponível.                                                                                                               |
| **Dados de teste**      | Categoria Pliers; marca ForgeFlex Tools; produto Long Nose Pliers.                                                                                               |
| **Passos**              | 1\. Abrir Home. 2. Aplicar categoria Pliers e marca ForgeFlex Tools. 3. Conferir resultados. 4. Abrir Long Nose Pliers. 5. Verificar selo e controles de compra. |
| **Resultado esperado**  | A listagem atende aos filtros ativos; produto sem estoque não pode ser adicionado ao carrinho.                                                                   |
| **Resultado obtido**    | Relatório-base informa dois produtos compatíveis e que o produto Long Nose Pliers mostra Out of stock, com quantidade e botão Add to cart desabilitados.         |
| **Pós-condição**        | Carrinho permanece inalterado.                                                                                                                                   |
| **Status**              | Aprovado conforme registro textual do relatório de referência; captura original pendente.                                                                        |
| **Evidência**           | Relatorio-execucao-manual.md, Evidência 2 (referenciado no arquivo recebido; não anexado nesta entrega).                                                         |

## CT-03 — Cadastro e política de senha

| **Campo**               | **Descrição**                                                                                                                                                                |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ID**                  | CT-03                                                                                                                                                                        |
| **História e critério** | HU-02 / CA-03 — critério proposto parcialmente documentado.                                                                                                                  |
| **Objetivo**            | Validar cadastro e senha no limite mínimo e em classes válidas/inválidas.                                                                                                    |
| **Tipo e nível**        | Funcional; caixa-preta; valor limite e equivalência; sistema e integração.                                                                                                   |
| **Prioridade**          | Crítica — P1.                                                                                                                                                                |
| **Pré-condição**        | Usuário não autenticado na página /auth/register.                                                                                                                            |
| **Dados de teste**      | Senha 7 caracteres: Aa1@567; 8 caracteres sem símbolo: Abcdef12; senha válida: Qa@Toolshop2026!. E-mail sintético exclusivo.                                                 |
| **Passos**              | 1\. Preencher dados válidos. 2. Testar senha de 7 caracteres. 3. Testar senha de 8 sem símbolo. 4. Testar senha forte. 5. Conferir resposta e cadastro.                      |
| **Resultado esperado**  | Senhas inválidas são rejeitadas com mensagem clara; senha válida permite cadastro e a API retorna 201.                                                                       |
| **Resultado obtido**    | Material de referência informa POST /users/register com senha forte retornando HTTP 201 e dados do usuário. Os dois cenários negativos de senha não constam como executados. |
| **Pós-condição**        | Conta sintética criada para CT-04, quando aplicável.                                                                                                                         |
| **Status**              | Aprovado apenas no fluxo positivo via API; cenários negativos pendentes.                                                                                                     |
| **Evidência**           | Newman summary antigo mencionado no relatório-base; nesta consolidação, a captura mais recente do Newman está no Anexo B, sem mostrar payload da requisição de cadastro.     |

## CT-04 — Login válido e token JWT

| **Campo**               | **Descrição**                                                                                                                       |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **ID**                  | CT-04                                                                                                                               |
| **História e critério** | HU-02 / CA-04 — critério proposto parcialmente documentado.                                                                         |
| **Objetivo**            | Verificar login válido, emissão de token e consulta de perfil autenticado.                                                          |
| **Tipo e nível**        | Funcional; caixa-preta; integração/API e sistema/UI.                                                                                |
| **Prioridade**          | Crítica — P1.                                                                                                                       |
| **Pré-condição**        | Conta de teste previamente cadastrada.                                                                                              |
| **Dados de teste**      | E-mail e senha da conta sintética criada no CT-03.                                                                                  |
| **Passos**              | 1\. Acessar /auth/login. 2. Informar credenciais válidas. 3. Acionar Login. 4. Conferir token, redirecionamento e perfil /users/me. |
| **Resultado esperado**  | POST /users/login retorna 200 com access_token; usuário acessa /account; GET /users/me retorna perfil correspondente.               |
| **Resultado obtido**    | Relatório de referência informa HTTP 200 no login e perfil, token Bearer e exibição de Ana Silva na navbar.                         |
| **Pós-condição**        | Sessão autenticada ativa.                                                                                                           |
| **Status**              | Aprovado conforme registro do material de referência; logs e screenshot não anexados.                                               |
| **Evidência**           | Resumo Newman e screenshot Cypress citados pelo relatório de referência; não fornecidos nesta entrega.                              |

## CT-05 — Login inválido

| **Campo**               | **Descrição**                                                                                                                                |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| **ID**                  | CT-05                                                                                                                                        |
| **História e critério** | HU-02 / CA-04 — critério proposto parcialmente documentado.                                                                                  |
| **Objetivo**            | Rejeitar credenciais inválidas e evitar mensagem que revele se o e-mail existe.                                                              |
| **Tipo e nível**        | Funcional e segurança não invasiva; caixa-preta; integração e sistema.                                                                       |
| **Prioridade**          | Crítica — P1.                                                                                                                                |
| **Pré-condição**        | Usuário não autenticado em /auth/login.                                                                                                      |
| **Dados de teste**      | E-mail existente com senha incorreta; e-mail inexistente com senha sintética.                                                                |
| **Passos**              | 1\. Tentar login com senha incorreta. 2. Registrar HTTP e mensagem. 3. Repetir com e-mail inexistente. 4. Conferir ausência de token/sessão. |
| **Resultado esperado**  | HTTP 401 em ambos os cenários; mensagem genérica; nenhuma sessão autenticada.                                                                |
| **Resultado obtido**    | Relatório-base informa HTTP 401 e mensagem “Invalid email or password” nos dois cenários, sem autenticação.                                  |
| **Pós-condição**        | Sessão permanece encerrada.                                                                                                                  |
| **Status**              | Aprovado conforme registro do material de referência; evidência visual individual pendente.                                                  |
| **Evidência**           | Relatorio-execucao-manual.md, Evidência 3 (referenciado; não anexado).                                                                       |

## CT-06 — Gerenciamento do carrinho

| **Campo**               | **Descrição**                                                                                                                                                                      |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ID**                  | CT-06                                                                                                                                                                              |
| **História e critério** | HU-03 / CA-05 — critério proposto.                                                                                                                                                 |
| **Objetivo**            | Adicionar produto, alterar quantidade e remover item com recálculo consistente.                                                                                                    |
| **Tipo e nível**        | Funcional; caixa-preta; regras de negócio; sistema e integração.                                                                                                                   |
| **Prioridade**          | Crítica — P1.                                                                                                                                                                      |
| **Pré-condição**        | Carrinho vazio; Combination Pliers em estoque.                                                                                                                                     |
| **Dados de teste**      | Combination Pliers; preço de referência US\$ 14,15; quantidade 1 e depois 2.                                                                                                       |
| **Passos**              | 1\. Abrir produto. 2. Add to cart. 3. Abrir /checkout. 4. Alterar 1 para 2. 5. Conferir subtotal/total. 6. Remover item.                                                           |
| **Resultado esperado**  | Produto é incluído; quantidade 2 resulta em total US\$ 28,30; remoção limpa o carrinho.                                                                                            |
| **Resultado obtido**    | Material de referência informa criação de carrinho, inclusão, atualização para 2, recálculo US\$ 28,30 e remoção, mas também registra uma falha intermitente na regressão Cypress. |
| **Pós-condição**        | Carrinho vazio e estado sincronizado.                                                                                                                                              |
| **Status**              | Aprovado na execução principal segundo o material de referência; regressão teve falha intermitente relacionada ao total.                                                           |
| **Evidência**           | Resumo Cypress/Newman citado no relatório-base; screenshot original não anexado.                                                                                                   |

## CT-07 — Valor limite e exploração do checkout

| **Campo**               | **Descrição**                                                                                                                                                                                                            |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ID**                  | CT-07                                                                                                                                                                                                                    |
| **História e critério** | HU-03 / CA-06 — critério proposto.                                                                                                                                                                                       |
| **Objetivo**            | Analisar limites 0, 1, 99 e 100 e explorar a transição do carrinho para o checkout.                                                                                                                                      |
| **Tipo e nível**        | Funcional; caixa-preta; valor limite e teste exploratório; sistema/UI.                                                                                                                                                   |
| **Prioridade**          | Crítica — P1.                                                                                                                                                                                                            |
| **Pré-condição**        | Produto Combination Pliers em estoque; DevTools aberto.                                                                                                                                                                  |
| **Dados de teste**      | Quantidades 0, -1, 1, 99 e 100; sessão exploratória de aproximadamente 15 minutos.                                                                                                                                       |
| **Passos**              | 1\. Testar limites no detalhe do produto. 2. Adicionar 1. 3. Atualizar para 99. 4. Testar 0 e 100 no carrinho. 5. Avançar checkout e inspecionar console/network.                                                        |
| **Resultado esperado**  | 1 e 99 aceitos; 0, -1 e 100 rejeitados com mensagem clara; valores e total consistentes; nenhuma exceção de JavaScript.                                                                                                  |
| **Resultado obtido**    | Relatório-base descreve HTTP 500 e dessincronização após quantidade 0, mensagem imprecisa para 100 e TypeError em cart_items. Newman mais recente também mostra uma assertion falhada em acúmulo acima de 99 (HTTP 200). |
| **Pós-condição**        | Remover item de teste e registrar achados.                                                                                                                                                                               |
| **Status**              | Reprovado conforme registros apresentados.                                                                                                                                                                               |
| **Evidência**           | Relatorio-execucao-manual.md referenciado no arquivo-base; EVI-NEW-02/EVI-NEW-03 mostram a checagem de soma acima de 99.                                                                                                 |

## CT-08 — Usabilidade, acessibilidade e responsividade

| **Campo**               | **Descrição**                                                                                                                                                                                                       |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ID**                  | CT-08                                                                                                                                                                                                               |
| **História e critério** | HU-02 / CA-03 e HU-03 / CA-05 — critérios propostos.                                                                                                                                                                |
| **Objetivo**            | Avaliar usabilidade, acessibilidade básica, responsividade mobile e desempenho passivo.                                                                                                                             |
| **Tipo e nível**        | Não funcional; sistema/UI.                                                                                                                                                                                          |
| **Prioridade**          | Média — P3.                                                                                                                                                                                                         |
| **Pré-condição**        | Chromium com DevTools e viewport responsivo.                                                                                                                                                                        |
| **Dados de teste**      | Desktop 1280×720; mobile 390×844; meta passiva informada no material-base: GET/QUERY products abaixo de 2000 ms.                                                                                                    |
| **Passos**              | 1\. Abrir Home em mobile. 2. Conferir layout e tempo de resposta. 3. Abrir cadastro e conferir indicação de campos obrigatórios e ARIA. 4. Abrir checkout com item e inspecionar overflow, sobreposições e rótulos. |
| **Resultado esperado**  | Sem overflow/sobreposição; campos obrigatórios claros; controles com rótulos acessíveis; tempo observado dentro da meta passiva definida.                                                                           |
| **Resultado obtido**    | Material de referência informa 1445 ms na consulta de produtos, porém relata overflow horizontal em checkout mobile, sobreposição de botões e ausência de aria-label/aria-required em controles.                    |
| **Pós-condição**        | Observações de usabilidade/acessibilidade registradas.                                                                                                                                                              |
| **Status**              | Reprovado conforme material de referência; captura original mobile não anexada.                                                                                                                                     |
| **Evidência**           | Relatorio-execucao-manual.md e imagem mobile citados no relatório-base, mas não anexados neste pacote.                                                                                                              |

## 3.2 Proposta de teste de caixa-branca

Não houve acesso ao código-fonte nesta avaliação. Portanto, a lógica
abaixo é uma proposta estrutural para a função de atualização de item do
carrinho, e não um trecho confirmado do código real da aplicação.

> function updateCartItemQuantity(cart, product, newQty) {
>
> if (!cart \|\| !Array.isArray(cart.cart_items)) return
> CART_NOT_INITIALIZED;
>
> if (!product.in_stock) return PRODUCT_OUT_OF_STOCK;
>
> if (!Number.isInteger(newQty) \|\| newQty \< 1 \|\| newQty \> 99)
> return INVALID_QUANTITY;
>
> const item = cart.cart_items.find(i =\> i.product_id === product.id);
>
> if (!item) return ITEM_NOT_FOUND;
>
> item.quantity = newQty;
>
> return recalculateTotal(cart.cart_items);
>
> }

Há quatro decisões principais (estado do carrinho, disponibilidade,
faixa/tipo da quantidade e existência do item). A complexidade
ciclomática simplificada é V(G) = 4 + 1 = 5, considerando os quatro
pontos de decisão como quatro nós de decisão. Recomenda-se cobrir os
cinco caminhos independentes e as condições compostas separadamente
quando o código estiver disponível.

| **Caminho** | **Condição**                        | **Entrada sugerida**      | **Resultado esperado**              |
|-------------|-------------------------------------|---------------------------|-------------------------------------|
| C1          | Carrinho nulo ou cart_items ausente | cart = null               | CART_NOT_INITIALIZED sem TypeError. |
| C2          | Produto sem estoque                 | in_stock = false          | PRODUCT_OUT_OF_STOCK.               |
| C3          | Quantidade inválida                 | 0, 100, 1.5               | INVALID_QUANTITY.                   |
| C4          | Produto não existe no carrinho      | ID de produto ausente     | ITEM_NOT_FOUND.                     |
| C5          | Fluxo válido                        | Preço 14.15; quantidade 2 | Atualização e total 28.30.          |

## 3.3 Matriz simplificada de rastreabilidade

| **História** | **Critério**                       | **Caso(s) de teste** | **Modalidade**                                            |
|--------------|------------------------------------|----------------------|-----------------------------------------------------------|
| HU-01        | CA-01 — Busca válida e inexistente | CT-01                | Manual, Postman; parte da UI Cypress conforme limitações. |
| HU-01        | CA-02 — Filtros e Out of stock     | CT-02                | Manual; Cypress produto/estoque.                          |
| HU-02        | CA-03 — Cadastro/senha             | CT-03, CT-08         | Postman; manual; não funcional.                           |
| HU-02        | CA-04 — Login válido/inválido      | CT-04, CT-05         | Postman e Cypress; manual.                                |
| HU-03        | CA-05 — Carrinho                   | CT-06, CT-08         | Postman, Cypress e avaliação não funcional.               |
| HU-03        | CA-06 — Limites/checkout           | CT-07                | Manual/exploratório e verificações API de limites.        |

# ETAPA 4 — Automação de Testes

## 4.1 Seleção dos cenários para automação

A seleção considera criticidade, risco, repetibilidade e utilidade para
regressão. Cenários de avaliação visual, heurística e exploração de
estado devem continuar com apoio manual.

| **Caso** | **Automação indicada**                  | **Motivo**                                                                                                |
|----------|-----------------------------------------|-----------------------------------------------------------------------------------------------------------|
| CT-01    | Postman/API; Cypress parcial            | Busca é repetível; o relatório-base descreve limitação do método HTTP QUERY na Home para o proxy Cypress. |
| CT-02    | Manual + Cypress produto/estoque        | Regra de estoque e filtros exige observar interface e bloqueio de compra.                                 |
| CT-03    | Postman/API                             | Cadastro com dados dinâmicos cria massa para autenticação.                                                |
| CT-04    | Postman + Cypress                       | Login/JWT e perfil são críticos e repetíveis.                                                             |
| CT-05    | Postman + Cypress                       | Cenário negativo repetível e importante para segurança não invasiva.                                      |
| CT-06    | Postman + Cypress                       | Carrinho e recálculo têm alto impacto e repetibilidade.                                                   |
| CT-07    | Manual/exploratório + Postman adicional | Limites e exploração demandam investigação; checks API podem ser automatizados após validar a regra.      |
| CT-08    | Manual                                  | Usabilidade, acessibilidade e responsividade demandam avaliação visual/heurística.                        |

## 4.2 Automação de API — Postman/Newman

A coleção exibida nas capturas chama-se “Toolshop - QA Recuperacao”. O
Environment visível no painel é “Toolshop - Local”. O material de
referência menciona variáveis baseUrl, userEmail, userPassword,
accessToken, productId, productPrice e cartId, com captura dinâmica de
token, produto e carrinho. Para comprovar os valores e scripts é
necessário anexar os exports JSON da Collection e Environment.

### Resultado Newman — execução de 17/12/2026

| **Indicador**                  | **Resultado observado** |
|--------------------------------|-------------------------|
| **Total de requisições**       | 35                      |
| **Total de assertions**        | 61                      |
| **Testes com falha no painel** | 7                       |
| **Testes ignorados (skipped)** | 0                       |
| **Iterações**                  | 1                       |
| **Horário visível**            | 17/12/2026 às 09:17:43  |

A tabela “resultado por requisição” separa a coleção em pastas 00 a 05.
As pastas 00–04 constituem a suíte funcional de preparação,
autenticação, catálogo, carrinho e pedido; a pasta 05 foi descrita na
própria coleção como verificações do comportamento esperado que falham
enquanto os defeitos existirem.

### Pastas 00 a 04 — preparação/regressão funcional

| **Grupo**                | **Requisições** | **Métodos / HTTP exibidos**                     | **Assertions aprovadas** |
|--------------------------|-----------------|-------------------------------------------------|--------------------------|
| 00 — Preparação          | 2               | GET 200; GET 200                                | 3/3                      |
| 01 — Autenticação        | 4               | POST 201; POST 200; GET 200; POST 401           | 10/10                    |
| 02 — Catálogo e pesquisa | 2               | GET 200; GET 200                                | 5/5                      |
| 03 — Carrinho            | 5               | POST 201; POST 200; GET 200; POST 422; POST 422 | 10/10                    |
| 04 — Pedido              | 2               | POST 201; POST 401                              | 4/4                      |
| TOTAL                    | 15              | 15 requisições                                  | 32/32                    |

Cenários positivos: cadastro, login válido, consulta de perfil, busca de
produto, criação de carrinho, adição de duas unidades, consulta de item
e emissão de pedido autenticado. Cenários negativos: login com senha
incorreta, pesquisa sem resultado, quantidades 0 e 100 e emissão de
pedido sem autenticação. Os códigos HTTP visíveis nas capturas
correspondem às respostas obtidas; as assertions dessas pastas aparecem
integralmente aprovadas.

<img src="media/image3.png"
style="width:6.45in;height:4.03612in" />

*Figura 3 — Newman: resultado por requisição nas pastas 00 a 04; 15
requisições e 32/32 assertions aprovadas.*

### Pasta 05 — verificações de comportamento associado a defeitos

| **ID de achado** | **Cenário verificado**                                  | **Método / HTTP**       | **Assertions**            |
|------------------|---------------------------------------------------------|-------------------------|---------------------------|
| API-DEF-01       | Somar além de 99 unidades                               | POST / 200              | 0/1                       |
| API-DEF-02       | Produto fora de oferta não deve ter desconto            | GET / 200               | 1/2                       |
| API-DEF-03       | Visitante com cartão-presente inválido                  | POST / 201              | 0/1                       |
| API-DEF-04       | Emitir pedido com carrinho vazio                        | POST / 201              | 0/1                       |
| API-DEF-05       | Reutilizar carrinho já faturado                         | POST / 201              | 0/1                       |
| API-DEF-06       | Atualizar item que não está no carrinho                 | PUT / 200               | 0/1                       |
| API-DEF-07       | Desconto de 5% para Nova York                           | GET / 200               | 1/2                       |
| TOTAL DA PASTA   | 7 verificações principais; 13 requisições de preparação | 20 requisições no total | 22/29 aprovadas; 7 falhas |

A pasta 05 totaliza 20 requisições e 29 assertions: 22 aprovadas e 7
reprovadas. As sete falhas aparecem nos cenários acima. Os códigos
200/201 indicam que a API respondeu com sucesso HTTP, mas a assertion de
regra de negócio não foi satisfeita. A captura não mostra o corpo JSON
nem o texto completo da assertion; por isso, os resultados devem ser
tratados como discrepâncias/indícios que exigem inspeção do payload e
confirmação da regra de negócio antes de formalizar cada defeito.

<img src="media/image4.png"
style="width:6.45in;height:4.20915in" />

*Figura 4 — Newman: pasta 05 com sete verificações cujo resultado de
assertion não foi integralmente aprovado.*

### Consolidação matemática da execução

| **Conjunto**   | **Requisições** | **Assertions totais** | **Aprovadas** | **Falhas** |
|----------------|-----------------|-----------------------|---------------|------------|
| Pastas 00–04   | 15              | 32                    | 32            | 0          |
| Pasta 05       | 20              | 29                    | 22            | 7          |
| Execução total | 35              | 61                    | 54            | 7          |

A taxa global de assertions aprovadas é 54/61 = 88,52%, e a taxa de
assertions falhadas é 7/61 = 11,48%. Essas taxas misturam a suíte
funcional com verificações intencionais de defeitos e, por isso, não
devem ser interpretadas isoladamente como taxa de aprovação do produto.
Para avaliar o fluxo funcional principal, a leitura mais adequada é: 15
requisições e 32/32 assertions aprovadas nas pastas 00–04.

<img src="media/image5.png"
style="width:6.45in;height:4.33359in" />

*Figura 5 — Painel de execução Newman: 35 requisições, 61 assertions, 7
testes com falha, 0 ignorados; uma iteração em 17/12/2026 às 09:17:43.*

## 4.3 Automação de interface — Cypress

O relatório de referência descreve Cypress 14.5.4, três specs
organizadas por funcionalidade e cinco cenários: autenticação válida
(1), login inválido (1), carrinho (1), detalhe de produto em estoque (1)
e bloqueio de compra de produto Out of stock (1). O material informa que
os testes usam interações de interface, interceptação de API e
assertions de URL, status, mensagens e cálculos.

| **Spec / funcionalidade**  | **Cenário**                                                    | **Resultado no relatório de referência**                                                         |
|----------------------------|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| auth.cy.js — F2            | Login inválido; login válido e acesso à conta.                 | 2/2 aprovados na execução principal.                                                             |
| cart.cy.js — F3            | Adicionar, mudar quantidade 1→2, validar US\$ 28,30 e remover. | Aprovado na execução principal; uma falha intermitente na regressão foi posteriormente relatada. |
| catalog-product.cy.js — F1 | Detalhe de produto em estoque; bloqueio de Out of stock.       | 2/2 aprovados na execução principal.                                                             |

Execução principal reportada: 5/5 cenários aprovados, 3/3 specs.
Regressão reportada: 4/5 cenários aprovados e uma falha intermitente em
cart.cy.js, na qual o total permaneceu em US\$ 14,15 após alteração da
quantidade, apesar de resposta PUT 200. O material também relata
incompatibilidade do proxy Cypress com método HTTP QUERY usado na Home;
a pesquisa foi coberta manualmente e via API. O projeto e os screenshots
Cypress não foram anexados nesta entrega, portanto essa seção permanece
apoiada no registro textual de referência.

## 4.4 Artefatos de automação exigidos e disponibilidade

| **Artefato obrigatório** | **Situação no material recebido**                                    | **Ação para entrega final**                                                    |
|--------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------------------|
| Collection Postman JSON  | Nome referenciado no relatório, mas arquivo não anexado.             | Exportar e anexar toolshop-api.postman_collection.json.                        |
| Environment JSON         | Nome referenciado; screenshot mostra Environment “Toolshop - Local”. | Exportar e anexar toolshop-local.postman_environment.json, removendo segredos. |
| Evidência Newman         | Três capturas do Runner fornecidas.                                  | Anexar também CLI/JSON report completo para verificar payloads e assertions.   |
| Projeto Cypress          | Código e specs descritos, mas não anexados.                          | Anexar package.json, cypress.config.js, specs, support e instruções.           |
| Evidências Cypress       | Descritas por caminho de arquivo, mas não anexadas.                  | Incluir screenshots/logs da execução e da regressão.                           |
| Link GitHub              | Não foi fornecido um URL de repositório nesta conversa.              | Inserir URL real após conferir que os artefatos estão commitados.              |

# ETAPA 5 — Gestão de Defeitos, Regressão, Métricas e Quality Gate

## 5.1 Rodada de regressão

| **Suíte**                                             | **Resultado**                                                     | **Observação**                                                                                          |
|-------------------------------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Postman/Newman — captura 17/12/2026                   | 35 requisições; 61 assertions; 54 aprovadas; 7 falhas; 0 skipped. | 15 requisições nas pastas 00–04 com 32/32 assertions aprovadas; pasta 05 com 7 falhas de regra/negócio. |
| Cypress — execução principal (registro de referência) | 5/5 cenários aprovados; 3/3 specs.                                | Resultado descrito no relatório de referência; arquivos não anexados.                                   |
| Cypress — regressão (registro de referência)          | 4/5 cenários aprovados; 1 falha intermitente.                     | Falha no carrinho: total não atualizou de modo determinístico após PUT 200.                             |

## 5.2 Achados de API a partir da pasta 05 do Newman

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>COMO INTERPRETAR AS FALHAS</strong></p>
<p>Os resultados abaixo são evidências de assertions não atendidas. O
screenshot revela o nome da verificação, o método, o status HTTP e o
número de assertions aprovadas, mas não revela endpoint completo, corpo
da resposta nem a expressão de assertion que falhou. Assim, cada item é
registrado como achado/defeito candidato, com severidade preliminar e
necessidade de validação do contrato de negócio.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

| **ID**     | **Achado observado**                                 | **HTTP e assertion** | **Impacto / severidade preliminar**                                                                      |
|------------|------------------------------------------------------|----------------------|----------------------------------------------------------------------------------------------------------|
| API-DEF-01 | Acúmulo de itens além de 99 unidades.                | POST 200; 0/1.       | Risco de ultrapassar limite de quantidade/estoque; Alta (P1), confirmar regra de soma.                   |
| API-DEF-02 | Produto fora de oferta deveria não receber desconto. | GET 200; 1/2.        | Possível cálculo promocional indevido; Média (P2), validar política comercial.                           |
| API-DEF-03 | Visitante envia pedido com cartão-presente inválido. | POST 201; 0/1.       | Possível aceite indevido de pagamento/pedido; Crítica (P1), confirmar autenticação e regra de gift card. |
| API-DEF-04 | Pedido com carrinho vazio.                           | POST 201; 0/1.       | Possível criação de pedido sem itens; Crítica (P1), risco de integridade.                                |
| API-DEF-05 | Reutilização de carrinho já faturado.                | POST 201; 0/1.       | Possível duplicidade de faturamento/pedido; Alta (P1).                                                   |
| API-DEF-06 | Atualização de item que não está no carrinho.        | PUT 200; 0/1.        | Possível sucesso falso ou inconsistência de estado; Média (P2).                                          |
| API-DEF-07 | Regra de desconto de 5% para Nova York.              | GET 200; 1/2.        | Possível divergência em regra regional; Média (P2), confirmar tabela de preços/regra formal.             |

As severidades acima são propostas pelo QA e devem ser confirmadas. Para
transformar cada achado em defeito formal, devem ser anexados:
endpoint/URL, corpo da requisição, response body, assertion exata,
passos completos e regra de negócio aprovada. Nos casos de desconto, a
expectativa pode ser apenas hipótese caso não exista política comercial
formal.

## 5.3 Achados adicionais registrados no relatório de referência

| **ID consolidado** | **Descrição resumida**                                                                                                                   | **Impacto / severidade reportada**                       | **Situação documental**                                                                               |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| UI-DEF-01          | Quantidade 0 no checkout provoca HTTP 500 e divergência entre subtotal, total e badge; quantidade 100 retorna 422 com mensagem enganosa. | Crítica / Média (registros distintos no relatório-base). | Descrito no relatório de referência; screenshot/log original não anexado.                             |
| UI-DEF-02          | TypeError ao ler cart_items nulo e atualização intermitente do total após PUT 200.                                                       | Alta.                                                    | Descrito no relatório de referência; console/log Cypress não anexados.                                |
| UI-DEF-03          | Overflow horizontal, sobreposição de botões flutuantes e lacunas de ARIA em mobile/cadastro.                                             | Média.                                                   | Descrito no relatório de referência; imagem mobile citada, mas não anexada.                           |
| DOC-DEF-01         | Inconsistências de versão, dados residuais e lacunas na documentação OpenAPI.                                                            | Baixa.                                                   | Derivado da revisão estática do relatório de referência; trechos Swagger não anexados como evidência. |

Os identificadores UI-DEF/DOC-DEF foram separados dos API-DEF para
evitar colisão com os IDs do relatório anterior e porque os conjuntos de
evidências são diferentes. Os achados de quantidade podem ter relação
com API-DEF-01, mas não foram automaticamente fundidos: os caminhos de
API e as condições testadas precisam ser comparados antes de declarar
que representam o mesmo defeito.

## 5.4 Estratégia de reteste e regressão pós-correção

| **Achado**                           | **Reteste direcionado**                                                                                                                                       | **Regressão complementar**                                                                    |
|--------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| API-DEF-01 / UI-DEF-01               | Repetir adições acumuladas até 99 e acima de 99; testar 0, 1, 99 e 100 na atualização; confirmar HTTP e consistência de totais.                               | Reexecutar CT-06 e CT-07; incluir casos de quantidade individual e acumulada.                 |
| API-DEF-02 / API-DEF-07              | Solicitar regra promocional aprovada; validar produto fora de oferta e localização Nova York com dados e payloads controlados.                                | Repetir cálculo para outras regiões/produtos e conferir que não há regressões na lista/preço. |
| API-DEF-03 / API-DEF-04 / API-DEF-05 | Repetir emissão do pedido sem autenticação, com gift card inválido, carrinho vazio e carrinho já faturado; verificar bloqueio e ausência de fatura duplicada. | Reexecutar CP08/CN05 e cenários de integridade de pedido.                                     |
| API-DEF-06                           | Atualizar item inexistente e verificar erro explícito, estado do carrinho e ausência de mutação não autorizada.                                               | Reexecutar inclusão, consulta, atualização e remoção de item existente.                       |
| UI-DEF-02                            | Monitorar console e estado de cart_items; repetir fluxo do checkout várias vezes para avaliar intermitência.                                                  | Executar Cypress cart.cy.js em múltiplas iterações, confirmando total determinístico.         |
| UI-DEF-03                            | Retestar em 390×844; conferir overflow, sobreposição e atributos aria-label/aria-required.                                                                    | Executar CT-08 em mobile e desktop após correção.                                             |
| DOC-DEF-01                           | Revisar versão exibida, limpeza de dados de teste e aderência dos schemas OpenAPI aos retornos reais.                                                         | Executar validação de contrato Postman e revisar documentação após cada alteração.            |

## 5.5 Métricas

### Métricas da suíte de oito casos (conforme relatório de referência)

| **Indicador**               | **Valor registrado**   | **Observação**                                                                                                            |
|-----------------------------|------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Testes planejados           | 8                      | CT-01 a CT-08.                                                                                                            |
| Testes executados           | 8                      | O relatório-base informa 5 manuais e validação automatizada dos demais; nem todas as evidências originais foram anexadas. |
| Testes aprovados            | 6                      | Segundo classificação do relatório-base.                                                                                  |
| Testes reprovados           | 2                      | CT-07 e CT-08, conforme registro do relatório-base.                                                                       |
| Bloqueados / não executados | 0                      | Número declarado no relatório-base.                                                                                       |
| Taxa de aprovação           | 75,0%                  | 6/8 × 100.                                                                                                                |
| Taxa de falha               | 25,0%                  | 2/8 × 100.                                                                                                                |
| Automatizados               | Separar por ferramenta | Não somar requisições, assertions e cenários UI como uma única unidade.                                                   |

### Métricas Newman — execução de 17/12/2026

| **Indicador**                         | **Valor**      |
|---------------------------------------|----------------|
| Requisições executadas                | 35             |
| Assertions totais                     | 61             |
| Assertions aprovadas                  | 54             |
| Assertions falhadas                   | 7              |
| Skipped                               | 0              |
| Assertions aprovadas nas pastas 00–04 | 32/32          |
| Assertions aprovadas na pasta 05      | 22/29          |
| Taxa global de assertions aprovadas   | 88,52% (54/61) |
| Taxa global de assertions falhadas    | 11,48% (7/61)  |

### Métricas Cypress — conforme relatório de referência

| **Indicador** | **Execução principal** | **Regressão**                               |
|---------------|------------------------|---------------------------------------------|
| Specs         | 3/3 aprovadas          | 3 specs executadas                          |
| Cenários      | 5/5 aprovados          | 4/5 aprovados                               |
| Falhas        | 0                      | 1 falha intermitente no cenário de carrinho |

As métricas das três fontes não devem ser somadas diretamente: “casos de
teste”, “requisições HTTP”, “assertions” e “cenários Cypress” são
unidades diferentes. O conjunto Newman de 35 requisições é a execução
mais recente comprovada por captura e substitui os números antigos de 9
requisições/19 assertions como métrica da coleção atual.

### Quantidade de achados por severidade (avaliação preliminar)

| **Severidade preliminar** | **Quantidade** | **Observação**                                                                                  |
|---------------------------|----------------|-------------------------------------------------------------------------------------------------|
| Crítica                   | 2              | API-DEF-03 e API-DEF-04; confirmar regra e payload.                                             |
| Alta                      | 2              | API-DEF-01 e API-DEF-05; confirmar regra e contexto.                                            |
| Média                     | 3              | API-DEF-02, API-DEF-06 e API-DEF-07; validar regra comercial/contrato.                          |
| Baixa                     | 0              | Os achados documentais anteriores são classificados separadamente como baixos.                  |
| Total de API-DEF          | 7              | São sete cenários com assertion falhada, não sete defeitos já confirmados pelo desenvolvimento. |

## 5.6 Princípios de teste de software aplicados

**1. Testes demonstram a presença de defeitos, não a ausência.** Embora
as pastas 00–04 tenham 32/32 assertions aprovadas, a pasta 05 revelou
sete assertions falhadas. A aprovação de um conjunto de fluxos não prova
que todo o produto esteja livre de defeitos.

**2. Teste exaustivo é impossível.** Não é viável verificar todas as
combinações de produtos, filtros, senhas, quantidades, promoções e
formas de pagamento. Por isso, foram priorizados riscos, classes de
equivalência e valores-limite.

**3. Teste antecipado reduz custo de correção.** A revisão estática de
histórias, critérios e OpenAPI identificou ambiguidades antes da
execução dinâmica, orientando os cenários de API e interface.

**4. Agrupamento de defeitos.** Os achados concentram-se em carrinho,
checkout e pedidos, indicando que essa área merece maior intensidade de
teste e regressão.

## 5.7 Parecer final de qualidade — Quality Gate

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>DECISÃO: NO-GO PROVISÓRIO</strong></p>
<p>Não recomendar a liberação enquanto as sete assertions falhadas na
pasta 05 não forem esclarecidas, as regras de negócio forem confirmadas
e os casos críticos forem retestados. A decisão é conservadora porque os
cenários envolvem limite de quantidade, validação de gift card, emissão
de pedido sem carrinho e reutilização de carrinho faturado. Se a
inspeção dos payloads demonstrar que alguma expectativa não corresponde
a regra aprovada, o achado deve ser reclassificado; a decisão final
deverá ser reavaliada após correção e regressão.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### Fundamentação

- Aspectos favoráveis: as 15 requisições das pastas 00–04 passaram com
  32/32 assertions aprovadas, cobrindo preparação, autenticação,
  catálogo, carrinho e emissão de pedido.

- Bloqueadores: sete assertions falhadas em cenários de regra de
  negócio, incluindo pedido com carrinho vazio, pedido com gift card
  inválido, reutilização de carrinho faturado e atualização de item
  ausente.

- Riscos adicionais: falha intermitente relatada no recálculo do
  carrinho no Cypress e problemas de usabilidade/responsividade
  descritos no relatório de referência.

# ANEXOS — Registro das evidências fornecidas

## Anexo A — Evidências visuais da interface (F1)

As imagens a seguir foram fornecidas durante a exploração da plataforma.
Elas documentam visualmente a pesquisa por Pliers e o estado vazio do
catálogo. A segunda captura não mostra o texto de pesquisa utilizado.

<img src="media/image1.png"
style="width:6.45in;height:3.3825in" />

*EVI-UI-01 — Pesquisa por “Pliers”; a interface informa quatro produtos
encontrados.*

<img src="media/image2.png"
style="width:6.45in;height:3.35474in" />

*EVI-UI-02 — Estado vazio do catálogo; mensagem “There are no products
found.”*

## Anexo B — Evidências Newman (API)

As capturas foram apresentadas em 17/12/2026. A primeira contém os
resultados por requisição das pastas funcionais; a segunda contém os
checks da pasta de defeitos; a terceira é o painel de resumo da
execução.

<img src="media/image3.png"
style="width:6.45in;height:4.03612in" />

*EVI-API-01 — Resultado por requisição nas pastas 00 a 04.*

<img src="media/image4.png"
style="width:6.45in;height:4.20915in" />

*EVI-API-02 — Resultado dos checks da pasta 05 — Defeitos.*

<img src="media/image5.png"
style="width:6.45in;height:4.33359in" />

*EVI-API-03 — Resumo Newman: 35 requisições, 61 assertions, 7 falhas, 0
skipped.*

## Anexo C — Itens necessários para completar a entrega

| **Item**                                       | **Situação atual**                                                                | **Próxima ação**                                                   |
|------------------------------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------|
| Collection Postman (.json)                     | Referenciada no relatório-base; não anexada.                                      | Exportar arquivo real e conferir requests/scripts.                 |
| Environment Postman (.json)                    | Environment “Toolshop - Local” aparece na captura; export não anexado.            | Exportar, revisar variáveis e remover tokens/segredos.             |
| Relatório bruto Newman                         | Capturas anexadas; arquivo JSON/CLI não anexado.                                  | Exportar JSON ou log para inspecionar bodies/assertions.           |
| Projeto Cypress                                | Specs e versão descritas no relatório-base; código não anexado.                   | Anexar projeto executável com package.json e config.               |
| Evidências manuais CT-02, CT-05, CT-07 e CT-08 | Resultados descritos em arquivo de referência; capturas individuais não anexadas. | Anexar imagens/logs originais, com passos e dados de teste.        |
| Link do repositório GitHub                     | Não fornecido.                                                                    | Inserir link real após validar estrutura e instruções de execução. |

## Referências

- Practice Software Testing — aplicação Toolshop Demo:
  https://practicesoftwaretesting.com/

- Toolshop API — documentação Swagger/OpenAPI:
  https://api.practicesoftwaretesting.com/api/documentation

- RELATORIO-FINAL-QA.md — material de referência fornecido para
  consolidação das cinco etapas.

- CONTEUDO-FALTANTE-AMIGO-ETAPAS-2-A-5.md — material complementar
  fornecido, com correspondência de identificadores e conteúdo das
  Etapas 2 a 5.

- Capturas fornecidas pelo usuário: image(1).png, image(2).png,
  image(3).png, image(4).png e image(5).png.
