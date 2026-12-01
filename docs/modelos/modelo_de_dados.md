# Modelo de dados — Meu Postinho

O projeto **não usa banco de dados**: os dados ficam em memória, na classe AppData de lib/main.dart, e voltam aos valores de exemplo quando o app é fechado. Como o app tem uma única conta (AppData.usuario), os agendamentos e remédios não guardam a qual usuário pertencem.

## Dicionário de dados

| Classe | Campo | Tipo | Regra (onde é validada) |
|---|---|---|---|
| **Usuario** | nome | String | Obrigatório (cadastro) |
| | cpf | String | 11 números |
| | nascimento | String | DD/MM/AAAA, escolhida no calendário |
| | sus | String | 15 números |
| | telefone | String | 10 ou 11 números |
| | email | String | Deve conter "@" e "."; no login, maiúsculas e minúsculas não fazem diferença |
| | senha | String | Mínimo de 6 caracteres e igual à confirmação |
| **Agendamento** | medico | String (final) | AppData.medicos[especialidade] |
| | especialidade | String (final) | Um dos valores de AppData.especialidades |
| | data | String (final) | dataPorExtenso(dia, hora), por exemplo "11 de Nov - 08:00" |
| | status | String | "Pendente", "Confirmada" ou "Cancelada"; todo agendamento novo nasce "Pendente" |
| **Remedio** | nome, dose, hora | String (final) | Texto livre; a hora no formato HH:MM |
| | tomado | bool | Alterna a cada toque na tela Medicamentos |
| **Aviso** | titulo, quando, texto | String (final) | Lista constante |

## AppData (variáveis estáticas)

| Variável | Tipo | Conteúdo inicial |
|---|---|---|
| usuario | Usuario | 1 usuário de exemplo; o cadastro substitui esse usuário |
| agendamentos | List\<Agendamento\> | 3 agendamentos; o app inclui novos e muda o status |
| remedios | List\<Remedio\> | 3 remédios |
| avisos | List\<Aviso\> (const) | 4 avisos |
| especialidades | List\<String\> (const) | 6 especialidades |
| dias / horarios | List\<String\> (const) | 5 dias e 6 horários, as opções do agendamento |
| medicos | Map\<String, String\> (const) | Especialidade → nome do profissional |

Os dados da unidade (endereço e telefone) são constantes da classe UnidadePage.
