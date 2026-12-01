# Matriz de rastreabilidade — requisitos × modelagem × implementação

Esta matriz completa a do PDF (requisito → história → teste) com as colunas de modelagem e implementação.

**Modelagem:** UC = caso de uso do diagrama 01 · 02 = caso de uso textual · 03 = modelo de domínio · 04 = sequência · 05 = estados · 06 = modelo de dados
**Implementação:** lib/main.dart
**Status:** ✅ implementado · ⬜ não implementado

| Requisito | História | Modelagem | Implementação | Casos de teste | Status |
|---|---|---|---|---|---|
| RF-01 Agendar consulta | US-01 | UC1, UC7 · 03 (Medico, DisponibilidadeMedica) · 06 (Agendamento) | AgendarPage._confirmar | CT-01 a CT-05 | ✅ |
| RF-02 Controle de estoque | US-02 | UC8 · 03 (EstoqueMedicamento`) · 04 · 05 | — | CT-06 | ⬜ |
| RF-03 Consulta de medicamento | US-03 | UC3 · 02 · 05 · 03 (Medicamento) | — (a tela "Medicamentos" é um lembrete de remédios do dia) | CT-07 | ⬜ |
| RF-04 Localização do medicamento | US-04 | UC3 · 03 (UnidadeSaude, EstoqueMedicamento) | — | CT-08 | ⬜ |
| RF-05 Registro de retirada | US-05 | — (não há caso de uso) | — | CT-09, CT-10 | ⬜ |
| RF-06 Confirmação | US-06 | — (não há caso de uso) | — | CT-11 | ⬜ |
| RF-07 Cancelamento | US-07 | — (não há caso de uso) · 06 (Agendamento.status) | MeusAgendamentosPage._cancelar | CT-12 a CT-14 | ✅ |
| RF-08 Histórico | US-08 | — (não há caso de uso) · 06 (AppData.agendamentos) |MeusAgendamentosPage | CT-15, CT-16 | ✅ |
| RNF-01 Desempenho | US-01 a US-03 | — | Operações em memória | CT-28 | ✅ |
| RNF-04 Segurança | US-08 | — | — | CT-16 | ⬜ |
| RNF-05 Usabilidade | US-01, US-07 | — | Fluxo de agendamento, diálogo confirmar() | CT-31, CT-32 | ✅ |
| RNF-06 Manutenibilidade | — | — | lib/main.dart (1.964 linhas), analysis_options.yaml | CT-33, CT-34 | ⬜ DEF-09, DEF-11 |
| RNF-07 Portabilidade | — | — | Pastas android/ e web/ | CT-35 | ✅ |
| RD-01 / RD-02 Receita | US-05 | — | — | CT-09 | ⬜ |
| RN-02 Horário único | US-01 | 06 (Agendamento) | Não implementado | CT-03 | ⬜ |
| RN-03 Datas futuras | US-01 | 06 (AppData.dias) | Não implementado | CT-04 | ⬜ |
| RN-10 Validações do cadastro | — | 06 (Usuario) | CadastroDadosPage, CadastroContatoPage, CadastroSenhaPage | CT-17 a CT-24 | ✅ |
| RN-11 Exige login | US-01, US-07, US-08 | 06 (Usuario) | LoginPage._entrar | CT-25 a CT-27 | ✅ |
