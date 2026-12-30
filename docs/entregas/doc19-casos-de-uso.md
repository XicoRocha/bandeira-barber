# Documento 19: Casos de uso (diagrama e especificação)

Entrega E6 (13/12/2026). Corresponde à secção 2.8 do relatório (diagrama e lista) e ao Anexo B (especificação).

Os casos de uso agrupam os requisitos funcionais do documento 17 em interações completas entre um ator e o sistema. Todos os requisitos (RF01 a RF32) estão cobertos por pelo menos um caso de uso (secção 3). A prioridade de cada caso de uso é a mais alta dos requisitos que cobre.

## 1. Atores

| Ator | Tipo | Descrição |
| --- | --- | --- |
| Cliente | Principal | Marca, cancela e reagenda sem conta, com o nome e o telemóvel |
| Barbeiro | Principal | Tem conta; gere a sua agenda do dia |
| Proprietário | Principal | Tem conta; faz tudo o que o barbeiro faz (generalização) e gere a barbearia |
| Temporizador | Secundário (sistema) | Dispara os lembretes no momento definido |
| Fornecedor de mensagens | Secundário (sistema externo) | Entrega os SMS e os emails; é escolhido na E7 |

## 2. Diagrama

![Diagrama de casos de uso](casos-de-uso.png)

Ficheiros: `casos-de-uso.png` (imagem) e `casos-de-uso.dot` (fonte em Graphviz, para poder ser alterado).

Todos os casos de uso do barbeiro e do proprietário exigem sessão iniciada (UC00). Para não sobrecarregar o diagrama, o «include» de UC00 só está desenhado em UC07; nos restantes aparece como pré-condição na especificação.

## 3. Lista de casos de uso

| ID | Caso de uso | Ator principal | Requisitos | Prior. |
| --- | --- | --- | --- | --- |
| UC00 | Iniciar sessão | Barbeiro, proprietário | RF20, RF31; RNF05 | M |
| UC01 | Consultar serviços e horas livres | Cliente (incluído em UC02 e UC04) | RF01, RF02, RF03 | M |
| UC02 | Marcar online | Cliente | RF01–RF06, RF10, RF32 | M |
| UC03 | Cancelar marcação | Cliente | RF06, RF07, RF09 | M |
| UC04 | Reagendar marcação | Cliente | RF06, RF08, RF09 | M |
| UC05 | Enviar confirmação e lembretes | Temporizador | RF10, RF12, RF13 | M |
| UC06 | Configurar mensagens | Proprietário | RF11, RF12, RF13 | M |
| UC07 | Consultar agenda do dia | Barbeiro | RF14 | M |
| UC08 | Registar marcação (telefone, balcão, sem marcação) | Barbeiro | RF10, RF15 | M |
| UC09 | Registar estado (concluída, falta, atraso) | Barbeiro | RF16, RF17 | M |
| UC10 | Gerir serviços | Proprietário | RF18 | M |
| UC11 | Gerir horários, folgas e bloqueios | Proprietário | RF19 | M |
| UC12 | Gerir contas de barbeiro | Proprietário | RF20 | M |
| UC13 | Personalizar a página | Proprietário | RF21, RF22 | M |
| UC14 | Consultar indicadores | Proprietário | RF23, RF24, RF25, RF26 | M |
| UC15 | Consultar histórico do cliente | Barbeiro | RF27 | S |
| UC16 | Apagar dados de cliente | Proprietário | RF28, RF29 | M |
| UC17 | Entrar em lista de espera | Cliente | RF30 | C |

Cobertura: RF01 a RF32 aparecem todos na coluna «Requisitos». A coluna indica todos os requisitos de cada caso de uso, incluindo os que vêm de casos de uso incluídos (UC01 em UC02), e coincide com o campo «Requisitos» das especificações da secção 4 (alinhado a 30/12/2026, parecer da E7). A matriz de rastreabilidade completa (User Story → requisito → caso de uso → caso de teste) é o documento 26.

## 4. Especificação dos casos de uso principais

Especificam-se em detalhe os casos de uso que concretizam as prioridades do proprietário: marcar, cancelar e reagendar sem esforço, a agenda com as marcações feitas pelos barbeiros, a página com a identidade da barbearia e os indicadores de ocupação, e ainda o apagamento de dados (UC16), que é Must por ser uma obrigação legal. Os restantes estão descritos de forma resumida na secção 5.

### UC02 Marcar online

| | |
| --- | --- |
| **Ator principal** | Cliente |
| **Objetivo** | Marcar um serviço sem criar conta |
| **Pré-condições** | Há pelo menos um serviço ativo e um barbeiro com horário definido |
| **Pós-condições** | A marcação fica ativa, a hora deixa de estar livre e é enviada a confirmação (UC05) |
| **Requisitos** | RF01–RF06, RF10, RF32 |

**Fluxo principal**
1. O cliente abre a página da barbearia e escolhe «Marcar».
2. O sistema mostra os serviços ativos, com o preço e a duração (UC01).
3. O cliente escolhe o serviço e o barbeiro, ou «qualquer barbeiro».
4. O cliente escolhe o dia; o sistema mostra as horas livres (UC01).
5. O cliente escolhe a hora e indica o nome e o telemóvel.
6. O sistema valida o telemóvel, confirma que a hora continua livre e cria a marcação com uma ligação pessoal.
7. O sistema mostra o resumo, com a opção «Adicionar ao calendário» (RF32), e envia a confirmação (UC05).

**Fluxos alternativos**
- 4a. Não há horas livres nesse dia: o sistema sugere o dia seguinte com horas livres (e, se existir, a lista de espera, UC17).
- 6a. Telemóvel inválido: o sistema mostra o erro e volta ao passo 5.
- 6b. A hora foi ocupada entretanto por outro cliente: o sistema avisa e volta ao passo 4, sem criar a marcação.

Nota: no passo 6 o sistema valida o formato do telemóvel (móvel, português ou estrangeiro), mas não confirma que o número é do cliente com um código por SMS. A confirmação custaria um SMS por marcação e um passo a mais no formulário (RNF13, RNF19); o abuso é limitado pelo RNF08 e um número errado só faz com que o cliente não receba o lembrete (decisão de 30/12/2026, parecer da E7).

### UC03 Cancelar marcação

| | |
| --- | --- |
| **Ator principal** | Cliente |
| **Objetivo** | Cancelar sem telefonar nem procurar o email |
| **Pré-condições** | O cliente tem a ligação pessoal de uma marcação ativa |
| **Pós-condições** | A marcação fica cancelada, a hora fica livre e o barbeiro vê a alteração |
| **Requisitos** | RF06, RF07, RF09 |

**Fluxo principal**
1. O cliente abre a ligação pessoal (na confirmação ou no lembrete).
2. O sistema mostra a marcação e as opções «Cancelar» e «Reagendar».
3. O cliente escolhe «Cancelar» e confirma.
4. O sistema cancela a marcação, liberta a hora e atualiza a agenda do barbeiro.
5. Se houver clientes em lista de espera para esse dia, o sistema avisa-os (UC05).

**Fluxos alternativos**
- 2a. A marcação já passou ou já foi cancelada: o sistema mostra que já não é possível alterar e indica o telefone da barbearia.
- 3a. Falta menos tempo do que o limite definido pelo proprietário: o sistema não deixa cancelar online e indica o telefone da barbearia.
- 1a. O código da ligação não é válido: o sistema mostra um erro, sem indicar se a marcação existe.

### UC04 Reagendar marcação

| | |
| --- | --- |
| **Ator principal** | Cliente |
| **Objetivo** | Mudar a hora sem perder a marcação |
| **Pré-condições** | O cliente tem a ligação pessoal de uma marcação ativa |
| **Pós-condições** | A marcação passa para a nova hora, a hora antiga fica livre, é enviada nova confirmação e a alteração conta como reagendamento |
| **Requisitos** | RF06, RF08, RF09 |

**Fluxo principal**
1. O cliente abre a ligação pessoal e escolhe «Reagendar».
2. O sistema mostra as horas livres do mesmo serviço e barbeiro (UC01).
3. O cliente escolhe a nova hora e confirma.
4. O sistema confirma que a hora continua livre, muda a marcação e liberta a hora antiga.
5. O sistema envia a nova confirmação (UC05).

**Fluxos alternativos**
- 2a. O cliente prefere outro barbeiro: o sistema mostra as horas livres desse barbeiro.
- 3a. Falta menos tempo do que o limite definido: igual a UC03, 3a.
- 4a. A hora foi ocupada entretanto: o sistema avisa e volta ao passo 2; a marcação original mantém-se.

### UC05 Enviar confirmação e lembretes

| | |
| --- | --- |
| **Ator principal** | Temporizador (lembretes); o próprio sistema (confirmações) |
| **Ator secundário** | Fornecedor de mensagens |
| **Objetivo** | Avisar o cliente da marcação, com a ligação pessoal |
| **Pré-condições** | Há pelo menos um canal ativo e um texto definido (UC06) |
| **Pós-condições** | A mensagem foi entregue ao fornecedor e o envio fica registado |
| **Requisitos** | RF10, RF12, RF13 |

**Fluxo principal (lembrete)**
1. O temporizador assinala o momento de um lembrete (por exemplo, véspera às 20:00).
2. O sistema seleciona as marcações ativas a que esse lembrete se aplica.
3. Para cada uma, o sistema preenche o texto com os campos automáticos e a ligação pessoal.
4. O sistema entrega a mensagem ao fornecedor pelo canal ativo e regista o envio.

**Fluxos alternativos**
- 2a. A marcação foi criada depois do momento do lembrete ou foi cancelada: o lembrete não é enviado. Se foi criada depois do lembrete por SMS, a ligação pessoal já seguiu na confirmação por SMS (ver abaixo).
- 4a. O cliente não tem contacto para o canal ativo (por exemplo, email): o sistema usa o outro canal ativo, se houver.
- 4b. O fornecedor recusa o envio: o sistema regista a falha e tenta de novo; a falha fica visível ao proprietário.

A confirmação segue os passos 3 e 4, disparada pela criação ou alteração de uma marcação (UC02, UC04 e UC08). Se a marcação for criada depois do momento do lembrete por SMS (por exemplo, no próprio dia), a confirmação sai por SMS com a ligação pessoal, em vez do lembrete, mesmo que o cliente não tenha dado email (RF10).

### UC08 Registar marcação feita pelo barbeiro

| | |
| --- | --- |
| **Ator principal** | Barbeiro |
| **Objetivo** | Ter no mesmo sistema as marcações feitas por telefone, por mensagem, ao balcão e os clientes sem marcação |
| **Pré-condições** | Sessão iniciada (UC00) |
| **Pós-condições** | A marcação aparece na agenda com a sua origem e conta nos indicadores |
| **Requisitos** | RF15, RF10 |

**Fluxo principal**
1. Na agenda, o barbeiro escolhe uma hora livre e «Nova marcação».
2. Indica o serviço, o nome, o telemóvel e a origem (telefone, mensagem, balcão ou sem marcação).
3. O sistema confirma que a hora está livre e cria a marcação.
4. Se houver telemóvel, o sistema envia a confirmação com a ligação pessoal (UC05).

**Fluxos alternativos**
- 3a. A hora está ocupada: o sistema avisa e não regista.
- 2a. O cliente já existe (mesmo telemóvel): o sistema associa a marcação à ficha existente.

### UC09 Registar estado da marcação

| | |
| --- | --- |
| **Ator principal** | Barbeiro |
| **Objetivo** | Que os indicadores reflitam o que aconteceu |
| **Pré-condições** | Sessão iniciada; marcação cuja hora já chegou |
| **Pós-condições** | A marcação fica concluída, falta ou reagendada |
| **Requisitos** | RF16, RF17 |

**Fluxo principal**
1. O barbeiro abre a marcação na agenda.
2. Escolhe «Concluída» ou «Falta».
3. O sistema guarda o estado, que passa a contar nos indicadores e na ficha do cliente.

**Fluxos alternativos**
- 2a. O cliente chegou mais atrasado do que o limite (20 minutos por omissão): o barbeiro escolhe «Reagendar por atraso», escolhe uma nova hora livre e o cliente recebe a nova hora; a marcação original não conta como falta.
- 2b. O cliente pede, por telefone ou ao balcão, para mudar a hora: o barbeiro escolhe «Reagendar», escolhe uma nova hora livre e o cliente recebe a nova hora; conta como reagendamento, e não como cancelamento (RF17).
- 3a. No fim do dia há marcações sem estado: o sistema destaca-as na agenda.

### UC13 Personalizar a página

| | |
| --- | --- |
| **Ator principal** | Proprietário |
| **Objetivo** | Uma página com a identidade da barbearia, diferente das plataformas genéricas |
| **Pré-condições** | Sessão iniciada como proprietário |
| **Pós-condições** | A página pública usa o logótipo, as fotografias, as cores e os textos escolhidos |
| **Requisitos** | RF21, RF22 |

**Fluxo principal**
1. O proprietário abre «Página da barbearia».
2. Carrega o logótipo e as fotografias e escolhe as cores.
3. Edita a apresentação, a morada, o horário e os contactos.
4. O sistema mostra uma pré-visualização.
5. O proprietário guarda; a página pública passa a usar as novas definições.

**Fluxos alternativos**
- 4a. O contraste entre o texto e o fundo é insuficiente: o sistema avisa antes de guardar.
- 5a. Falta a morada ou o telefone: o sistema não guarda e assinala o campo.
- 2a. A imagem tem um formato ou tamanho não aceite: o sistema recusa e indica os formatos aceites.

### UC14 Consultar indicadores

| | |
| --- | --- |
| **Ator principal** | Proprietário |
| **Objetivo** | Saber se a agenda está a encher e acompanhar a meta de ocupação |
| **Pré-condições** | Sessão iniciada como proprietário |
| **Pós-condições** | Nenhuma (só consulta) |
| **Requisitos** | RF23–RF26 |

**Fluxo principal**
1. O proprietário abre «Indicadores».
2. O sistema mostra, para a semana atual, a taxa de ocupação, de cancelamento, de reagendamento e de faltas, por barbeiro e para a barbearia, com as fórmulas do documento 17, e a comparação com a semana anterior.
3. O sistema mostra a ocupação ao lado da meta definida e a diferença.
4. O proprietário muda o período ou o barbeiro; o sistema recalcula.

**Fluxos alternativos**
- 3a. Não há meta definida: o sistema mostra só os valores e sugere definir a meta.
- 2a. O período não tem marcações: o sistema indica que não há dados, em vez de mostrar 0 %.

### UC16 Apagar dados de cliente

| | |
| --- | --- |
| **Ator principal** | Proprietário |
| **Objetivo** | Cumprir um pedido de apagamento ou o prazo de conservação, sem perder os indicadores |
| **Pré-condições** | Sessão iniciada como proprietário; o cliente existe |
| **Pós-condições** | O nome, o telemóvel e o email deixam de existir; as marcações passadas ficam sem dados pessoais e continuam a contar nos indicadores; ficam registadas a data do pedido e a da execução |
| **Requisitos** | RF28, RF29; RNF03 |

**Fluxo principal**
1. O proprietário abre a ficha do cliente e escolhe «Apagar dados do cliente».
2. Indica se o apagamento é a pedido do cliente e, nesse caso, a data do pedido.
3. O sistema mostra quantas marcações passadas ficam sem dados pessoais e pede confirmação.
4. O proprietário confirma.
5. O sistema elimina os dados pessoais, desliga as marcações do cliente e regista a data da execução.
6. Se foi a pedido, o sistema envia ao cliente uma mensagem a confirmar o apagamento, antes de eliminar o contacto.

**Fluxos alternativos**
- 3a. O cliente tem marcações futuras: o sistema lista-as e pede ao proprietário que as cancele, antes de apagar.
- 5a. O apagamento é automático, por o cliente não ter marcações há mais do que o prazo definido (RNF03): o sistema faz os passos 5 e 6 sem pedido e regista-o como automático.

## 5. Casos de uso resumidos

| ID | Descrição |
| --- | --- |
| UC00 | O barbeiro ou o proprietário entra com as suas credenciais; o sistema verifica o papel em cada pedido (RNF05). Contas desativadas não entram. Quem esqueceu a palavra-passe pede uma ligação de recuperação por email, de uso único e válida durante 1 hora; terminar sessão invalida-a no servidor (RF31). |
| UC01 | O sistema mostra os serviços ativos e calcula as horas livres (RF02, RF03). É incluído em UC02 e UC04. |
| UC06 | O proprietário escreve o texto da confirmação e dos lembretes com campos automáticos, define a antecedência de cada lembrete e ativa os canais; o sistema mostra a pré-visualização e recusa campos desconhecidos. |
| UC07 | O barbeiro vê as suas marcações do dia por ordem de hora; o proprietário vê as de todos. |
| UC10 | O proprietário cria, edita e desativa serviços; os desativados deixam de aparecer, mas as marcações feitas mantêm-se. |
| UC11 | O proprietário define o horário de cada barbeiro, as folgas e os bloqueios; se um bloqueio coincidir com marcações, o sistema lista-as sem as apagar. |
| UC12 | O proprietário cria, desativa e reativa contas de barbeiro. |
| UC15 | Ao abrir uma marcação, o barbeiro vê as marcações, faltas e cancelamentos anteriores do cliente. |
| UC17 | O cliente inscreve-se na lista de espera de um dia e de um barbeiro; quando há um cancelamento, é avisado (UC03, passo 5). |

## 6. Validação

Os casos de uso derivam dos requisitos (documento 17) e das User Stories (documento 16), que detalham os épicos validados pelo proprietário a 9/12/2026. Os casos de uso em si ainda não foram apresentados ao proprietário: são revistos com ele na estimativa e priorização (documento 24, entrega E8). Os casos de teste correspondentes são escritos na E7 (documento 23).
