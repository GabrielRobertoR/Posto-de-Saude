# ADR-003 — Aplicativo Flutter com dados em memória

**Status:** Aceito · **Data:** 25/11/2026 (registrado em 01/12/2026) · **Decisores:** os quatro integrantes do grupo
**Atributos de qualidade:** portabilidade, usabilidade, manutenibilidade
**Substitui:** a proposta de tecnologias da seção 3 e a estrutura em camadas do ADR-001, descritas no documento Arquitetura de Software - Meu Postinho.docx

## Decisão

O Meu Postinho é um **aplicativo Flutter** publicado para Android e Web. Os dados são mantidos em memória pelo próprio aplicativo (RES-03).

## Consequências

**Positivas:**

- Um único código para celular e navegador (RNF-14).
- O app roda sem instalar nem configurar servidor.
- A interface pode ser testada com flutter test (RNF-13).

**Negativas:**

- Ao fechar o app, os cadastros e agendamentos novos são perdidos, e cada aparelho tem os seus próprios dados (RES-03). Por isso RNF-02 e RNF-03 não se aplicam a esta versão.
- Todo o código está em um único arquivo, lib/main.dart. Para atender RNF-12, ele deve ser dividido em arquivos por tela.
