# Documento 14: Product Vision

Entrega E5 (feita em conjunto com a E6, 13/12/2026). Corresponde à secção 2.4 do relatório.

A visão parte dos dados recolhidos em dezembro de 2026 (documento 13 e `docs/entrevistas/`). Esses dados mudaram a ênfase do projeto: as faltas registadas na BUK são poucas (0,2 % em outubro de 2026), mas a ocupação está nos 55 % e 16,6 % das marcações são canceladas. O problema principal da barbearia é encher a agenda, não evitar faltas.

## 1. Declaração de visão

Para o **proprietário e os barbeiros da Bandeira Barber**, que querem subir a ocupação da agenda e deixar de depender de uma página igual à de todas as barbearias, e para os **clientes**, que querem marcar, cancelar e reagendar sem telefonar nem criar conta, a **aplicação de marcações Bandeira Barber** é uma aplicação web própria da barbearia que junta numa só agenda as marcações online e as feitas pelos barbeiros, torna o cancelamento e o reagendamento diretos e mostra ao proprietário a ocupação e os cancelamentos de cada semana. **Ao contrário** das plataformas genéricas como a BUK, a página tem a identidade da barbearia, as regras e as mensagens são as do proprietário, e o histórico de cada cliente não se perde.

## 2. Product Canvas

| Elemento | Conteúdo | Fonte |
| --- | --- | --- |
| **Visão** | Uma barbearia com a agenda mais cheia, em que marcar, cancelar e reagendar é mais rápido online do que por telefone | P1, B1, C1 |
| **Grupos-alvo** | Proprietário (Product Owner), barbeiro funcionário, clientes que marcam | Documento 13 |
| **Necessidades do proprietário** | Subir a ocupação para perto de 80 %; página com a identidade da barbearia; simplicidade; reagendar sem esforço; ver os números da semana | P1; conversa de 17/11/2026; mensagem de 28/11/2026 |
| **Necessidades do barbeiro** | Menos chamadas durante o trabalho; aviso ao cliente perto da hora; saber se um cliente costuma faltar | B1 |
| **Necessidades do cliente** | Marcar só com o nome e o telemóvel; lembrete na véspera; cancelar ou reagendar a partir de uma ligação direta | C1 a C7 |
| **Produto (funcionalidades principais)** | Marcação online sem conta (EP1); cancelar e reagendar com acesso direto (EP2); confirmação e lembretes configuráveis (EP3); agenda do dia com marcações ao balcão (EP4); página com a identidade da barbearia (EP6); indicadores de ocupação e cancelamentos (EP7) | Documento 15 |
| **Objetivos de negócio** | Ver secção 3 | P1; relatórios da BUK |

## 3. Metas e como se medem

Os valores de base são os do relatório «Resumo de marcações» da BUK (capturas de 9/12/2026). As metas são do proprietário ou propostas da equipa, e só podem ser verificadas se a aplicação for desenvolvida e usada (segundo semestre). Até lá, são hipóteses.

| Indicador | Valor de base | Meta | Origem da meta |
| --- | --- | --- | --- |
| Taxa de ocupação | 55,29 % (outubro de 2026); 54,25 % (mês até 9/12/2026) | Perto de 80 % | Proprietário (P1) |
| Taxa de cancelamento | 16,6 % (outubro de 2026); 15,4 % (mês até 9/12/2026) | Não definida. Proposta: medir também quantos cancelamentos são reagendados e quantas vagas canceladas voltam a ser ocupadas | Equipa (a validar com o proprietário) |
| Marcações feitas pelos barbeiros (telefone, mensagem, balcão) | 33 % das marcações | Descer, para haver menos interrupções | Equipa, a partir de B1 |
| Taxa de faltas | 0,2 % (outubro); 0,6 % (mês até 9/12) | Acompanhar, sem meta: o valor é baixo e é um mínimo, porque o proprietário apagou fichas de clientes | Equipa |

**A definir com o proprietário.** A BUK não mostra como calcula a taxa de ocupação. Para a aplicação, a equipa propõe: minutos de serviço marcados e não cancelados a dividir pelos minutos disponíveis dos barbeiros (horário menos folgas e bloqueios), por semana e por barbeiro. A fórmula final fica no documento 17. O proprietário indicou «58 %» de ocupação média na resposta escrita, e a BUK mostra 55,29 % e 54,25 %. Usa-se o valor da BUK, que é verificável.

## 4. Como a aplicação pode subir a ocupação (hipóteses)

A aplicação não garante que a ocupação sobe. As hipóteses que a especificação tem de permitir testar são:

1. **H1.** Se cancelar e reagendar for direto (sem procurar o email), mais cancelamentos passam a reagendamentos e são feitos mais cedo, e a vaga pode voltar a ser ocupada (C1, P1).
2. **H2.** Se marcar online for mais rápido do que telefonar e não pedir conta, uma parte dos 33 % de marcações feitas pelos barbeiros passa para a aplicação (B1, C2 a C5).
3. **H3.** Se as vagas libertadas forem anunciadas (lista de espera, épico EP9), parte delas volta a ser ocupada. Esta hipótese é da equipa e ainda não foi validada.
4. **H4.** Uma página com a identidade da barbearia não afeta diretamente a ocupação, mas é a principal razão do proprietário para trocar de plataforma (mensagem de 28/11/2026).

## 5. O que o produto não é

- Não é um marketplace: só tem a Bandeira Barber.
- Não tem pagamentos online nem sinais (um cliente desistiria se tivesse de pagar algo extra, C1).
- Não obriga o cliente a criar conta.
- Não é uma aplicação móvel nativa; funciona no browser do telemóvel.

## 6. Consequências para o relatório

Esta visão muda a ênfase do enquadramento (capítulo 1 e secção 2.3), que ainda tem a redução de faltas como efeito principal a medir. Na revisão do relatório:

- o objetivo geral e a questão de investigação passam a centrar-se na ocupação e nos cancelamentos, com a personalização como meio;
- o OE1 fica com os valores de base desta tabela;
- a avaliação empírica (secção 1.4 e SQ5) passa a comparar a ocupação e os cancelamentos antes e depois, e não só as faltas;
- o risco R2 (faltas baixas) é atualizado: confirmou-se e foi resolvido pela mudança de foco.

## 7. Validação com o Product Owner

A declaração de visão e as metas ainda não foram apresentadas ao proprietário. São validadas com ele na estimativa e priorização (documento 24, entrega E8). A meta de ocupação (perto de 80 %) é do próprio proprietário (P1).
