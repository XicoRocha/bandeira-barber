# Documento 16: User Stories com critérios de aceitação

Entrega E5 (feita em conjunto com a E6, 13/12/2026). Corresponde à secção 2.5 do relatório.

As User Stories detalham os épicos do documento 15. Cada uma segue o formato «Como… quero… para…» e tem critérios de aceitação no formato Dado/Quando/Então. A prioridade (MoSCoW) herda, em regra, a do épico, que o proprietário validou a 9/12/2026 (documento 15); as exceções estão justificadas e são confirmadas com o proprietário na estimativa e priorização (documento 24). As estimativas em story points são feitas na entrega E8 (documento 24).

Papéis usados: **cliente**, **barbeiro** (inclui o proprietário quando corta) e **proprietário** (gestão da barbearia).

## EP1: Marcação online sem conta

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US01 | Como cliente, quero ver os serviços com o preço e a duração, para saber o que estou a marcar. | **Dado** que existem serviços ativos, **quando** abro a página de marcação, **então** vejo o nome, o preço e a duração de cada um. **Dado** um serviço desativado pelo proprietário, **então** não aparece. | M | P1 |
| US02 | Como cliente, quero escolher um barbeiro ou «qualquer barbeiro» e ver só as horas livres, para marcar sem telefonar. | **Dado** um serviço de 30 minutos e um dia escolhido, **quando** vejo as horas, **então** só aparecem horas em que o serviço inteiro cabe no horário do barbeiro, fora de folgas e bloqueios e sem se sobrepor a outra marcação. **Dado** «qualquer barbeiro», **então** aparecem as horas em que pelo menos um barbeiro está livre e a marcação é atribuída a um deles. | M | B1, C2, C4 |
| US03 | Como cliente, quero confirmar a marcação só com o nome e o telemóvel, para não ter de criar conta. | **Dado** que escolhi uma hora livre, **quando** indico o nome e um telemóvel português válido e confirmo, **então** a marcação fica criada e vejo o resumo (serviço, barbeiro, dia e hora). Não é pedida palavra-passe nem conta. **Dado** um telemóvel inválido, **então** vejo uma mensagem de erro e a marcação não é criada. | M | C1 a C5 |
| US04 | Como cliente, quero ter a certeza de que a hora que confirmei fica mesmo minha, para não chegar e ter outra pessoa marcada. | **Dado** que dois clientes confirmam a mesma hora com o mesmo barbeiro ao mesmo tempo, **quando** os pedidos chegam, **então** só uma marcação é criada e o outro cliente é avisado para escolher outra hora. | M | C5 («As marcações nao ficarem registadas») |

## EP2: Cancelar e reagendar com acesso direto

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US05 | Como cliente, quero cancelar a marcação a partir de uma ligação na confirmação e no lembrete, para não ter de procurar o email nem telefonar. | **Dada** uma marcação futura, **quando** abro a minha ligação e confirmo o cancelamento, **então** a marcação fica cancelada, a hora fica logo livre para outros clientes e o barbeiro vê a alteração na agenda. **Dada** uma marcação que já passou, **então** a ligação mostra que já não é possível alterar e indica o telefone da barbearia. | M | C1, P1 |
| US06 | Como cliente, quero reagendar para outra hora a partir da mesma ligação, para mudar o corte sem o perder. | **Dada** uma marcação futura, **quando** escolho uma nova hora livre e confirmo, **então** a marcação passa para a nova hora, a hora antiga fica livre e recebo uma nova confirmação. O sistema regista a alteração como reagendamento, e não como cancelamento. | M | P1 («praticidade na hora de mudar e reagendar») |
| US07 | Como proprietário, quero definir até quantas horas antes o cliente pode cancelar ou reagendar online, para ter tempo de voltar a ocupar a vaga. | **Dado** um limite de X horas, **quando** um cliente tenta cancelar ou reagendar a menos de X horas da marcação, **então** vê uma mensagem com o telefone da barbearia e a marcação não muda. **Dado** que não há limite definido, **então** pode alterar até à hora da marcação. | S | P1 (hoje não tem regra, «só peço que sejam feitos com antecedência») |
| US29 | Como cliente, quero adicionar a marcação ao meu calendário (Google ou iPhone), para não me esquecer dela. | **Dada** uma marcação criada, **quando** escolho «Adicionar ao calendário» na confirmação ou na ligação pessoal, **então** o evento fica no meu calendário com o serviço, o barbeiro, a hora e a morada. | S | P1, validação de 29/12/2026 («depois dá para os clientes adicionarem a marcação ao calendário Google?») |

US07 é Should, e não Must como o épico, porque o proprietário não tem hoje regra de cancelamento.

## EP3: Confirmação e lembretes configuráveis

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US08 | Como cliente, quero receber uma confirmação logo depois de marcar, com a ligação para cancelar ou reagendar, para ter a marcação registada. | **Dada** uma marcação criada (online ou pelo barbeiro), **quando** é guardada, **então** é enviada uma mensagem pelo canal ativo com o serviço, o barbeiro, o dia, a hora e a ligação pessoal. | M | C1, C5 |
| US09 | Como proprietário, quero escrever o texto da confirmação e dos lembretes com campos automáticos (nome do cliente, dia, hora, barbeiro, ligação), para que as mensagens tenham o tom da barbearia. | **Dado** um texto com campos automáticos, **quando** guardo, **então** vejo uma pré-visualização com dados de exemplo e o número de caracteres e de SMS que a mensagem ocupa. **Dado** um campo desconhecido, **então** o texto não é guardado e o campo é assinalado. | M | P1 (texto do lembrete que quer) |
| US10 | Como proprietário, quero definir um ou mais lembretes e a antecedência de cada um (por exemplo, na véspera e 1 hora antes), para avisar os clientes a tempo. | **Dados** dois lembretes (véspera às 20:00 e 1 hora antes), **quando** chega cada momento, **então** o lembrete é enviado às marcações ainda ativas. **Dada** uma marcação criada depois do momento de um lembrete, **então** esse lembrete não é enviado. **Dada** uma marcação cancelada, **então** não recebe lembretes. | M | B1 (1 hora antes); C4, C6, C7 (véspera); Robotham et al. (2016) |
| US11 | Como proprietário, quero escolher o canal das mensagens (SMS ou email), para controlar o custo e chegar aos clientes. | **Dado** que ativo um canal, **quando** é enviada uma mensagem, **então** sai por esse canal. **Dado** o email ativo e um cliente sem email, **então** a mensagem segue por SMS, se estiver ativo. O WhatsApp fica em avaliação na E7 (custo e condições do fornecedor). | S | C3, C6, C7 (preferências divididas) |

US11 é Should, e não Must como o épico, porque a confirmação e os lembretes (US08 e US10) funcionam com um só canal; a escolha entre SMS e email serve sobretudo para controlar o custo (RNF19).

## EP4: Agenda do dia e marcações ao balcão

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US12 | Como barbeiro, quero ver a minha agenda do dia por ordem de hora, para organizar o trabalho. | **Dado** que tenho marcações hoje, **quando** abro a agenda, **então** vejo a hora, o cliente e o serviço de cada uma, por ordem. O barbeiro vê só a sua agenda; o proprietário vê a de todos. | M | B1 |
| US13 | Como barbeiro, quero registar marcações feitas por telefone, por mensagem ou ao balcão, e clientes sem marcação, para ter tudo no mesmo sistema. | **Dada** uma hora livre, **quando** registo o nome e o telemóvel e indico a origem (telefone, mensagem, balcão ou sem marcação), **então** a marcação aparece na agenda e conta nos indicadores. **Dada** uma hora ocupada, **então** o sistema avisa e não regista. | M | P1 (33 % feitas pelos barbeiros); C5, C6 |
| US14 | Como barbeiro, quero marcar cada marcação como concluída ou falta, para que os números reflitam o que aconteceu. | **Dada** uma marcação cuja hora já passou, **quando** a marco como falta ou concluída, **então** o estado fica guardado e conta nos indicadores e na ficha do cliente. **Dado** o fim do dia, **então** as marcações ainda sem estado aparecem destacadas. | M | B1 («Sou eu que tenho que marcar a falta»); risco R10 |
| US15 | Como barbeiro, quero reagendar uma marcação quando o cliente me pede (por telefone ou ao balcão) ou quando se atrasa mais do que o limite definido, para não atrasar os clientes seguintes e não perder a marcação. | **Dado** um pedido do cliente ou um atraso maior do que o limite (20 minutos por omissão), **quando** escolho reagendar, **então** escolho uma nova hora livre, o cliente recebe a nova hora e a marcação conta como reagendamento, e não como cancelamento nem como falta. | S | P1 («para atrasos maiores a 20min pode ser preciso reagendamento») |

US15 é Should porque o barbeiro pode, em alternativa, cancelar e criar uma nova marcação (US13).

## EP5: Configuração do negócio

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US16 | Como proprietário, quero criar, editar e desativar serviços (nome, preço e duração), para que a página mostre a oferta atual. | **Dado** um serviço novo com nome, preço e duração, **quando** guardo, **então** aparece na página de marcação. **Dado** um serviço desativado, **então** deixa de aparecer, mas as marcações já feitas mantêm-se. | M | P1 |
| US17 | Como proprietário, quero definir o horário de cada barbeiro, as folgas e os bloqueios (almoço, férias), para que só apareçam horas reais. | **Dado** um bloqueio, **quando** um cliente vê as horas desse dia, **então** as horas bloqueadas não aparecem. **Dado** um bloqueio que coincide com marcações já feitas, **então** o sistema avisa e lista as marcações afetadas, sem as apagar. | M | P1, B1 |
| US18 | Como proprietário, quero dar acesso a cada barbeiro, para que use a agenda sem ver as definições da barbearia. | **Dado** um barbeiro novo, **quando** o crio, **então** ele entra com a sua conta e só vê e altera a sua agenda. **Dado** um barbeiro desativado, **então** deixa de conseguir entrar. | M | Documento 13 (papéis) |
| US28 | Como barbeiro ou proprietário, quero iniciar e terminar sessão e recuperar a palavra-passe, para entrar na gestão em segurança. | **Dados** um email e uma palavra-passe certos, **quando** entro, **então** vejo a minha área. **Dado** que peço para recuperar a palavra-passe, **então** recebo por email uma ligação de uso único, válida durante 1 hora. **Quando** termino sessão, **então** a sessão deixa de funcionar também noutros separadores. | M | Parecer da E7 (21/12/2026); RNF05, RNF07 |

## EP6: Página com a identidade da barbearia

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US19 | Como proprietário, quero carregar o logótipo e as fotografias e escolher as cores, para que a página tenha a cara da barbearia. | **Dados** um logótipo e duas cores, **quando** guardo, **então** a página pública passa a usá-los. **Dada** uma combinação de cores com pouco contraste entre texto e fundo, **então** o sistema avisa antes de guardar (RNF de acessibilidade, documento 18). | M | Mensagem de 28/11/2026; P1 («maior personalização») |
| US20 | Como proprietário, quero editar os textos da página (apresentação, morada, horário e contactos), para que o cliente encontre a informação certa. | **Dados** textos novos, **quando** guardo, **então** a página mostra-os de imediato. **Dado** um campo obrigatório vazio (morada ou telefone), **então** não guarda. | M | P1 |

## EP7: Indicadores de ocupação e cancelamentos

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US21 | Como proprietário, quero ver por semana e por barbeiro a taxa de ocupação, a taxa de cancelamento, os reagendamentos e as faltas, para saber se a agenda está a encher. | **Dada** uma semana com marcações, **quando** abro os indicadores, **então** vejo cada indicador calculado com a fórmula do documento 17, para cada barbeiro e para a barbearia, e a comparação com a semana anterior. | M | P1 («Chegar á taxa de ocupação perto dos 80%»); BUK |
| US22 | Como proprietário, quero definir a meta de ocupação e ver quanto falta para a atingir, para acompanhar o objetivo. | **Dada** uma meta de 80 %, **quando** abro os indicadores, **então** vejo a ocupação da semana ao lado da meta e a diferença em pontos percentuais. | S | P1 |
| US23 | Como proprietário, quero ver de onde vêm as marcações (online ou feitas pelos barbeiros), para perceber se os clientes estão a passar a marcar online. | **Dado** um período, **quando** abro os indicadores, **então** vejo a percentagem de marcações por origem. | S | P1 (64,59 % BUK, 33 % pelos barbeiros); hipótese H2 do documento 14 |

US22 e US23 são Should porque o indicador principal (US21) já responde à meta; estas ajudam a acompanhá-la.

## EP8: Ficha e histórico do cliente

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US24 | Como barbeiro, quero ver ao abrir uma marcação quantas faltas e cancelamentos o cliente já teve, para saber antes se costuma faltar. | **Dado** um cliente identificado pelo telemóvel, **quando** abro a marcação, **então** vejo o número de marcações, faltas e cancelamentos anteriores. | S | B1 («sim»); conversa de 17/11/2026 |
| US25 | Como proprietário, quero que, ao apagar um cliente, os números passados se mantenham, para não perder o histórico de faltas e cancelamentos. | **Dado** um cliente com marcações passadas, **quando** o apago, **então** o nome e o telemóvel são eliminados, mas as marcações ficam sem dados pessoais e continuam a contar nos indicadores. | S | P1 (na BUK perdeu as faltas de outubro ao apagar clientes) |
| US26 | Como cliente, quero pedir que os meus dados sejam apagados, para exercer o meu direito ao apagamento. | **Dado** um pedido do cliente, **quando** o proprietário o executa, **então** os dados pessoais são apagados como em US25, e o cliente é informado. | M | RGPD, artigo 17 (União Europeia, 2016) |

US26 é Must, e não Should como o épico, porque é uma obrigação legal.

## EP9: Ocupar as vagas que ficam livres

| ID | User Story | Critérios de aceitação | Prior. | Fonte |
| --- | --- | --- | --- | --- |
| US27 | Como cliente, quero pôr-me em lista de espera para um dia sem horas livres, para ser avisado se abrir uma vaga. | **Dado** que estou em lista de espera para um dia e um barbeiro, **quando** uma marcação desse dia é cancelada, **então** recebo uma mensagem com a hora livre e a ligação para a marcar; a vaga fica para quem marcar primeiro. | C | Hipótese H3 do documento 14 (não validada) |

## Verificação INVEST

INVEST: independente, negociável, valiosa, estimável, pequena e testável.

| Critério | Resultado |
| --- | --- |
| Independente | As histórias podem ser feitas por várias ordens, com estas dependências: US02 depende de US16 e US17 (sem serviços e horários não há horas livres); US05, US06 e US10 dependem de US08 (ligação pessoal); US21 a US24 dependem de US13 e US14 (estados e origem das marcações); US26 depende de US25. |
| Negociável | Os critérios descrevem o resultado, não o ecrã. Os valores (20 minutos, véspera às 20:00) são exemplos a confirmar com o proprietário. |
| Valiosa | Cada história tem um utilizador e uma fonte (coluna «Fonte»). |
| Estimável | Faltam duas definições para estimar bem: as fórmulas dos indicadores (documento 17, para US21) e o fornecedor de mensagens (E7, para US08 a US11). |
| Pequena | US02 (cálculo das horas livres) e US21 (indicadores) são as maiores e são candidatas a divisão quando entrarem num sprint. |
| Testável | Todas têm critérios Dado/Quando/Então; os casos de teste são escritos na E7 (documento 23). |

## Resumo

| Épico | User Stories | Must | Should | Could |
| --- | --- | --- | --- | --- |
| EP1 | US01–US04 | 4 | 0 | 0 |
| EP2 | US05–US07, US29 | 2 | 2 | 0 |
| EP3 | US08–US11 | 3 | 1 | 0 |
| EP4 | US12–US15 | 3 | 1 | 0 |
| EP5 | US16–US18, US28 | 4 | 0 | 0 |
| EP6 | US19–US20 | 2 | 0 | 0 |
| EP7 | US21–US23 | 1 | 2 | 0 |
| EP8 | US24–US26 | 1 | 2 | 0 |
| EP9 | US27 | 0 | 0 | 1 |
| **Total** | **29** | **20** | **8** | **1** |

## Validação com o Product Owner

As prioridades dos épicos foram validadas pelo proprietário a 9/12/2026 (documento 15). As User Stories e as exceções de prioridade (US07, US11, US15, US22, US23 e US26) foram apresentadas ao proprietário por WhatsApp, em linguagem simples, com os wireframes. A 29/12/2026 ele concordou e pediu que os clientes possam adicionar a marcação ao calendário, o que deu origem à US29 ([registo](../entrevistas/2026-12-29-P1-validacao.md)).
