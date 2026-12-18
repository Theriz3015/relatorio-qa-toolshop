# Relatório Final de QA — Toolshop (Practice Software Testing)

Relatório técnico de **Avaliação de Qualidade de Software** do [Practice Software Testing — Toolshop Demo](https://practicesoftwaretesting.com/), produzido para a disciplina **Verificação e Validação de Software** (TADS040 — Análise e Desenvolvimento de Sistemas, Faculdade Senac Pernambuco).

📄 **Documento original:** [`Relatorio_Final_QA_Toolshop_17-12-2026.docx`](Relatorio_Final_QA_Toolshop_17-12-2026.docx)
📝 **Versão para leitura no GitHub:** [`RELATORIO.md`](RELATORIO.md)

## Escopo

Três áreas priorizadas do Toolshop:

- Catálogo e pesquisa (busca, ordenação, filtros)
- Cadastro e autenticação (política de senha, login, JWT)
- Carrinho e checkout (quantidades, limites, integridade do pedido)

## Conteúdo do relatório

| Etapa | Tema |
|---|---|
| 1 | Análise do produto, histórias de usuário, critérios de aceitação (BDD/Gherkin), riscos, revisão estática e V&V |
| 2 | Plano e estratégia de testes (ambiente, papéis, níveis, tipos, critérios de entrada/saída) |
| 3 | Especificação e execução manual de 8 casos de teste, proposta de caixa-branca e matriz de rastreabilidade |
| 4 | Automação de testes — API com Postman/Newman e interface com Cypress |
| 5 | Gestão de defeitos, regressão, métricas e Quality Gate |

## Destaques

- **Newman (17/12/2026):** 35 requisições, 61 assertions, 7 falhas — todas na pasta *05 — Defeitos*; pastas 00 a 04 com 32/32 assertions aprovadas.
- **Cypress:** suíte com 5 cenários de interface.
- **Parecer:** **NO-GO provisório** para liberação no escopo avaliado, até a confirmação das regras de negócio e o reteste dos achados críticos de carrinho/pedido.

## Ferramentas

Postman · Newman · Cypress · Gherkin/BDD · OpenAPI (Toolshop API 5.0.0)

## Data

Consolidação em 17 de dezembro de 2026.

> Ambiente público de demonstração — resultados limitados ao escopo e às evidências descritas no relatório.
