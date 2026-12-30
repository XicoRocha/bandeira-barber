# Documento 17: Requisitos funcionais

Entrega E6 (13/12/2026). Corresponde à secção 2.6 do relatório.

Os requisitos funcionais saem das User Stories do documento 16. Cada requisito diz o que o sistema deve fazer, sem dizer como, e indica a User Story de onde vem; a prioridade (MoSCoW) é a dessa User Story. Os requisitos não funcionais estão no documento 18. A ligação de cada requisito aos casos de uso (documento 19) e aos casos de teste (documento 23) fica na matriz de rastreabilidade (documento 26).

Papéis: **cliente** (sem conta), **barbeiro** (com conta, vê e altera só a sua agenda) e **proprietário** (com conta, vê tudo e altera as definições).

## 1. Requisitos

### Marcação online (EP1)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF01 | O sistema deve mostrar ao cliente os serviços ativos, com o nome, o preço e a duração. | US01 | M |
| RF02 | O sistema deve calcular as horas livres de um barbeiro para um serviço e um dia, mostrando só as horas em que a duração completa do serviço cabe no horário do barbeiro, fora de folgas e bloqueios e sem sobreposição com outras marcações ativas. As horas são propostas de 15 em 15 minutos, a partir do início de cada bloco do horário (passo definido pelo proprietário). | US02 | M |
| RF03 | O sistema deve permitir escolher «qualquer barbeiro», mostrar as horas em que pelo menos um barbeiro está livre e atribuir a marcação a um barbeiro livre nessa hora. | US02 | M |
| RF04 | O sistema deve criar a marcação só com o nome e um número de telemóvel válido (português, ou estrangeiro em formato internacional; não aceita números fixos), sem conta nem palavra-passe, e mostrar ao cliente o resumo da marcação (serviço, barbeiro, dia e hora). | US03 | M |
| RF05 | O sistema deve impedir que duas marcações ativas se sobreponham para o mesmo barbeiro, mesmo quando são confirmadas ao mesmo tempo, e avisar o cliente cuja marcação não foi criada. | US04 | M |

### Cancelar e reagendar (EP2)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF06 | O sistema deve gerar para cada marcação uma ligação pessoal que permite ao cliente consultá-la, cancelá-la e reagendá-la. | US05, US06, US08 | M |
| RF07 | O sistema deve permitir cancelar uma marcação futura a partir da ligação pessoal, libertando de imediato a hora e mostrando a alteração na agenda do barbeiro. | US05 | M |
| RF08 | O sistema deve permitir reagendar uma marcação futura para outra hora livre a partir da ligação pessoal, libertar a hora antiga, enviar uma nova confirmação e registar a alteração como reagendamento. | US06 | M |
| RF09 | O sistema deve permitir ao proprietário definir um limite de horas antes da marcação a partir do qual o cliente já não pode cancelar nem reagendar online, mostrando nesse caso o telefone da barbearia. | US07 | S |
| RF32 | O sistema deve permitir, na confirmação e na ligação pessoal, adicionar a marcação ao calendário do cliente, com um ficheiro de calendário (.ics) que abre no Google Calendar e no calendário do iPhone, com o serviço, o barbeiro, a hora e a morada (acrescentado a 30/12/2026, validação do proprietário). | US29 | S |

### Confirmação e lembretes (EP3)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF10 | O sistema deve mostrar a confirmação no ecrã quando a marcação é criada online e enviá-la por email quando o cliente deu email, com o serviço, o barbeiro, o dia, a hora e a ligação pessoal. Nas marcações feitas pelos barbeiros, só envia confirmação por SMS se o proprietário o ativar. A ligação pessoal segue sempre no lembrete por SMS. Se a marcação for criada depois do momento desse lembrete (por exemplo, no próprio dia), a confirmação sai logo por SMS, com a ligação pessoal, em vez do lembrete, para que nenhum cliente fique sem a ligação (revisto a 20/12/2026, documento 21, secção 3.3, e a 30/12/2026, parecer da E7). | US08 | M |
| RF11 | O sistema deve permitir ao proprietário escrever o texto da confirmação e de cada lembrete com campos automáticos (nome do cliente, dia, hora, barbeiro, serviço e ligação), mostrar uma pré-visualização com o número de caracteres e de SMS e recusar campos desconhecidos. | US09 | M |
| RF12 | O sistema deve permitir definir um ou mais lembretes com a antecedência de cada um e enviá-los só às marcações ativas, sem enviar um lembrete cujo momento já passou quando a marcação foi criada. | US10 | M |
| RF13 | O sistema deve permitir ao proprietário escolher o canal (SMS ou email) por tipo de mensagem e por lembrete e, quando o canal escolhido não está disponível para um cliente, usar o outro canal ativo (revisto a 20/12/2026, documento 21). | US11 | S |

### Agenda e marcações feitas pelos barbeiros (EP4)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF14 | O sistema deve mostrar a agenda do dia por ordem de hora, com o cliente e o serviço de cada marcação: a de cada barbeiro ao próprio e a de todos ao proprietário. | US12 | M |
| RF15 | O sistema deve permitir ao barbeiro registar uma marcação numa hora livre com o nome, o telemóvel e a origem (telefone, mensagem, balcão ou sem marcação). | US13 | M |
| RF16 | O sistema deve permitir marcar cada marcação passada como concluída ou falta e destacar, no fim do dia, as marcações sem estado. | US14 | M |
| RF17 | O sistema deve permitir ao barbeiro reagendar uma marcação a pedido do cliente (por telefone ou ao balcão) ou quando o atraso do cliente passa o limite definido pelo proprietário (20 minutos por omissão). A marcação conta como reagendamento, e não como cancelamento nem como falta (revisto a 29/12/2026, parecer da E7). | US15 | S |

### Configuração do negócio (EP5)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF18 | O sistema deve permitir ao proprietário criar, editar e desativar serviços (nome, preço e duração), mantendo as marcações já feitas de serviços desativados. | US16 | M |
| RF19 | O sistema deve permitir definir o horário semanal de cada barbeiro, as folgas e os bloqueios e, quando um bloqueio coincide com marcações, avisar e listar as marcações afetadas sem as apagar. | US17 | M |
| RF20 | O sistema deve permitir ao proprietário criar, desativar e reativar contas de barbeiro, que só dão acesso à agenda do próprio. | US18 | M |
| RF31 | O sistema deve permitir aos barbeiros e ao proprietário iniciar e terminar sessão com email e palavra-passe e recuperar a palavra-passe por uma ligação enviada por email, de uso único e válida durante 1 hora. Terminar sessão invalida a sessão no servidor (acrescentado a 29/12/2026, parecer da E7). | US28 | M |

### Página da barbearia (EP6)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF21 | O sistema deve permitir ao proprietário carregar o logótipo e as fotografias e escolher as cores da página pública, avisando quando o contraste entre texto e fundo é insuficiente. | US19 | M |
| RF22 | O sistema deve permitir ao proprietário editar os textos da página pública (apresentação, morada, horário e contactos), exigindo a morada e o telefone. | US20 | M |

### Indicadores (EP7)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF23 | O sistema deve calcular, por semana, por barbeiro e para a barbearia, a taxa de ocupação, a taxa de cancelamento, a taxa de reagendamento e a taxa de faltas, com as fórmulas da secção 2, e compará-las com a semana anterior. | US21 | M |
| RF24 | O sistema deve permitir ao proprietário definir uma meta de ocupação e mostrar a diferença, em pontos percentuais, entre a ocupação da semana e a meta. | US22 | S |
| RF25 | O sistema deve mostrar, para um período, a percentagem de marcações por origem (online ou feitas pelos barbeiros, por tipo). | US23 | S |
| RF26 | O sistema deve calcular a taxa de vagas reocupadas: a parte do tempo cancelado que voltou a ser marcado. | US21 (hipóteses H1 e H3 do documento 14) | S |

### Cliente e dados pessoais (EP8)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF27 | O sistema deve mostrar, ao abrir uma marcação, o número de marcações, faltas e cancelamentos anteriores do cliente, identificado pelo telemóvel. | US24 | S |
| RF28 | O sistema deve, ao apagar um cliente, eliminar o nome, o telemóvel, o email e as notas, apagar o destino e o texto das mensagens desse cliente na fila de envio e manter as marcações passadas sem dados pessoais, para que continuem a contar nos indicadores. As cópias de segurança que ainda tenham esses dados são substituídas no prazo de 30 dias (proposta) e, se alguma for reposta, o apagamento é aplicado de novo (revisto a 29/12/2026). | US25 | S |
| RF29 | O sistema deve permitir ao proprietário executar um pedido de apagamento dos dados de um cliente, como em RF28, e registar a data do pedido e da execução. | US26 | M |

### Vagas libertadas (EP9)

| ID | Requisito | US | Prior. |
| --- | --- | --- | --- |
| RF30 | O sistema deve permitir ao cliente inscrever-se em lista de espera para um dia e um barbeiro e, quando uma marcação desse dia é cancelada, avisar os inscritos com a hora livre e a ligação para a marcar; a vaga fica para quem marcar primeiro. | US27 | C |

## 2. Fórmulas dos indicadores (RF23 a RF26)

As fórmulas aplicam-se a um período (por omissão, uma semana de segunda a domingo) e a um barbeiro ou à barbearia inteira. A data que conta é a da marcação, não a do momento em que foi criada.

| Indicador | Fórmula |
| --- | --- |
| Minutos disponíveis | Soma dos minutos do horário dos barbeiros no período, menos folgas e bloqueios |
| Taxa de ocupação | Minutos das marcações não canceladas (concluídas, faltas e por realizar) ÷ minutos disponíveis × 100 |
| Total de marcações | Marcações do período (pela data da marcação) em qualquer estado: por realizar, concluídas, faltas e canceladas. É o denominador das taxas de cancelamento, de reagendamento e de faltas e da origem |
| Taxa de cancelamento | Marcações canceladas ÷ total de marcações do período × 100 |
| Taxa de reagendamento | Marcações reagendadas ÷ total de marcações do período × 100. Uma marcação é reagendada se a hora mudou pelo menos uma vez, pelo cliente ou pelo barbeiro; conta uma só vez, no período da nova hora |
| Taxa de faltas | Marcações com estado «falta» ÷ total de marcações do período × 100 |
| Taxa de vagas reocupadas | Minutos de marcações canceladas que ficaram ocupados por outra marcação não cancelada, do mesmo barbeiro e criada depois do cancelamento ÷ minutos de marcações canceladas no período × 100 |
| Origem das marcações | Marcações de cada origem ÷ total de marcações do período × 100 |

Notas:
- Um reagendamento não conta como cancelamento: a marcação mantém-se, com outra hora.
- As faltas contam na ocupação, porque a hora esteve reservada, mas são mostradas à parte.
- As fórmulas de cancelamento e de faltas dão os mesmos valores que os relatórios da BUK (68 ÷ 410 = 16,6 % e 1 ÷ 410 = 0,2 % em outubro de 2026). A BUK não mostra como calcula a ocupação, por isso a fórmula da ocupação é a proposta da equipa e tem de ser confirmada com o proprietário.

- **Números estrangeiros.** A primeira versão do RF04 só aceitava telemóveis portugueses, por proposta da equipa, para limitar o abuso dos SMS (R8). A 14/12/2026 o proprietário disse que tem clientes com números estrangeiros ([registo](../entrevistas/2026-12-14-P1-respostas.md)). Por isso passam a aceitar-se números estrangeiros em formato internacional; o abuso é controlado pelo limite de marcações por número (RNF08).

## 3. Resumo

| Prioridade | Requisitos | Total |
| --- | --- | --- |
| Must | RF01–RF08, RF10–RF12, RF14–RF16, RF18–RF23, RF29, RF31 | 22 |
| Should | RF09, RF13, RF17, RF24–RF28, RF32 | 9 |
| Could | RF30 | 1 |
| **Total** | | **32** |

Todas as User Stories do documento 16 (US01 a US27) têm pelo menos um requisito; RF26 acrescenta um indicador para medir as hipóteses H1 e H3 do documento 14.

## 4. Validação com o Product Owner

Os requisitos derivam das User Stories (documento 16), que detalham os épicos validados pelo proprietário a 9/12/2026 (documento 15). A 29/12/2026 o proprietário validou por WhatsApp o resumo do que a aplicação faz, a meta e o cenário de mensagens, e pediu o RF32 ([registo](../entrevistas/2026-12-29-P1-validacao.md)). Os requisitos um a um e a fórmula da taxa de ocupação não lhe foram apresentados, por serem técnicos; a fórmula é verificada com ele quando houver dados da nova aplicação.

Até lá, a taxa de ocupação de referência é a do relatório da BUK (55,29 % em outubro de 2026), que é verificável. A fórmula da secção 2 é uma proposta da equipa e pode mudar depois dessa validação.
