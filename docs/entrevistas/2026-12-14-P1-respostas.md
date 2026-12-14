# P1 (proprietário): respostas de 14/12/2026 e ficheiros exportados da BUK

| | |
| --- | --- |
| Participante | P1, proprietário e barbeiro da Bandeira Barber |
| Data | 14 de dezembro de 2026, por WhatsApp |
| Captura | [capturas/2026-12-14-P1-respostas.png](capturas/2026-12-14-P1-respostas.png) (os nomes próprios foram tapados) |
| Ficheiros | [buk/bookings_summary_2026-10-01_2026-10-31.csv](buk/bookings_summary_2026-10-01_2026-10-31.csv), [buk/bookings_summary_2026-11-01_2026-11-30.csv](buk/bookings_summary_2026-11-01_2026-11-30.csv) |
| Usado em | Secções 2.3, 2.4, 2.6 e 2.7 do relatório; documentos 17, 18, 22 e 23 |

## Perguntas enviadas (15:04)

1. Nas estatísticas da BUK há um botão «Download». Consegues mandar-me esse ficheiro de outubro e novembro? É para percebermos como a BUK calcula a ocupação.
2. Nos lembretes da BUK, quando o cliente carrega no link para cancelar, ele só cancela ou também consegue mudar a hora?
3. Tens clientes com número de telemóvel estrangeiro, ou são praticamente todos portugueses?

## Respostas (21:08), copiadas tal como foram escritas

- Pergunta 1: enviou os dois ficheiros exportados da BUK, guardados sem alterações em `buk/`.
- Pergunta 2:

  > Nos lembretes que recebe no email só dá para cancelar

- Pergunta 3:

  > Sim, tenho clientes com números estrangeiros

## O que se tira daqui

**Ficheiros da BUK.**

| Métrica | Outubro | Novembro |
| --- | --- | --- |
| Total de marcações | 410 | 337 |
| Concluídas | 341 | 283 |
| Canceladas | 68 | 52 |
| Faltas | 1 | 2 |
| Taxa de ocupação | 55,29 % | 54,25 % |
| Taxa de cancelamento | 16,6 % | 15,4 % |
| Taxa de faltas | 0,2 % | 0,6 % |
| Média por dia | 13,2 | 11,2 |

- Os ficheiros só trazem os totais e as taxas já calculadas, sem as durações nem as horas disponíveis. Por isso não dão para recalcular a ocupação com a fórmula do documento 17, nem para saber como a BUK a calcula.
- As taxas de cancelamento e de faltas da BUK usam como denominador o total de marcações, incluindo as canceladas: 68 ÷ 410 = 16,6 % e 1 ÷ 410 = 0,2 % em outubro; 52 ÷ 337 = 15,4 % e 2 ÷ 337 = 0,6 % em novembro. É o mesmo denominador do documento 17.
- O total é a soma dos estados: 341 + 68 + 1 = 410 e 283 + 52 + 2 = 337.
- A «média por dia» divide o total pelos dias do mês, incluindo os dias em que a barbearia está fechada: 410 ÷ 31 = 13,2 e 337 ÷ 30 = 11,2.
- Os 58 % indicados pelo proprietário a 9/12 não aparecem nos ficheiros. O valor de base continua a ser o da BUK (cerca de 55 %).

**Ligação nos lembretes.** A ligação dos lembretes da BUK só permite cancelar. Para mudar a hora, o cliente tem de cancelar e marcar de novo. Confirma a lacuna do reagendamento direto (RF08).

**Números estrangeiros.** A barbearia tem clientes com números estrangeiros. Deixa de haver recusa de números estrangeiros (RF04, RNF08): aceitam-se telemóveis portugueses e estrangeiros em formato internacional, e recusam-se números fixos, que não recebem SMS. O limite de marcações por número mantém-se.
