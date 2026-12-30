# P1 (proprietário): validação de 29/12/2026

| | |
| --- | --- |
| Participante | P1, proprietário e barbeiro da Bandeira Barber |
| Pedido | 21/12/2026, por WhatsApp: resumo do que a aplicação faz, cinco perguntas e os seis wireframes do documento 22 |
| Resposta | 29/12/2026, às 20:29, por WhatsApp |
| Captura | [capturas/2026-12-29-P1-validacao.png](capturas/2026-12-29-P1-validacao.png) |
| Usado em | Documentos 16, 17, 21, 24 e 27; secções 2.5, 3.3 e 3.4 do relatório |

## O que lhe foi enviado (21/12/2026)

- O que a aplicação faz, em linguagem simples: página com o logótipo, as fotografias e as cores da barbearia; marcar só com nome e telemóvel, escolhendo o barbeiro ou «qualquer um»; ligação para cancelar ou mudar a hora; lembrete na véspera com o texto escolhido pelo proprietário; agenda dos barbeiros com registo das marcações por telefone ou ao balcão e das faltas; ocupação, cancelamentos e faltas de cada semana; e, mais tarde, lista de espera. É o conteúdo das User Stories do documento 16, sem os critérios de aceitação.
- Cinco perguntas:
  1. se concorda com isto;
  2. a meta de passar de 55 % para perto de 80 % de ocupação e baixar os cancelamentos;
  3. o custo: cerca de 25 € por mês com a confirmação por email e só o lembrete da véspera por SMS (cenário B do documento 21), ou cerca de 40 € com SMS também na confirmação;
  4. quem trata do servidor depois do projeto;
  5. se regista na BUK os clientes que aparecem sem marcação.
- Os seis wireframes do documento 22 (W1 a W6).

## Resposta (29/12/2026, 20:29), copiada tal como foi escrita

> Boas amigo! Desculpa estes dias têm sido um caos!
> 1- sim concordo, depois da para os clientes adicionarem a marcação ao calendário Google?
> 2- sim
> 3-por enquanto acho que o email e a SMS 24h anda faz sentido
> 4-acho que tinha de delegar essa tarefa a vocês, não percebo nada de servidores
> 5-sim, costumo a pôr manualmente
>
> As imagens fazem todo o sentido, está muito bom!

## O que se tira daqui

1. **User Stories:** validadas. O proprietário pede que os clientes possam adicionar a marcação ao calendário do Google. Isto deu origem à US29 e ao RF32 (Should). O protótipo v0 já gera um ficheiro de calendário (.ics), por isso o esforço é pequeno.
2. **Meta:** validada (ocupação de cerca de 55 % para perto de 80 %, menos cancelamentos).
3. **Mensagens:** validado o cenário B do documento 21: confirmação por email e só o lembrete da véspera por SMS.
4. **Servidor:** o proprietário delega a manutenção na equipa. Por isso, a equipa fica responsável pelo servidor, pelas atualizações e pelas cópias de segurança depois do lançamento, e o guia de operação (documento 27, tarefa do T1) continua a ser preciso para o caso de mudar quem mantém.
5. **Clientes sem marcação:** o proprietário regista-os na BUK. Os totais da BUK (410 marcações em outubro) já os incluem, por isso a comparação das taxas com a nova aplicação, que também os conta (origem «sem marcação», RF15), é feita da mesma forma (OE7).
6. **Wireframes:** validados («fazem todo o sentido»).

Não foram apresentados um a um os requisitos funcionais nem a fórmula da ocupação; a validação cobre o que o proprietário consegue avaliar: o que a aplicação faz, como se vê, a meta e o custo.
