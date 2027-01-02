# Documento 22: Wireframes e protótipo

Entrega E7 (20/12/2026). Corresponde à secção 4.3 do relatório.

O protótipo v0 é um artefacto anterior ao projeto ([README do protótipo](../prototipo/README.md)). Como previsto na secção 1.4 do relatório, os requisitos foram levantados primeiro (documentos 16 a 19) e só agora o protótipo é comparado com eles. Este documento tem três partes: o resultado da comparação com cada requisito funcional, as capturas dos ecrãs que o protótipo já tem e os wireframes dos ecrãs que faltam.

## 1. Como foi feita a comparação

- **Versão comparada:** ramo `prototipo-v0`, commit `422da54` (etiqueta `v0-prototipo-exploratorio`), sem alterações ao código.
- **Como:** leitura do código e execução local a 14/12/2026, com a base de dados local do próprio protótipo e os dados fictícios do script `seed-demo` (90 clientes e cerca de 2300 marcações inventadas). Os nomes dos barbeiros foram trocados por «Barbeiro 1» e «Barbeiro 2» e a morada e o telefone são fictícios.
- **Classificação de cada requisito:**
  - **Cumprido:** o protótipo faz o que o requisito pede;
  - **Em parte:** faz uma parte, ou faz de outra forma;
  - **Em falta:** não existe.
- **Limites:**
  - Comparação feita por um elemento da dupla (Francisco Rocha), sem testes automáticos. Os casos de teste do documento 23 vão confirmá-la.
  - O envio de SMS e de email não foi testado, porque o protótipo não tem chaves dos fornecedores e só escreve as mensagens na consola.

## 2. Resultado

| Prioridade | Cumprido | Em parte | Em falta | Total |
| --- | --- | --- | --- | --- |
| Must | 6 | 12 | 4 | 22 |
| Should | 1 | 4 | 4 | 9 |
| Could | 0 | 0 | 1 | 1 |
| **Total** | **7** | **16** | **9** | **32** |

Revisão de 20/12/2026: o RF10 passou de «Cumprido» para «Em parte», porque foi revisto no documento 21 para baixar o custo dos SMS. A versão de 14/12/2026 deste documento tinha 7 cumpridos e 14 em parte.

Revisão de 30/12/2026: foram acrescentados o RF31 (início e fim de sessão e recuperação da palavra-passe, parecer da E7) e o RF32 (adicionar ao calendário, pedido do proprietário a 29/12/2026). O RF31 fica em parte, porque o protótipo tem o início de sessão mas não a recuperação da palavra-passe; o RF32 fica cumprido, porque o protótipo já gera o ficheiro de calendário. Os totais passam a 32 requisitos.

O protótipo cobre bem o núcleo da marcação online (EP1): horas livres, «qualquer barbeiro» e a proteção contra marcações sobrepostas. Também cobre a configuração dos serviços.

O que falta coincide com a lacuna identificada na secção 2.3:
- a identidade da página (RF21);
- o reagendamento pelo cliente (RF08);
- os textos e lembretes configuráveis (RF11, RF12);
- os indicadores de ocupação com meta (RF23, RF24, RF26).

### Requisitos funcionais

| ID | Prior. | Estado | O que o protótipo faz / o que falta | Onde (ramo `prototipo-v0`) |
| --- | --- | --- | --- | --- |
| RF01 | M | Cumprido | Página inicial e passo 1 da marcação mostram os serviços ativos com nome, duração e preço (Figuras 1 e 2). | `src/app/page.tsx`, `src/app/marcar/` |
| RF02 | M | Cumprido | Horas livres calculadas pela duração do serviço, pelo horário do barbeiro, por folgas e bloqueios e pelas marcações ativas. | `src/lib/availability.ts` |
| RF03 | M | Cumprido | Opção «Tanto faz — o primeiro disponível»; atribui ao barbeiro livre com menos marcações nesse dia (Figura 3). | `src/lib/booking.ts` |
| RF04 | M | Em parte | Marca só com nome e telemóvel, sem conta, mostra o resumo e aceita números estrangeiros em formato internacional. Mas também aceita números fixos portugueses (começados por 2), que não recebem SMS. Pede ainda um email opcional. | `src/lib/booking.ts` (`normalizePhone`) |
| RF05 | M | Cumprido | Restrição na base de dados impede sobreposições mesmo com pedidos ao mesmo tempo; o cliente vê «Esse horário acabou de ser ocupado». | `db/schema.sql` (`no_overlap`), `src/lib/booking.ts` |
| RF06 | M | Em parte | Cada marcação tem uma ligação pessoal para a consultar e cancelar (Figura 4); falta reagendar. | `src/app/m/[token]/` |
| RF07 | M | Cumprido | Cancelar pela ligação liberta a hora de imediato e a marcação aparece como cancelada na agenda. | `src/app/m/[token]/actions.ts` |
| RF08 | M | Em falta | Não há reagendamento: o cliente tem de cancelar e marcar de novo, o que conta como cancelamento. Ver wireframes W1 e W2. | — |
| RF09 | S | Em parte | O proprietário define «Cancelar até … h antes» e, depois disso, a página mostra o telefone. Falta aplicar ao reagendamento, que não existe. | `src/app/m/[token]/page.tsx`, Definições |
| RF10 | M | Em parte | Confirmação enviada ao criar a marcação, com serviço, barbeiro, dia, hora e ligação. Mas envia sempre por SMS, e o RF10 revisto a 20/12/2026 (documento 21) pede a confirmação no ecrã e por email, com SMS só como opção do proprietário nas marcações feitas pelos barbeiros. | `src/lib/notify.ts`, `src/app/marcar/actions.ts` |
| RF11 | M | Em falta | Textos fixos no código, sem campos automáticos, sem pré-visualização e sem contagem de SMS. Ver W3. | `src/lib/notify.ts` |
| RF12 | M | Em parte | Um único lembrete, fixo na véspera, enviado uma vez por dia por uma tarefa automática e só a marcações ativas. Não é configurável nem permite mais de um lembrete. | `src/app/api/cron/lembretes/route.ts`, `vercel.json` |
| RF13 | S | Em parte | Envia sempre SMS e também email quando o cliente o deu. O proprietário não pode escolher os canais e não há troca de canal quando um falha. | `src/lib/notify.ts` |
| RF14 | M | Em parte | Agenda do dia por hora, com cliente e serviço (Figura 6). Mas todos os utilizadores veem a agenda de todos os barbeiros; a conta de barbeiro não está limitada à sua. | `src/app/admin/(painel)/agenda/` |
| RF15 | M | Em parte | O barbeiro regista marcações em horas livres com nome e telemóvel. A origem só distingue «online» e «gestão», sem tipo (telefone, mensagem, balcão, sem marcação). | `src/app/admin/actions.ts`, `db/schema.sql` |
| RF16 | M | Em parte | Há o botão «Faltou». Não há «Concluída»: uma marcação passada passa a «Feita» sozinha, e as marcações sem estado não são destacadas. | `src/app/admin/(painel)/appointment-card.tsx` |
| RF17 | S | Em falta | Não há reagendamento pelo barbeiro nem limite de atraso. | — |
| RF18 | M | Cumprido | Criar, editar e desativar serviços; as marcações antigas mantêm o serviço (Figura 8). | `src/app/admin/actions.ts` (`saveService`) |
| RF19 | M | Em parte | Horário semanal por barbeiro, folgas e bloqueios. Ao bloquear avisa quantas marcações há no período, mas não as lista. | `src/app/admin/actions.ts` (`saveBarber`, `addTimeOff`) |
| RF20 | M | Em parte | O proprietário cria contas de barbeiro. Não é possível desativar nem reativar contas, e o acesso não está limitado à agenda do próprio. | `src/app/admin/actions.ts` (`addStaff`) |
| RF21 | M | Em falta | Sem logótipo, fotografias nem escolha de cores. A página é igual para qualquer barbearia, que é a queixa do proprietário. Ver W4. | — |
| RF22 | M | Em parte | Edita nome, morada, telefone e Instagram. Falta o texto de apresentação, e a morada e o telefone não são obrigatórios. | Definições (`saveSettings`) |
| RF23 | M | Em parte | Calcula ocupação, cancelamentos e faltas por período (7 dias a 12 meses) e por barbeiro (Figura 7). Faltam três coisas: a taxa de reagendamento, a semana de segunda a domingo e a comparação dos indicadores com o período anterior (só a faturação e os cortes são comparados). Além disso, a fórmula da ocupação é diferente da do documento 17 (secção 5). Ver W5. | `src/lib/stats.ts` |
| RF24 | S | Em falta | Não há meta de ocupação. Ver W5. | — |
| RF25 | S | Em parte | Mostra a percentagem de marcações online. Sem tipo de origem, porque o RF15 ainda não a regista. | `src/lib/stats.ts` |
| RF26 | S | Em falta | Não calcula vagas reocupadas. Ver W5. | — |
| RF27 | S | Em parte | A ficha do cliente mostra visitas e faltas, e a agenda marca os clientes novos. Faltam os cancelamentos, e o histórico não aparece ao abrir a marcação. Ver W6. | `src/app/admin/(painel)/clientes/[id]/page.tsx` |
| RF28 | S | Em falta | Não é possível apagar um cliente. Ver W6. | — |
| RF29 | M | Em falta | Não há registo de pedidos de apagamento. Ver W6. | — |
| RF30 | C | Em falta | Não há lista de espera. | — |
| RF31 | M | Em parte | Início de sessão com email e palavra-passe, com uma pausa a cada tentativa errada, e botão para terminar sessão. Mas terminar sessão só apaga o cookie: o token continua válido até 30 dias e não é invalidado no servidor, e não há recuperação da palavra-passe por email. | `src/app/admin/actions.ts` (`login`, `logout`), `src/lib/auth.ts` |
| RF32 | S | Cumprido | A ligação pessoal tem «Adicionar ao calendário», que descarrega um ficheiro .ics com o serviço, o barbeiro, a hora, a morada (se estiver configurada) e um alarme 1 hora antes. | `src/app/m/[token]/ics/route.ts` |

## 3. Ecrãs do protótipo

Capturas tiradas a 14/12/2026 no protótipo a correr localmente, com dados fictícios. Os ecrãs do cliente estão em formato de telemóvel.

| Figura | Ecrã | Ficheiro | Requisitos |
| --- | --- | --- | --- |
| 1 | Página inicial da barbearia | [doc22/capturas/01-inicio.png](doc22/capturas/01-inicio.png) | RF01, RF22 |
| 2 | Marcação, passo 1 (serviço) | [doc22/capturas/02-marcar.png](doc22/capturas/02-marcar.png) | RF01 |
| 3 | Marcação, passo 2 (barbeiro ou «tanto faz») | [doc22/capturas/03-marcar-passo2.png](doc22/capturas/03-marcar-passo2.png) | RF02, RF03 |
| 4 | Ligação pessoal da marcação | [doc22/capturas/04-ligacao-pessoal.png](doc22/capturas/04-ligacao-pessoal.png) | RF06, RF07, RF09 |
| 5 | Gestão: resumo do dia | [doc22/capturas/05-painel.png](doc22/capturas/05-painel.png) | RF14 |
| 6 | Gestão: agenda de um dia | [doc22/capturas/06-agenda.png](doc22/capturas/06-agenda.png) | RF14, RF15, RF16, RF19 |
| 7 | Gestão: números | [doc22/capturas/07-estatisticas.png](doc22/capturas/07-estatisticas.png) | RF23, RF25 |
| 8 | Gestão: definições | [doc22/capturas/08-definicoes.png](doc22/capturas/08-definicoes.png) | RF09, RF18, RF19, RF20, RF22 |
| 9 | Gestão: clientes | [doc22/capturas/09-clientes.png](doc22/capturas/09-clientes.png) | RF27 |

## 4. Wireframes dos ecrãs que faltam

Os wireframes são de baixa fidelidade, a cinzento. Mostram o conteúdo e a ordem dos elementos, não o aspeto final, que vai depender do logótipo e das cores escolhidas pelo proprietário (RF21). Os valores são ilustrativos. As fontes em HTML estão em `doc22/wireframes/`.

| ID | Ecrã | Ficheiro | Requisitos | Utilizador |
| --- | --- | --- | --- | --- |
| W1 | Ligação pessoal com «Mudar a hora» e aviso do limite | [w1-ligacao-pessoal.png](doc22/wireframes/w1-ligacao-pessoal.png) | RF06, RF07, RF09 | Cliente |
| W2 | Reagendar: escolher novo dia e hora | [w2-reagendar.png](doc22/wireframes/w2-reagendar.png) | RF08 | Cliente |
| W3 | Mensagens aos clientes: textos, campos, pré-visualização, lembretes e canais | [w3-mensagens.png](doc22/wireframes/w3-mensagens.png) | RF10–RF13 | Proprietário |
| W4 | Página da barbearia: logótipo, fotografias, cores com aviso de contraste e textos | [w4-pagina.png](doc22/wireframes/w4-pagina.png) | RF21, RF22 | Proprietário |
| W5 | Indicadores da semana, com meta, reagendamentos, vagas reocupadas e origem | [w5-indicadores.png](doc22/wireframes/w5-indicadores.png) | RF23–RF26 | Proprietário |
| W6 | Ficha do cliente com histórico, origem, estado e apagamento de dados | [w6-cliente.png](doc22/wireframes/w6-cliente.png) | RF15, RF16, RF27–RF29 | Proprietário, barbeiro |

Os RF14, RF15, RF16, RF17, RF19 e RF20 não precisam de ecrãs novos. São alterações aos ecrãs que já existem (Figuras 6 e 8):
- a conta de barbeiro passa a ver só a sua agenda;
- o registo da marcação ganha o campo «origem»;
- cada marcação ganha os botões «Concluída» e «Reagendar»;
- o bloqueio passa a listar as marcações afetadas;
- as contas de barbeiro passam a poder ser desativadas.

O RF30 (Could) foi priorizado no documento 24 como o último item do Product Backlog (sprint D9 do documento 27); o wireframe é feito antes desse sprint.

## 5. O que muda no protótipo

1. **Base do desenvolvimento.** Os 7 requisitos cumpridos mantêm-se. Os 16 em parte e os 9 em falta (contagem com o RF31 e o RF32) passam a itens do quadro, cada um ligado ao seu requisito, pela ordem de prioridade do documento 24.
2. **Fórmula da ocupação.** O protótipo calcula a ocupação só com as marcações já realizadas e não conta as faltas. O documento 17 conta todas as marcações não canceladas (concluídas, faltas e por realizar). Por isso, com os mesmos dados fictícios, o protótipo mostra 66 % para os últimos 30 dias (Figura 7). O cálculo passa a seguir o documento 17.
3. **Lembretes e custo.** O protótipo envia sempre SMS na confirmação, no lembrete e no cancelamento. Para não ultrapassar os 33 €/mês do RNF19, a escolha dos canais (RF13) e o número de SMS por marcação foram decididos no documento 21: cenário B, escolhido pelo proprietário a 29/12/2026.
4. **O que o protótipo tem e não está nos requisitos:**
   - faturação e valor médio por cliente;
   - mapa de procura por dia e hora;
   - lista de clientes que deixaram de vir;
   - limite de 3 marcações futuras por número;
   - campo escondido contra pedidos automáticos.

   Nenhuma destas funções saiu do levantamento com o proprietário. As duas últimas protegem contra abusos e ficam, adaptadas ao RNF08 do documento 18 (limite por hora em vez de 3 marcações futuras). As outras ficam fora do MVP até o proprietário as pedir. O ficheiro para adicionar ao calendário, que estava nesta lista, passou a requisito (RF32), a pedido do proprietário a 29/12/2026.

## 6. Validação

Os wireframes foram enviados ao proprietário por WhatsApp a 21/12/2026, com o resumo das User Stories, as metas e os custos, e ele respondeu a 29/12/2026 que «fazem todo o sentido» ([registo](../entrevistas/2026-12-29-P1-validacao.md)). Não houve sessão presencial. A 14/12/2026 o proprietário confirmou que tem clientes com números estrangeiros; o RF04 foi revisto para os aceitar ([registo](../entrevistas/2026-12-14-P1-respostas.md)).
