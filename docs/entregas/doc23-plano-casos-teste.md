# Documento 23: Plano e casos de teste

Entrega E7 (20/12/2026). Corresponde à secção 4.4 do relatório.

Revisão de 29/12/2026 e 2/1/2027: acrescentados os casos CT50 a CT53 (RF31, RF02, RF17 e RF32, parecer da E7 e validação do proprietário), revistos o CT14, o CT19 e o CT36, e alargado o CT41 ao limite por endereço (revisão de João Mouta).

Este documento define como o MVP vai ser verificado: o que se testa, em que níveis, com que dados e em que condições se dá uma funcionalidade por aceite. Os casos de teste partem dos critérios de aceitação das User Stories (documento 16) e dos requisitos (documentos 17 e 18). Há pelo menos um caso por requisito funcional (RF01 a RF32) e um caso ou uma lista de verificação por requisito não funcional (RNF01 a RNF19).

Nesta fase de planeamento os casos não são executados. São executados no desenvolvimento, em cada sprint, e são condição da Definition of Done das User Stories (documento 20, ponto 3.4). A coluna «v0» indica o que se espera do protótipo pré-existente, segundo a comparação do documento 22: serve para saber à partida que casos vão falhar.

## 1. Níveis de teste

| Nível | O que verifica | Exemplos | Quando |
| --- | --- | --- | --- |
| Unitário | Regras isoladas, sem interface | Cálculo das horas livres, fórmulas dos indicadores, validação do telemóvel, campos automáticos e contagem de SMS | A cada alteração, automático |
| Integração | Regras que dependem da base de dados ou de outro serviço | Impedir marcações sobrepostas com pedidos simultâneos; apagamento de dados; envio pelo fornecedor de mensagens em modo de teste | A cada alteração, automático |
| Sistema (aceitação) | Os critérios Dado/Quando/Então das User Stories, no browser | Marcar, cancelar, reagendar, registar falta, ver indicadores | Antes de cada Sprint Review |
| Não funcional | Segurança, desempenho, hora local, compatibilidade, acessibilidade | Pedidos sem sessão, 4 500 marcações, mudança de hora, Safari e Chrome no telemóvel | Antes do lançamento e quando a área muda |
| Usabilidade | Tempo para marcar e satisfação (RNF13, RNF14) | Sessão com 5 utilizadores e questionário SUS | Uma vez antes do lançamento |
| Aceitação pelo Product Owner | Se o incremento serve a barbearia | Demonstração na Sprint Review | Fim de cada sprint |

As ferramentas de teste dependem das tecnologias escolhidas no documento 21.

## 2. Ambiente e dados de teste

- **Só dados fictícios.** Os testes nunca usam dados reais de clientes. A base de dados de teste é criada por um script com nomes e telemóveis inventados (como o `seed-demo` do protótipo). O fornecedor de mensagens é usado em modo de teste, sem enviar SMS reais.
- **Data e hora controladas.** Os casos que dependem do tempo (lembretes, limites, fim do dia) fixam a data do sistema no teste, para darem sempre o mesmo resultado.
- **Configuração base** (usada em todos os casos, salvo indicação):

| Elemento | Valor |
| --- | --- |
| Barbeiros | Barbeiro 1 (B1) e Barbeiro 2 (B2) |
| Horário de cada barbeiro | Terça a sábado, 09:30–13:00 e 14:30–19:30 (42,5 horas por semana) |
| Serviços | Corte (30 min, 16 €), Corte e barba (45 min, 20 €), Barba (20 min, 10 €) |
| Dia de teste | Terça-feira, 12/01/2027 |
| Limite para cancelar ou reagendar online | 2 horas |
| Lembretes | Véspera às 20:00 e 1 hora antes (só nos testes) |
| Limite de atraso | 20 minutos |
| Meta de ocupação | 80 % |

Os dois lembretes existem só na configuração de teste, para verificar o RF12 com mais de um lembrete. Na produção, com o cenário B escolhido pelo proprietário a 29/12/2026, há só o lembrete da véspera, por SMS (documento 21, secção 3.3).

## 3. Critérios de entrada e de saída

- **Entrada:**
  - a User Story cumpre a Definition of Ready (documento 20);
  - o ambiente de teste tem os dados da secção 2.
- **Saída de um sprint:**
  - todos os casos das User Stories do sprint passam;
  - não há defeitos críticos abertos (perda de marcação, marcação duplicada, acesso indevido a dados);
  - os testes automáticos passam.
- **Saída para o lançamento:**
  - todos os casos Must passam;
  - os casos Should que falham estão registados como defeitos no quadro, e o Product Owner aceitou lançar sem eles;
  - os testes de usabilidade (CT45) cumprem RNF13 e RNF14.

Cada caso falhado dá origem a um item no quadro, ligado ao caso e ao requisito.

## 4. Casos de teste dos requisitos funcionais

Prior.: prioridade do requisito. v0: resultado esperado no protótipo pré-existente (documento 22).

### EP1: Marcação online

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT01 | RF01 (US01) | M | Sistema | **Dado** os três serviços ativos e um quarto serviço desativado, **quando** o cliente abre a página de marcação, **então** vê os três com nome, preço e duração, e o desativado não aparece. | Passa |
| CT02 | RF02 (US02) | M | Unitário | **Dado** que B1 tem uma marcação das 10:00 às 10:30 no dia de teste, **quando** o cliente pede as horas de «Corte e barba» (45 min) com B1, **então** não aparecem 09:30 (sobrepõe-se às 10:00) nem 12:30 (passa das 13:00); aparecem 10:30 e 18:45, e 19:00 não aparece. | Passa |
| CT03 | RF02 (US02, US17) | M | Unitário | **Dado** um bloqueio de B1 das 15:00 às 17:00 e uma folga de B2 no dia de teste, **quando** o cliente pede as horas de «Corte», **então** não aparece nenhuma hora de B2 nem nenhuma de B1 entre as 15:00 e as 17:00. | Passa |
| CT04 | RF03 (US02) | M | Sistema | **Dado** que B1 está ocupado às 15:00 e B2 está livre, **quando** o cliente escolhe «qualquer barbeiro» e as 15:00, **então** a hora aparece e a marcação fica atribuída a B2. | Passa |
| CT05 | RF04 (US03) | M | Sistema | **Dada** uma hora livre, **quando** o cliente indica «Rui Teste» e «912 345 678» e confirma, **então** a marcação é criada sem pedir conta nem palavra-passe, e o resumo mostra o serviço, o barbeiro, o dia e a hora. | Passa |
| CT06 | RF04 (US03), RNF08 | M | Unitário | **Dados** os números «12345», «812 345 678» e «223 456 789» (fixo), **quando** o cliente confirma, **então** aparece uma mensagem de erro e a marcação não é criada. **Dado** «+44 7700 900123», **então** a marcação é criada. | Falha (aceita fixos) |
| CT07 | RF05 (US04), RNF09 | M | Integração | **Dados** dois pedidos enviados ao mesmo tempo para B1 às 11:00, **quando** chegam ao servidor, **então** só uma marcação é criada, o outro cliente vê o aviso para escolher outra hora e a base de dados tem uma única marcação às 11:00. | Passa |

### EP2: Cancelar e reagendar

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT08 | RF06 (US05, US06), RNF06 | M | Sistema | **Dada** uma marcação criada, **quando** o cliente abre a sua ligação, **então** vê os dados da marcação e as opções «Cancelar» e «Mudar a hora». **Dada** a mesma ligação com um carácter alterado, **então** a página não mostra nenhuma marcação. | Falha (sem «Mudar a hora») |
| CT09 | RF07 (US05) | M | Sistema | **Dada** uma marcação de B1 às 15:00, **quando** o cliente a cancela pela ligação, **então** fica cancelada, as 15:00 voltam a aparecer nas horas livres de B1 e a agenda de B1 mostra-a como cancelada. | Passa |
| CT10 | RF07 (US05), RNF06 | M | Sistema | **Dada** uma marcação cuja hora já passou, **quando** o cliente abre a ligação, **então** não pode cancelar nem reagendar e vê o telefone da barbearia. | Passa |
| CT11 | RF08 (US06) | M | Sistema | **Dada** uma marcação de B1 às 15:00, **quando** o cliente escolhe as 16:30 pela ligação e confirma, **então** a marcação passa para as 16:30, as 15:00 ficam livres, é enviada uma nova confirmação e a semana tem mais um reagendamento e nenhum cancelamento a mais. | Falha |
| CT12 | RF08 (US06) | M | Integração | **Dado** que as 16:30 ficaram ocupadas depois de o cliente abrir a lista de horas, **quando** confirma o reagendamento, **então** vê um aviso, a marcação fica às 15:00 e nada muda. | Falha |
| CT13 | RF09 (US07) | S | Sistema | **Dado** o limite de 2 horas e uma marcação às 15:00, **quando** o cliente tenta cancelar ou reagendar às 13:30, **então** vê o telefone da barbearia e a marcação não muda. **Dado** o limite 0, **então** pode alterar até às 15:00. | Em parte (só cancelar) |

### EP3: Confirmação e lembretes

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT14 | RF10 (US08), RNF10 | M | Integração | **Dada** uma marcação online de um cliente que deu email, **quando** é guardada, **então** o ecrã mostra a confirmação com a ligação pessoal e, em menos de 1 minuto, o fornecedor de email de teste recebe uma mensagem com o serviço, o barbeiro, o dia, a hora e a ligação. **Dado** um cliente sem email que marca na segunda para quinta, **então** só aparece a confirmação no ecrã e não sai nenhum SMS nesse momento (a ligação segue no lembrete da véspera). | Em parte (envia sempre SMS) |
| CT15 | RF10 (US08), RF13 | M | Integração | **Dada** uma marcação registada por B1 com origem «telefone» e a opção «confirmação por SMS nas marcações dos barbeiros» ativa, **quando** é guardada, **então** o cliente recebe a confirmação por SMS. **Com** a opção desativada, **então** não sai SMS de confirmação, e a ligação pessoal segue no lembrete da véspera. | Em parte (envio opcional, sem regra) |
| CT16 | RF11 (US09) | M | Unitário | **Dado** o texto «Olá {nome}, até amanhã às {hora}. Mudar: {ligacao}», **quando** o proprietário o guarda, **então** vê a pré-visualização com dados de exemplo e o número de caracteres e de SMS. **Dado** um texto com {preco}, **então** não é guardado e o campo é assinalado. | Falha |
| CT17 | RF11 (US09) | M | Unitário | **Dado** um texto de 100 caracteres sem acentos, **quando** é pré-visualizado, **então** indica 1 SMS. **Dado** o mesmo texto com um «ã», **então** indica 2 SMS (risco R8). | Falha |
| CT18 | RF12 (US10), RNF10 | M | Integração | **Dada** uma marcação na terça-feira às 15:00, **quando** chegam segunda às 20:00 e terça às 14:00, **então** sai um lembrete em cada momento, até 5 minutos depois. | Em parte (só véspera, hora fixa) |
| CT19 | RF12 (US10), RF10 | M | Integração | **Dada** uma marcação criada na terça às 14:30 para as 15:00, **então** nenhum dos dois lembretes é enviado e a confirmação sai logo por SMS, com a ligação pessoal (RF10), mesmo que o cliente não tenha dado email. **Dada** uma marcação cancelada antes do lembrete, **então** não recebe lembretes. | Em parte |
| CT20 | RF13 (US11) | S | Integração | **Dados** o lembrete da véspera por SMS e o lembrete de 1 hora antes por email, e um cliente com email, **quando** chegam as duas horas, **então** recebe o primeiro por SMS e o segundo por email. **Dado** um cliente sem email, **então** recebe só o SMS da véspera. | Em parte (sem escolha de canais) |

### EP4: Agenda e marcações feitas pelos barbeiros

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT21 | RF14 (US12), RNF05 | M | Sistema | **Dadas** marcações dos dois barbeiros no dia de teste, **quando** B1 abre a agenda, **então** vê só as suas, por ordem de hora, com cliente e serviço. **Quando** o proprietário abre a agenda, **então** vê as dos dois. | Falha (B1 vê todas) |
| CT22 | RF15 (US13) | M | Sistema | **Dada** uma hora livre de B1, **quando** B1 regista «Cliente Balcão», «913 000 000» e a origem «balcão», **então** a marcação aparece na agenda e na origem dos indicadores. **Dada** uma hora ocupada, **então** o sistema avisa e não regista. | Em parte (sem tipo de origem) |
| CT23 | RF16 (US14) | M | Sistema | **Dada** uma marcação das 10:00 que já passou, **quando** B1 a marca como falta, **então** o estado fica guardado e conta na taxa de faltas e na ficha do cliente. **Dada** outra marcação passada sem estado, **quando** chega o fim do dia, **então** aparece destacada. | Em parte (sem «Concluída» nem destaque) |
| CT24 | RF17 (US15) | S | Sistema | **Dado** um cliente com 25 minutos de atraso, **quando** B1 escolhe «Reagendar», **então** escolhe uma hora livre, o cliente recebe a nova hora e a marcação não conta como falta. **Dado** um atraso de 10 minutos, **então** a opção não aparece. | Falha |

### EP5: Configuração do negócio

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT25 | RF18 (US16) | M | Sistema | **Dado** um serviço novo «Corte criança, 20 min, 12 €», **quando** o proprietário guarda, **então** aparece na página de marcação. **Quando** o desativa, **então** deixa de aparecer e as marcações já feitas com ele mantêm-se. | Passa |
| CT26 | RF19 (US17) | M | Sistema | **Dadas** duas marcações de B1 às 15:00 e às 16:00, **quando** o proprietário bloqueia B1 das 15:00 às 17:00, **então** vê um aviso com as duas marcações listadas, que não são apagadas, e as horas bloqueadas deixam de aparecer aos clientes. | Em parte (avisa, não lista) |
| CT27 | RF20 (US18), RNF05 | M | Sistema | **Dada** uma conta nova para B2, **quando** B2 entra, **então** vê só a sua agenda e não acede às definições. **Quando** o proprietário desativa a conta, **então** B2 não consegue entrar; **quando** a reativa, volta a entrar. | Falha (sem desativar; B2 vê tudo) |

### EP6: Página da barbearia

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT28 | RF21 (US19), RNF15 | M | Sistema | **Dados** um logótipo e as cores #1a1a1a (fundo) e #ffffff (texto), **quando** o proprietário guarda, **então** a página pública passa a usá-los. **Dadas** as cores #777777 e #999999 (contraste inferior a 4,5:1), **então** aparece um aviso antes de guardar. | Falha |
| CT29 | RF22 (US20) | M | Sistema | **Dado** um texto de apresentação novo, **quando** o proprietário guarda, **então** a página mostra-o de imediato. **Dada** a morada vazia, **então** não guarda e assinala o campo. | Em parte |

### EP7: Indicadores

Dados da semana de teste (11 a 17/01/2027, sem folgas nem bloqueios): minutos disponíveis = 2 barbeiros × 42,5 h × 60 = **5 100**.

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT30 | RF23 (US21) | M | Unitário | **Dada** a semana de teste com 120 marcações (18 canceladas, 6 reagendadas, 1 falta) e 3 060 minutos de marcações não canceladas, **quando** o proprietário abre os indicadores, **então** vê: ocupação 60,0 % (3 060 ÷ 5 100), cancelamento 15,0 %, reagendamento 5,0 % e faltas 0,8 %, para a barbearia e para cada barbeiro. | Em parte (sem reagendamento; outra fórmula) |
| CT31 | RF23 (US21) | M | Sistema | **Dada** a semana anterior com ocupação de 55,0 %, **quando** o proprietário vê a semana de teste, **então** a ocupação aparece com «+5,0 pp» em relação à semana anterior. | Falha |
| CT32 | RF24 (US22) | S | Unitário | **Dada** a meta de 80 % e a ocupação de 60,0 %, **quando** o proprietário abre os indicadores, **então** vê «faltam 20,0 pp para a meta». | Falha |
| CT33 | RF25 (US23) | S | Unitário | **Dadas** 50 marcações (32 online, 10 por telefone, 5 por mensagem e 3 ao balcão), **então** a origem mostra 64 %, 20 %, 10 % e 6 %. | Em parte (só online) |
| CT34 | RF26 | S | Unitário | **Dada** uma marcação de 30 min cancelada às 10:00 com B1 e, depois do cancelamento, uma nova marcação às 10:00 com B1, **então** as vagas reocupadas são 100 %. **Dada** uma marcação de 45 min cancelada e uma nova de 30 min no mesmo horário, **então** são 66,7 % (30 ÷ 45). | Falha |

### EP8: Cliente e dados pessoais

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT35 | RF27 (US24) | S | Sistema | **Dado** um cliente com 5 marcações anteriores, 1 falta e 2 cancelamentos, **quando** B1 abre uma nova marcação dele, **então** vê 5, 1 e 2. | Em parte (sem cancelamentos) |
| CT36 | RF28 (US25) | S | Integração | **Dado** um cliente com 4 marcações passadas, **quando** o proprietário o apaga, **então** o nome, o telemóvel, o email e as notas deixam de existir na base de dados, as mensagens desse cliente na fila ficam sem destino nem texto, as 4 marcações ficam sem dados pessoais e os indicadores da semana não mudam. **Dada** a reposição de uma cópia de segurança anterior, **então** o apagamento é aplicado de novo. | Falha |
| CT37 | RF29 (US26) | M | Sistema | **Dado** um pedido de apagamento recebido a 12/01/2027, **quando** o proprietário o executa a 13/01/2027, **então** ficam registadas as duas datas, os dados são apagados como em CT36 e é enviada uma mensagem ao cliente. | Falha |

### EP9: Vagas libertadas

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT38 | RF30 (US27) | C | Sistema | **Dados** dois clientes em lista de espera para B1 no dia de teste, **quando** uma marcação de B1 nesse dia é cancelada, **então** os dois recebem a hora livre e a ligação; o primeiro a marcar fica com a hora e o segundo vê que já está ocupada. | Falha |

### Casos acrescentados depois do parecer da E7 (29/12/2026)

| ID | Requisito (US) | Prior. | Nível | Dado / Quando / Então | v0 |
| --- | --- | --- | --- | --- | --- |
| CT50 | RF31 (US28), RNF05 | M | Sistema | **Dada** a conta de B1, **quando** entra com a palavra-passe certa, **então** vê a sua agenda; com a errada, não entra. **Quando** pede para recuperar a palavra-passe, **então** recebe por email uma ligação que funciona uma só vez e deixa de funcionar ao fim de 1 hora. **Quando** termina sessão, **então** a sessão deixa de funcionar também noutro separador. | Em parte (sem recuperação) |
| CT51 | RF02 (US02) | M | Unitário | **Dado** o passo de 15 minutos e o bloco 09:30–13:00, **quando** o cliente pede as horas de «Corte» (30 min) sem marcações, **então** as horas são 09:30, 09:45, 10:00, … até 12:30. **Com** o passo de 30 minutos, **então** são 09:30, 10:00, … até 12:30. | Passa |
| CT52 | RF17 (US15) | S | Sistema | **Dada** uma marcação de B1 às 15:00 e um pedido do cliente por telefone, **quando** B1 a muda para as 17:00, **então** as 15:00 ficam livres, o cliente recebe a nova hora e a semana tem mais um reagendamento e nenhum cancelamento a mais. | Falha |
| CT53 | RF32 (US29) | S | Sistema | **Dada** uma marcação criada, **quando** o cliente escolhe «Adicionar ao calendário» na confirmação ou na ligação pessoal, **então** descarrega um ficheiro .ics que, aberto no Google Calendar e no calendário do iPhone, cria o evento com o serviço, o barbeiro, a morada e a hora certa (hora de Lisboa). | Passa |

## 5. Casos de teste dos requisitos não funcionais

| ID | Requisito | Prior. | Dado / Quando / Então ou método | Critério |
| --- | --- | --- | --- | --- |
| CT39 | RNF05 | M | **Dado** um pedido direto a uma página ou ação da área de gestão sem sessão, e outro com a sessão de B1 a alterar as definições ou a agenda de B2, **então** os dois são recusados pelo servidor. | Todos recusados |
| CT40 | RNF07 | M | Pedir a página por HTTP e inspecionar a tabela de contas na base de dados de teste. | Redireciona para HTTPS; palavras-passe só em hash |
| CT41 | RNF08 | M | **Dadas** três marcações do mesmo telemóvel na mesma hora, **quando** é pedida a quarta, **então** é recusada. **Dadas** três marcações feitas na mesma hora a partir do mesmo endereço IP, com telemóveis diferentes, **quando** é pedida a quarta, **então** também é recusada. | Quarta recusada nos dois casos |
| CT42 | RNF10 | M | **Dado** que o fornecedor de teste devolve um erro, **quando** sai uma confirmação, **então** a falha fica registada e visível ao proprietário, e a marcação mantém-se. | Falha registada |
| CT43 | RNF11 | M | **Com** a data do sistema a 26/03/2027 (antes da mudança para a hora de verão, a 28/03), **quando** o cliente pede as horas de terça-feira, 30/03/2027, **então** a primeira hora é 09:30, e o lembrete da véspera de uma marcação nesse dia sai na segunda, 29/03, às 20:00. | Horas certas nos dois casos |
| CT44 | RNF12 | M | Marcar, cancelar e ver a agenda no Safari (iOS) e no Chrome (Android) atuais, com 360 px de largura. | Tudo funciona, sem deslocamento horizontal |
| CT45 | RNF13, RNF14 | M / S | Sessão com 5 utilizadores que nunca usaram a página: marcar um corte sem ajuda, cronometrado; no fim, questionário SUS (Brooke, 1996). O proprietário faz o mesmo na área de gestão. | Mediana abaixo de 1 minuto; SUS de pelo menos 70 |
| CT46 | RNF16 | S | Com 4 500 marcações fictícias, pedir 100 vezes as horas livres de um dia. | Percentil 95 abaixo de 2 segundos |
| CT47 | RNF17 | M | O proprietário, sozinho, altera o texto do lembrete e o preço de um serviço. | Consegue sem ajuda |
| CT48 | RNF01, RNF02 | M | Inspeção do formulário de marcação. | Só nome e telemóvel obrigatórios; aviso de privacidade visível antes de confirmar |
| CT49 | RNF03 | M | **Dado** um cliente fictício sem marcações há mais do que o prazo definido, **quando** corre o apagamento automático, **então** os dados pessoais são apagados e as marcações ficam sem eles. | Apagado; indicadores iguais |

**Meta do SUS.** A meta de 70 (RNF14) segue Bangor et al. (2008). Com cerca de 2 300 questionários, os autores encontraram uma média próxima de 70 e consideram aceitáveis os sistemas acima desse valor. A meta pede, por isso, que a página fique pelo menos na média.

**Verificados por lista, sem caso de teste:**
- RNF04 (subcontratantes): termos de tratamento de dados e localização dos dados de cada fornecedor;
- RNF18 (entrega e documentação): lista de entrega ao proprietário;
- RNF19 (custo): estimativa mensal do documento 21, comparada com os 33 € da BUK.

O RNF06 é verificado em CT08 e CT10, o RNF09 em CT07 e o RNF15 em CT28.

## 6. Resumo

| | Casos | Requisitos cobertos |
| --- | --- | --- |
| Requisitos funcionais | 42 (CT01–CT38 e CT50–CT53) | RF01–RF32, todos com pelo menos um caso |
| Requisitos não funcionais | 11 (CT39–CT49) e 3 listas | RNF01–RNF19, todos |
| **Total** | **53** | |

| Resultado esperado no v0 (casos dos RF) | Casos |
| --- | --- |
| Passa | 11 |
| Em parte | 14 |
| Falha | 17 |

A ligação completa entre User Stories, requisitos, casos de uso e casos de teste fica na matriz de rastreabilidade (documento 26, E8).

## 7. Registo da execução

Cada execução fica registada numa tabela com a data, quem executou, o resultado (Passou, Falhou ou Bloqueado) e, se falhou, a ligação para o item do quadro com o defeito. A tabela começa a ser preenchida no primeiro sprint de desenvolvimento.

| Caso | Data | Executado por | Resultado | Defeito |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |
