# Documento 20: Definition of Ready e Definition of Done

Entrega E6 (13/12/2026). Corresponde à secção 1.4 e ao Anexo B do relatório.

Neste semestre o projeto fica pelo planeamento, e os itens do quadro são documentos. Se o MVP for desenvolvido no segundo semestre, os itens passam a ser User Stories. Por isso há duas versões da Definition of Done: uma para os documentos (em uso agora) e outra para as User Stories (a usar no desenvolvimento). A Definition of Ready aplica-se às User Stories e começa a ser usada na E8, quando se faz a estimativa e o Sprint Backlog.

As duas definições foram acordadas pela equipa (Francisco Rocha e João Mouta) e são revistas em cada Sprint Retrospective.

## 1. Definition of Ready (User Stories)

Uma User Story só entra num sprint quando:

1. está escrita no formato «Como… quero… para…» e pertence a um épico do Product Backlog (documento 15);
2. tem critérios de aceitação no formato Dado/Quando/Então, com os valores definidos (por exemplo, o limite de atraso em minutos), e não apenas exemplos;
3. cumpre os critérios INVEST, e as maiores do que o limite combinado pela equipa (proposta: 8 pontos) foram divididas;
4. a prioridade foi validada pelo Product Owner;
5. está estimada em story points pela equipa (documento 24);
6. as dependências de outras histórias estão identificadas e essas histórias estão feitas ou no mesmo sprint;
7. os requisitos funcionais e não funcionais associados estão identificados na matriz de rastreabilidade (documento 26);
8. existe pelo menos um caso de teste previsto para a verificar (documento 23);
9. as decisões externas de que depende estão tomadas (por exemplo, o fornecedor de SMS para US08 a US11).

## 2. Definition of Done: documentos (planeamento, em uso)

Um documento está concluído quando:

1. está no repositório, em `docs/entregas/` ou na secção do relatório indicada em `docs/README.md`, e o commit é de quem o escreveu;
2. foi revisto pelo outro elemento da dupla, que deixou as correções ou o seu acordo (comentário no item do quadro ou no commit);
3. todas as fontes citadas existem e estão na lista de referências, e o que não foi confirmado está assinalado como tal;
4. não tem texto de instruções do modelo nem campos por preencher, exceto os de validação com o Product Owner, que ficam marcados com a data prevista;
5. quando o documento depende do Product Owner (visão, backlog, prioridades, requisitos), a validação está registada com a data e o meio;
6. a secção correspondente do relatório foi atualizada;
7. o item do quadro está em «Concluído» com a ligação para o ficheiro.

## 3. Definition of Done: User Stories (desenvolvimento, a usar no 2.º semestre)

Uma User Story está concluída quando:

1. todos os critérios de aceitação são cumpridos;
2. o código foi revisto pelo outro elemento através de pull request e integrado no ramo principal;
3. os testes automáticos passam, incluindo os testes de autorização da área de gestão (RNF05);
4. os casos de teste associados (documento 23) foram executados e aprovados;
5. os requisitos não funcionais associados foram verificados (por exemplo, o RNF06 para a ligação do cliente);
6. a funcionalidade está publicada no ambiente de testes, só com dados fictícios;
7. a matriz de rastreabilidade e a documentação estão atualizadas;
8. o Product Owner aceitou o incremento na Sprint Review.

## 4. Como são usadas

- **Sprint Planning:** só entram no Sprint Backlog as User Stories que cumprem a Definition of Ready.
- **Durante o sprint:** um item só passa para «Concluído» no quadro quando cumpre a Definition of Done aplicável. Se não cumprir, volta para o Product Backlog e não conta para o sprint.
- **Sprint Retrospective:** a equipa revê as duas definições e regista as alterações neste documento, com a data.

## Alterações

| Data | Alteração | Motivo |
| --- | --- | --- |
| [data do acordo] | Versão inicial | Entrega E6 |
