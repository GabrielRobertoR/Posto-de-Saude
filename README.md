# Meu Postinho

# Sistema para Clínicas de Saúde

O nosso projeto é um sistema para clínicas e postos de saúde, com o objetivo de facilitar a organização dos atendimentos e o acesso dos pacientes aos serviços.

O sistema terá três funcionalidades principais: controle de estoque de medicamentos e produtos, agendamento de consultas e controle de acesso para retirada de medicamentos.

Além disso, o paciente poderá consultar um medicamento pelo aplicativo e verificar em quais postos de saúde ele está disponível, facilitando a busca e evitando deslocamentos desnecessários.

A nossa proposta é tornar o atendimento mais organizado, prático e eficiente tanto para os pacientes quanto para os profissionais de saúde.

DESIGN FIGMA - https://www.figma.com/design/4RWoOzjsrPfL7rIPMRmffR/Posto-de-Sa%C3%BAde?node-id=9-2&t=DiXoBlTW6R1TKMte-1

## Integrantes

- Gabriela Assis Xavier
- João Lucas Barbosa dos Santos
- Gabriel Roberto Ribeiro da Silva
- Jackelyne Ingles dos Santos

## Tecnologia

O app é feito em **Flutter** (Android e Web) e **não usa banco de dados**: os dados ficam em memória (`AppData`). O documento de arquitetura propôs React, Node.js e PostgreSQL, mas essa proposta não foi adotada.

## Como executar

Pré-requisito: [Flutter SDK](https://docs.flutter.dev/get-started/install) (canal *stable*).

```bash
flutter pub get
flutter run -d chrome     # navegador
flutter run               # Android (emulador ou aparelho)
```

Usuário de teste: `gabriel@email.com` · senha `123456`.

## Índice de artefatos

| Artefato | Onde está |
|---|---|
| Requisitos funcionais e não funcionais, requisito de domínio, histórias, MoSCoW e matriz v1 | [`docs/ESPECIFICAÇÃO DE REQUISITOS — SISTEMA PARA  POSTOS DE SAÚDE.pdf`](<docs/ESPECIFICAÇÃO DE REQUISITOS — SISTEMA PARA  POSTOS DE SAÚDE.pdf>) |
| Matriz de rastreabilidade (requisitos × modelagem × implementação) | [`docs/requisitos/matriz_de_rastreabilidade.md`](docs/requisitos/matriz_de_rastreabilidade.md) |
| Arquitetura (atributos de qualidade, C4, ADR-001) | [`docs/Arquitetura de Software - Meu Postinho.docx`](<docs/Arquitetura de Software - Meu Postinho.docx>) |
| Diagramas UML (casos de uso, caso de uso textual, classes, sequência, estados) | [`docs/modelos/`](docs/modelos/) (`01` a `05`) e as imagens em `docs/modelos/imagens geradas/` |
| Modelo de dados | [`docs/modelos/06_modelo_de_dados.puml`](docs/modelos/06_modelo_de_dados.puml) · [`docs/modelos/06_modelo_de_dados.md`](docs/modelos/06_modelo_de_dados.md) |
| Código-fonte | [`lib/main.dart`](lib/main.dart) |
