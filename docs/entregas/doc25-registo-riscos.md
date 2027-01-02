# Documento 25: Registo de riscos (v2)

Entrega E8 (3/1/2027). Corresponde à secção 3.5 do relatório (Tabela 33).

O registo de riscos foi criado nas primeiras entregas e revisto na E6. Esta é a versão 2, revista a 2/1/2027 por João Mouta. Os riscos foram identificados a partir da revisão da literatura, da análise de soluções, das conversas com o proprietário, o barbeiro e os clientes, do contexto da dupla e de uma inspeção preliminar ao protótipo exploratório.

## 1. Como ler o registo

- **P/I:** probabilidade e impacto, numa escala Baixo (B), Médio (M) e Alto (A).
- **Sinal de alerta:** o que indica que o risco está a acontecer (trigger).
- **Resposta:** o que a equipa faz para o evitar ou reduzir, ou o que fez quando ocorreu.
- **Resp.:** quem acompanha o risco.
- **Estado:** Ativo, Mitigado, Ocorreu ou Fechado.

## 2. Registo

| ID | Risco | P/I | Sinal de alerta | Resposta | Resp. | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Dados insuficientes do processo atual (OE1) | M/A | Valores de referência por obter na E5 | Pedidos ao proprietário; relatórios da BUK (9/12) | Francisco | Fechado |
| R2 | Taxa de faltas baixa: efeito dos lembretes não mensurável | A/M | Taxa de faltas abaixo de 1 % | Ocorreu (0,2 % a 0,6 %): o foco passou para a ocupação e os cancelamentos (2.3) | João | Ocorreu |
| R3 | A evidência da saúde não se transfere para uma barbearia | A/M | Resultados contrários na própria barbearia | Declarado como limitação; medir na barbearia (OE7) | João | Ativo |
| R4 | O protótipo existente condiciona os requisitos | A/A | Requisito que só existe porque está no protótipo | Requisitos a partir do Product Owner e das conversas; comparação com o protótipo só na rastreabilidade | Ambos | Ativo |
| R5 | Os clientes não aderem à marcação online (Zhao et al., 2017) | M/M | A percentagem de marcações online não sobe (RF25) | Marcação ao balcão e por telefone no mesmo sistema (EP4) | Ambos | Ativo |
| R6 | Dados pessoais tratados sem conformidade com o RGPD | M/A | Requisito sem base legal ou fornecedor sem acordo de tratamento | RNF01 a RNF04; aviso de privacidade revisto pelo proprietário | Francisco | Ativo |
| R7 | Falhas de segurança no protótipo: quatro páginas da gestão dependem só da verificação de sessão no layout e o fim de sessão não invalida o token (inspeção de 30/12/2026) | A/A | Teste de autorização falha | Protótipo não publicado e só com dados fictícios; RNF05 e RF31: verificação em cada página e ação e sessões guardadas no servidor; evidência em docs/prototipo/inspecao-autorizacao.md | Francisco | Ativo |
| R8 | Custo e abuso dos SMS | M/M | Ocorreu na estimativa: 750 a 1130 SMS por mês custariam 32 € a 48 € com IVA, no limite ou acima dos 33 € do RNF19 | Cenário B (secção 3.3): confirmação no ecrã e por email, só o lembrete da véspera por SMS; cerca de 16 € de SMS por mês; contagem de segmentos (RF11); limite por número (RNF08) | João | Mitigado (cenário B aceite pelo proprietário a 29/12/2026) |
| R9 | Dependência de fornecedores e das condições dos planos gratuitos | M/M | Mudança de preço ou de termos; o plano Hobby da Vercel não permite uso comercial | Servidor próprio na UE (Hetzner); dois fornecedores de mensagens (Brevo e Infobip) com alternativas identificadas (Resend, Twilio); acordos de subcontratação; Infobip com dados na UE por omissão e a opção «EU region-locked» pedida ao abrir a conta (Infobip, 2026b) | Francisco | Ativo |
| R10 | Faltas registadas de forma incompleta, o que enviesa os indicadores | A/A | Diferença entre faltas indicadas e registadas | Ocorreu na BUK (faltas apagadas com as fichas dos clientes): RF16 (estado obrigatório) e RF28 (apagar sem perder o histórico) | Ambos | Ocorreu |
| R11 | O MVP não é desenvolvido no 2.º semestre | M/A | Percurso de estágio confirmado para os dois | Especificação completa e independente da implementação; desenvolvimento fora da unidade curricular, de fevereiro a maio de 2027 (secção 3.4) | Ambos | Ocorreu (MVP fora da unidade curricular; roadmap na secção 3.4) |
| R12 | Atrasos no calendário | M/M | Documento por começar a dois dias da entrega | Ocorreu (E5 entregue com a E6): quadro semanal e prazos internos por documento | Francisco | Ocorreu |
| R13 | As conclusões da revisão mudam com a leitura integral | M/M | Fonte lida que contradiz a matriz | Duas fontes lidas e duas sem acesso declaradas; triagem das 79 fontes retidas feita a 2/1/2027 (52 passaram) e 3 lidas no texto integral; a leitura das outras 49 fica para antes do desenvolvimento (secção 2.1) | João | Ativo |
| R14 | Dependência do programador para manter a solução | A/A | Proprietário sem acesso ao código nem às contas | RNF17 e RNF18; manter a BUK até à transição; manutenção assumida pela equipa (29/12/2026) e guia de operação (T1, secção 3.4) | Ambos | Ativo |
| R15 | O âmbito cresce com pedidos de personalização e estatísticas | A/M | Pedido novo fora dos épicos EP1 a EP9 | Priorizar no backlog e estimar; o resto vai para o roadmap. A US29 (pedida a 29/12/2026) foi estimada e priorizada (documento 24) | Francisco | Ocorreu (US29); continua ativo |
| R16 | Protocolo de pesquisa por executar, o que deixa a lacuna sem base completa | M/A | Tabela 9 por preencher na entrega | Executado a 12/12/2026 (Tabela 9); 3 das 52 fontes que passaram a triagem lidas no texto integral e 49 por ler (R13) | João | Fechado |
| R17 | Custo mensal acima dos 33 € do RNF19 se a ocupação subir para a meta de 80 % | M/M | Mais de cerca de 530 SMS por mês | Opções da secção 3.3: o proprietário aceita o valor (RNF19) ou o lembrete passa a email; custos revistos em cada Sprint Review | João | Ativo |
| R18 | Velocidade da equipa abaixo da prevista, por causa do estágio | M/M | Menos de 12 pontos entregues no primeiro sprint | Velocidade medida no primeiro sprint e previsão refeita em cada Sprint Review; os Must passam à frente dos Should e o piloto atrasa na mesma medida (secção 3.4) | Ambos | Ativo |

## 3. O que mudou na versão 2 (2/1/2027)

- **Ocorreram:** o R11, porque o MVP fica fora da unidade curricular e passa para o roadmap (documento 27), e o R15, com o pedido da US29 na validação de 29/12/2026 ([registo](../entrevistas/2026-12-29-P1-validacao.md)), que foi estimado e priorizado no documento 24.
- **Mitigado:** o R8, com o cenário B das mensagens (documento 21), aceite pelo proprietário a 29/12/2026.
- **Atualizados:**
  - o R9, com a localização dos dados na Infobip: dados na UE por omissão e a opção «EU region-locked», pedida ao abrir a conta;
  - o R14, com a manutenção assumida pela equipa a 29/12/2026 e o guia de operação (tarefa T1, documento 27);
  - o R13 e o R16, com a triagem das 79 fontes retidas (52 passaram) e a leitura integral de 3 delas ([triagem](../pesquisa/triagem-79-fontes.xlsx)).
- **Novos:**
  - o R17: com a ocupação a subir para a meta de 80 %, o número de SMS sobe. O sinal de cerca de 530 SMS por mês é o número a partir do qual o custo passa os 33 € do RNF19: (33 € − 8,87 € de alojamento − 1,59 € de domínio) ÷ cerca de 0,042 € por SMS com IVA (23,25 € ÷ 548 SMS), com os valores da secção 3.3 do relatório;
  - o R18: a velocidade de 12 a 16 pontos por sprint (documento 24) é uma hipótese; o sinal é entregar menos de 12 pontos no primeiro sprint.

O registo é revisto em cada Sprint Review do desenvolvimento.
