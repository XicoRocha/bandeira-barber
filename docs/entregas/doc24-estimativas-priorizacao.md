# Documento 24: Estimativas e priorização

Entrega E8 (3/1/2027). Corresponde à secção 3.4 do relatório.

Revisão de 2/1/2027, depois da revisão de João Mouta: o T3 passa para antes da US08, porque a confirmação por email precisa da ligação ao fornecedor; a US02 passa de 2 para 1 ponto, porque o protótipo já tem o passo das horas (configurável, 15 minutos por omissão).

Este documento estima o esforço de cada User Story e de cada tarefa técnica e ordena o Product Backlog para o desenvolvimento do MVP. O desenvolvimento não faz parte desta unidade curricular: como os dois elementos fazem estágio no 2.º semestre, o projeto fica pelo planeamento, como definiu o orientador. A equipa pretende desenvolver o MVP para o proprietário fora da unidade curricular, em paralelo com o estágio, e as estimativas servem para planear esse trabalho (documento 27) e para o proprietário saber o seu tamanho. A ordem resulta da prioridade MoSCoW (documento 16), do valor para o proprietário e para as metas (documento 14) e das dependências entre itens. A divisão em sprints está no documento 27.

## 1. Método de estimativa

- **Pontos de história, relativos.** Cada item recebe pontos da escala 1, 2, 3, 5, 8 e 13. Os pontos medem o esforço relativo (trabalho, complexidade e incerteza), não horas.
- **Ponto de partida: o protótipo v0.** O esforço é o que falta fazer em relação ao protótipo, segundo a comparação do documento 22. Um requisito já cumprido no protótipo vale pouco (adaptar e testar); um em falta vale mais.
- **História de referência.** A US14 (marcar concluída ou falta) vale 2 pontos: o protótipo já tem o botão «Faltou» e falta o estado «Concluída» e o destaque no fim do dia. As outras foram estimadas por comparação com ela.
- **Quem estimou.** As estimativas foram propostas por Francisco Rocha a 29/12/2026 e são revistas por João Mouta, item a item (como no Planning Poker), antes do primeiro sprint de desenvolvimento. As diferenças de mais de um valor da escala são discutidas e registadas.
- **Tarefas técnicas.** O servidor, o esquema da base de dados, a fila de mensagens e os testes automáticos não são User Stories, mas são condição de várias. Ficam no Product Backlog como tarefas técnicas (T1 a T4), também estimadas.

## 2. Estimativas

### 2.1 User Stories

| US | Épico | Prior. | Estado no v0 (doc. 22) | Pontos | Valor | Porquê |
| --- | --- | --- | --- | --- | --- | --- |
| US01 | EP1 | M | Cumprido (RF01) | 1 | Alto | Base da marcação online (H2) |
| US02 | EP1 | M | Cumprido (RF02, RF03, com o passo configurável de 15 minutos) | 1 | Alto | Base da marcação online (H2) |
| US03 | EP1 | M | Em parte (RF04: aceita números fixos) | 2 | Alto | Marcar sem conta (H2) |
| US04 | EP1 | M | Cumprido (RF05) | 1 | Alto | Sem marcações duplicadas (RNF09) |
| US05 | EP2 | M | Em parte (RF06) e cumprido (RF07) | 2 | Alto | Cancelar sem procurar o email (H1) |
| US06 | EP2 | M | Em falta (RF08) | 5 | Alto | Reagendar em vez de cancelar (H1); diferença face à BUK |
| US07 | EP2 | S | Em parte (RF09) | 2 | Médio | Tempo para voltar a ocupar a vaga |
| US08 | EP3 | M | Em parte (RF10: envia sempre SMS) | 3 | Alto | Ligação pessoal chega ao cliente |
| US09 | EP3 | M | Em falta (RF11) | 8 | Alto | Mensagens com o tom da barbearia (pedido do proprietário) |
| US10 | EP3 | M | Em parte (RF12: um só lembrete fixo) | 8 | Alto | Lembretes reduzem faltas e cancelamentos tardios |
| US11 | EP3 | S | Em parte (RF13) | 3 | Médio | Controlar o custo dos SMS (RNF19) |
| US12 | EP4 | M | Em parte (RF14: todos veem tudo) | 2 | Alto | Agenda de cada barbeiro (RNF05) |
| US13 | EP4 | M | Em parte (RF15: sem tipo de origem) | 2 | Alto | Tudo no mesmo sistema; mede H2 |
| US14 | EP4 | M | Em parte (RF16) | 2 | Alto | Sem estados não há indicadores (OE7) |
| US15 | EP4 | S | Em falta (RF17) | 3 | Médio | Reagendar a pedido ou por atraso sem contar como falta |
| US16 | EP5 | M | Cumprido (RF18) | 1 | Alto | Oferta atual na página |
| US17 | EP5 | M | Em parte (RF19) | 2 | Alto | Só horas reais |
| US18 | EP5 | M | Em parte (RF20) | 3 | Alto | Acesso de cada barbeiro (RNF05) |
| US19 | EP6 | M | Em falta (RF21) | 8 | Alto | Principal razão do proprietário para trocar (H4) |
| US20 | EP6 | M | Em parte (RF22) | 2 | Médio | Informação certa na página |
| US21 | EP7 | M | Em parte (RF23) e em falta (RF26) | 8 | Alto | Medir a meta de ocupação (OE7) |
| US22 | EP7 | S | Em falta (RF24) | 2 | Médio | Acompanhar a meta |
| US23 | EP7 | S | Em parte (RF25) | 2 | Médio | Medir H2 |
| US24 | EP8 | S | Em parte (RF27) | 2 | Médio | Saber quem costuma faltar (pedido do proprietário) |
| US25 | EP8 | S | Em falta (RF28) | 5 | Médio | Histórico mantém-se depois do apagamento |
| US26 | EP8 | M | Em falta (RF29) | 3 | Alto | Obrigação legal (RGPD) |
| US27 | EP9 | C | Em falta (RF30) | 8 | Baixo | Hipótese H3, ainda não validada |
| US28 | EP5 | M | Em parte (só iniciar sessão; RF31) | 3 | Alto | Acesso seguro à gestão (RNF05, RNF07) |
| US29 | EP2 | S | Cumprido (RF32: o v0 já gera o ficheiro de calendário) | 1 | Médio | Pedido do proprietário na validação de 29/12/2026 |

A US29 também é nova: o proprietário pediu, na validação de 29/12/2026, que os clientes possam adicionar a marcação ao calendário (RF32). O protótipo v0 já gera o ficheiro de calendário, por isso vale 1 ponto.

A US28 é nova: «Como barbeiro ou proprietário, quero iniciar e terminar sessão e recuperar a palavra-passe, para entrar na gestão em segurança.» Responde ao parecer da E7, que notou que o UC00 não tinha requisito próprio, e liga-se ao novo RF31. O protótipo já tem o início de sessão; falta terminar sessão em todos os dispositivos e recuperar a palavra-passe por email.

### 2.2 Tarefas técnicas

| ID | Tarefa | Pontos | Requisitos |
| --- | --- | --- | --- |
| T1 | Servidor na UE, HTTPS e cópias de segurança diárias (doc. 21, alojamento H1) | 5 | RNF04, RNF07, RNF18 |
| T2 | Esquema da base de dados com as diferenças do doc. 21 (alterações, mensagens, origens, apagamento) | 5 | RNF09; RF23, RF26, RF28 |
| T3 | Fila de mensagens e ligação aos fornecedores de email (Brevo) e SMS (Infobip), em modo de teste | 5 | RNF10; RF10, RF12 |
| T4 | Testes automáticos e integração contínua no repositório | 3 | Doc. 23; DoD |

### 2.3 Totais

| Grupo | Itens | Pontos |
| --- | --- | --- |
| User Stories Must | 20 | 67 |
| Tarefas técnicas | 4 | 18 |
| **MVP (Must + técnicas)** | **24** | **85** |
| User Stories Should | 8 | 20 |
| User Stories Could | 1 | 8 |
| **Total** | **33** | **113** |

## 3. Capacidade e duração

A velocidade ainda não é conhecida, porque nenhum sprint de desenvolvimento foi feito. Como hipótese, com os dois elementos a cerca de 8 horas por semana cada um, em paralelo com o estágio, e sprints de 2 semanas, são entregues entre 12 e 16 pontos por sprint. Com essa hipótese, o MVP (85 pontos) precisa de 6 a 8 sprints, ou seja, 12 a 16 semanas. A velocidade real é medida no primeiro sprint e a previsão é refeita em cada Sprint Review (documento 27).

## 4. Priorização

A ordem do Product Backlog segue três regras, por esta ordem:

1. **MoSCoW.** Todos os itens Must vêm antes dos Should, e estes antes do Could. As exceções de prioridade estão justificadas no documento 16.
2. **Dependências.** Um item só entra depois daqueles de que depende. O servidor, os testes automáticos e o esquema (T1, T4, T2) vêm primeiro; o início de sessão e as contas (US28, US18) vêm antes da gestão; os serviços e os horários (US16, US17) vêm antes das horas livres (US02); a fila de mensagens e a ligação aos fornecedores (T3) vêm antes da confirmação (US08) e dos lembretes (US10).
3. **Valor.** Entre itens do mesmo nível e sem dependências, vem primeiro o de maior valor para o proprietário e para as metas de ocupação e cancelamentos (hipóteses H1 a H4 do documento 14).

| Ordem | Item | Prior. | Pontos | Acumulado |
| --- | --- | --- | --- | --- |
| 1 | T1 | Técnica | 5 | 5 |
| 2 | T4 | Técnica | 3 | 8 |
| 3 | T2 | Técnica | 5 | 13 |
| 4 | US28 | M | 3 | 16 |
| 5 | US18 | M | 3 | 19 |
| 6 | US16 | M | 1 | 20 |
| 7 | US17 | M | 2 | 22 |
| 8 | US01 | M | 1 | 23 |
| 9 | US02 | M | 1 | 24 |
| 10 | US03 | M | 2 | 26 |
| 11 | US04 | M | 1 | 27 |
| 12 | US05 | M | 2 | 29 |
| 13 | T3 | Técnica | 5 | 34 |
| 14 | US08 | M | 3 | 37 |
| 15 | US12 | M | 2 | 39 |
| 16 | US13 | M | 2 | 41 |
| 17 | US14 | M | 2 | 43 |
| 18 | US06 | M | 5 | 48 |
| 19 | US10 | M | 8 | 56 |
| 20 | US09 | M | 8 | 64 |
| 21 | US19 | M | 8 | 72 |
| 22 | US20 | M | 2 | 74 |
| 23 | US21 | M | 8 | 82 |
| 24 | US26 | M | 3 | 85 |
| 25 | US11 | S | 3 | 88 |
| 26 | US07 | S | 2 | 90 |
| 27 | US15 | S | 3 | 93 |
| 28 | US24 | S | 2 | 95 |
| 29 | US22 | S | 2 | 97 |
| 30 | US23 | S | 2 | 99 |
| 31 | US25 | S | 5 | 104 |
| 32 | US29 | S | 1 | 105 |
| 33 | US27 | C | 8 | 113 |

O MVP fica completo no item 24 (US26), com 85 pontos acumulados. Os itens 25 a 33 são os Should e o Could, que entram depois do MVP.

## 5. Validação pelo proprietário

- Os nove épicos foram validados pelo proprietário a 9/12/2026 (documento 15).
- A 21/12/2026 foram-lhe enviados por WhatsApp o resumo do que a aplicação faz (as User Stories em linguagem simples), as metas, os custos, a pergunta sobre quem mantém o servidor e os seis wireframes. Respondeu a 29/12/2026 ([registo](../entrevistas/2026-12-29-P1-validacao.md)):
  - concorda com o que a aplicação faz e pede que os clientes possam adicionar a marcação ao calendário (US29, Should);
  - aceita a meta de ocupação;
  - escolhe o cenário B das mensagens (email e SMS só na véspera), o que confirma o RF10, o RF13 e o RNF19;
  - delega na equipa a manutenção do servidor (T1);
  - considera que os wireframes «fazem todo o sentido».
- Não lhe foram apresentados os pontos nem a ordem item a item, por serem técnicos. A ordem segue as prioridades que ele validou (épicos a 9/12 e o resumo a 29/12) e as dependências técnicas.

## 6. Limitações

- Os pontos foram propostos por um só elemento e ainda não foram revistos pelo outro.
- A velocidade é uma hipótese; só o primeiro sprint a confirma, e depende de quem desenvolver e com que disponibilidade.
- As estimativas partem do protótipo v0, cujo código foi lido mas não testado com casos automáticos (documento 22).
