# Protótipo v0 (iteração 0)

| | |
| --- | --- |
| Onde está | Branch [`prototipo-v0`](https://github.com/XicoRocha/bandeira-barber/tree/prototipo-v0) e etiqueta `v0-prototipo-exploratorio` |
| Commits | `510adff` (25 set 2026, criação do projeto Next.js) e `422da54` (28 set 2026, app de marcações) |
| Feito por | Francisco Rocha, com apoio de IA generativa (declarado na secção 1.4 do relatório e na coautoria do commit `422da54`) |
| Antes do projeto? | Sim. O projeto começou formalmente a 2 de novembro de 2026 |
| Publicado? | Não. Corre só localmente, com dados fictícios |

## O que é

Um protótipo funcional (Next.js e PostgreSQL), feito para avaliar a viabilidade técnica da ideia antes do projeto.
Já tem um fluxo de marcação e uma área de gestão, mas **não resultou de requisitos levantados com o Product Owner e não foi avaliado**.

## Como é tratado no projeto

Seguindo a Design Science Research (secção 1.4 do relatório), o protótipo é um **artefacto pré-existente**:

1. Os requisitos são levantados nas entregas E5 e E6 a partir do Product Owner e da literatura, **sem partir do código**.
2. Só depois o protótipo é comparado com cada requisito, e o resultado (cumprido, cumprido em parte, em falta, a corrigir) fica na matriz de rastreabilidade (secção 2.9).
3. A partir daí, qualquer alteração ao código parte de um item do quadro ligado ao requisito que a justifica.
4. A comparação com os requisitos, as capturas dos ecrãs e os wireframes do que falta estão no [Documento 22](../entregas/doc22-wireframes-prototipo.md) (entrega E7): 7 requisitos cumpridos, 16 em parte e 9 em falta, em 32 (revisão de 30/12/2026, com o RF31 e o RF32).

## Limitações conhecidas

Uma inspeção preliminar encontrou riscos de segurança, de custo dos SMS e de proteção de dados.
Estão no registo de riscos (secção 3.5 do relatório, riscos R7 a R9) e foram tratados como requisitos não funcionais na E6. A evidência do risco R7 (páginas da gestão que dependem só da verificação no layout, e fim de sessão que não invalida o token) está em [inspecao-autorizacao.md](inspecao-autorizacao.md).
