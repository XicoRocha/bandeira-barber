# Documento 27: Roadmap e Sprint Backlog

Entrega E8 (3/1/2027). Corresponde às secções 1.5 (calendarização) e 3.4 do relatório.

Revisão de 2/1/2027, depois da revisão de João Mouta: no D3 o T3 passa para antes da US08; o D2 fica com 13 pontos (a US02 passou a 1 ponto); acrescentada a nota sobre os feriados (Sexta-feira Santa no fim do D4).

Este documento mostra como o Product Backlog ordenado (documento 24) se transforma em sprints, desde o fim do planeamento até à substituição da BUK, e detalha o Sprint Backlog do primeiro sprint de desenvolvimento. O desenvolvimento não faz parte desta unidade curricular: os dois elementos fazem estágio no 2.º semestre e pretendem desenvolver o MVP para o proprietário em paralelo. Por isso, as datas são indicativas e dependem da disponibilidade real, medida no primeiro sprint.

## 1. Pressupostos

- Sprints de 2 semanas, de segunda a sexta da semana seguinte, com Sprint Review e Sprint Retrospective no último dia.
- Capacidade de 14 pontos por sprint, a meio do intervalo de 12 a 16 do documento 24. É revista depois de cada sprint com a velocidade real.
- Para nenhum sprint passar dos 14 pontos, duas histórias de 8 pontos foram divididas, sem mudar o total: a US09 em US09a (editor com campos automáticos e pré-visualização, 5) e US09b (contagem de segmentos de SMS, 3); a US19 em US19a (logótipo e cores, 5) e US19b (fotografias e aviso de contraste, 3).
- O proprietário validou a 29/12/2026 o que a aplicação faz, a meta, o cenário de mensagens B e os wireframes, e delegou na equipa a manutenção do servidor (documento 24, secção 5). Antes do primeiro sprint falta a revisão das estimativas por João Mouta, a contratação do servidor e o acordo de subcontratação com os fornecedores, com a opção de dados só na UE na Infobip (RNF04).

## 2. Roadmap

| Fase | Período (indicativo) | Objetivo | Resultado |
| --- | --- | --- | --- |
| Planeamento (Sprints 1 e 2 da UC) | Setembro de 2026 a 3/1/2027 | Documentos 1 a 28 | Relatório final (E8) |
| Preparação | Janeiro de 2027 | Revisão das estimativas, contratação do servidor e dos fornecedores (validação pelo proprietário feita a 29/12/2026) | Product Backlog pronto para o primeiro sprint |
| Desenvolvimento do MVP (D1 a D7) | 1/2/2027 a 7/5/2027 | Todos os itens Must e as tarefas técnicas (85 pontos) | Versão 1.0 em teste |
| Piloto (P) | 10/5/2027 a 21/5/2027 | A nova aplicação funciona ao lado da BUK: os barbeiros usam a agenda nova e um grupo de clientes marca pela página nova | Defeitos corrigidos; decisão do proprietário de mudar |
| Transição | Fim de maio de 2027 | Os clientes passam a receber a ligação nova; a BUK é desativada depois de terminarem as marcações já feitas nela | BUK substituída; começa a medição das metas |
| Melhorias (D8 e D9) | 24/5/2027 a 18/6/2027 | Itens Should e o Could (28 pontos) | Versão 1.1 |
| Avaliação | Junho a setembro de 2027 | Comparar a ocupação, os cancelamentos e as faltas com os valores da BUK (OE7, documento 14) | Avaliação da solução, como pede a Design Science Research |

## 3. Sprints de desenvolvimento

| Sprint | Datas | Objetivo do sprint | Itens | Pontos |
| --- | --- | --- | --- | --- |
| D1 | 01/02 a 12/02/2027 | Ambiente pronto: servidor na UE, esquema da base de dados e testes automáticos | T1, T4, T2 | 13 |
| D2 | 15/02 a 26/02/2027 | Contas, configuração base e marcação online sem conta | US28, US18, US16, US17, US01, US02, US03 | 13 |
| D3 | 01/03 a 12/03/2027 | Marcação segura, ligação pessoal, confirmação e agenda | US04, US05, T3, US08, US12 | 13 |
| D4 | 15/03 a 26/03/2027 | Registo pelos barbeiros, estados e reagendamento pelo cliente | US13, US14, US06, US20 | 11 |
| D5 | 29/03 a 09/04/2027 | Lembretes configuráveis e editor das mensagens | US10, US09a | 13 |
| D6 | 12/04 a 23/04/2027 | Contagem de SMS e página com a identidade da barbearia | US09b, US19a, US19b | 11 |
| D7 | 26/04 a 07/05/2027 | Indicadores e pedidos de apagamento | US21, US26 | 11 |
| Piloto | 10/05 a 21/05/2027 | Piloto com a BUK em paralelo | — | — |
| D8 | 24/05 a 04/06/2027 | Should: canais, limites, atrasos, histórico e indicadores extra | US11, US07, US15, US24, US22, US23 | 14 |
| D9 | 07/06 a 18/06/2027 | Apagamento com histórico, calendário do cliente e lista de espera | US25, US29, US27 | 14 |
| **Total** | | | | **113** |

Feriados dentro dos sprints: a Sexta-feira Santa (26/3/2027) é o último dia do D4, por isso a Sprint Review e a Retrospective do D4 passam para quinta-feira, 25/3; o Corpo de Deus (27/5) cai no D8 e o Dia de Portugal (10/6) no D9. As datas dos sprints não mudam; a capacidade desses sprints é confirmada na Sprint Planning.

A ordem dentro de cada sprint segue o documento 24. A US20 (textos da página) e a US26 (pedidos de apagamento) foram puxadas para sprints com espaço livre, porque não dependem de outras histórias; o resto mantém a ordem do Product Backlog. Se a velocidade real for mais baixa, os últimos itens Must passam para o sprint seguinte e o piloto atrasa na mesma medida; os Should nunca passam à frente de um Must.

## 4. Sprint Backlog do primeiro sprint (D1)

**Objetivo do sprint:** ter o ambiente pronto, com o servidor na UE com HTTPS e cópias de segurança, o esquema da base de dados do documento 21 e os testes automáticos a correr no repositório. Sem isto, nenhuma User Story cumpre a Definition of Done (documento 20).

| Item | Tarefa | Responsável | Horas (estim.) | Critério de conclusão |
| --- | --- | --- | --- | --- |
| T1 | Contratar o servidor (H1, documento 21), em nome do proprietário, que delegou a manutenção na equipa; acesso só por chave SSH e firewall | Francisco | 3 | Servidor acessível só pelas portas 22, 80 e 443 |
| T1 | Instalar a aplicação e o PostgreSQL; domínio e certificado HTTPS com renovação automática (RNF07) | Francisco | 4 | Página de teste em HTTPS; HTTP redireciona |
| T1 | Cópias de segurança diárias da base de dados e teste de reposição (RNF18) | Francisco | 3 | Uma reposição feita e registada |
| T1 | Guia de operação para o proprietário: onde está, quanto custa, como renovar (RNF18, R14) | Mouta | 2 | Guia no repositório, revisto pelo outro elemento |
| T4 | Integração contínua no GitHub: verificação do código, testes unitários e de integração com PostgreSQL em cada alteração | Mouta | 4 | Os testes correm em cada pull request |
| T4 | Proteger o ramo principal: só entra código com testes a passar e revisto pelo outro elemento (DoD) | Mouta | 1 | Regra ativa no repositório |
| T2 | Migrações do esquema com as entidades do documento 21 (alterações, mensagens, origens, apagamento) | Francisco | 6 | Migração corre do zero numa base vazia |
| T2 | Restrição contra sobreposições e teste CT07 automático | Mouta | 3 | CT07 passa na integração contínua |
| T2 | Script de dados fictícios para testes (documento 23, secção 2) | Mouta | 2 | Base de teste criada com um comando |
| | **Total** | | **28** | |

As 28 horas cabem nas cerca de 32 horas de um sprint (2 elementos × 8 horas × 2 semanas), com folga para a Sprint Planning, a Review, a Retrospective e imprevistos. As tarefas e as horas são revistas na Sprint Planning do D1.

## 5. Eventos Scrum no desenvolvimento

| Evento | Quando | Duração máxima | Quem |
| --- | --- | --- | --- |
| Sprint Planning | 1.º dia do sprint | 2 horas | Equipa; o proprietário confirma o objetivo |
| Daily Scrum | 3 vezes por semana, por mensagem, por causa do estágio | 15 minutos | Equipa |
| Sprint Review | Último dia do sprint | 1 hora | Equipa e proprietário (presencial ou por videochamada) |
| Sprint Retrospective | Último dia do sprint, depois da Review | 45 minutos | Equipa |

A Daily Scrum feita três vezes por semana e por mensagem é uma adaptação, declarada, à disponibilidade da equipa durante o estágio. O Scrum Guide prevê uma reunião diária.
