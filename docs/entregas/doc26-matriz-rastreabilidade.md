# Documento 26: Matriz de rastreabilidade

Entrega E8 (3/1/2027). Corresponde à secção 2.9 do relatório.

A matriz liga cada User Story aos requisitos funcionais que a concretizam, aos casos de uso que os descrevem e aos casos de teste que os verificam. Permite ver, para cada pedido do proprietário, onde está especificado e como vai ser testado, e confirmar que nada fica sem ligação. Foi gerada a 30/12/2026 a partir dos documentos 16, 17, 19, 22 e 23, e inclui as alterações pedidas no parecer da E7 (o RF31 e a US28, início e fim de sessão e recuperação da palavra-passe, e os casos CT50 a CT52) e o pedido do proprietário na validação de 29/12/2026 (o RF32 e a US29, adicionar a marcação ao calendário, e o caso CT53).

## 1. User Stories, requisitos funcionais, casos de uso e casos de teste

| US | RF | Prior. | Casos de uso | Casos de teste | Protótipo v0 |
| --- | --- | --- | --- | --- | --- |
| US01 | RF01 | M | UC01, UC02 | CT01 | Cumprido |
| US02 | RF02 | M | UC01, UC02 | CT02, CT03, CT51 | Cumprido |
| US02 | RF03 | M | UC01, UC02 | CT04 | Cumprido |
| US03 | RF04 | M | UC02 | CT05, CT06 | Em parte |
| US04 | RF05 | M | UC02 | CT07 | Cumprido |
| US05 | RF06 | M | UC02, UC03, UC04 | CT08 | Em parte |
| US05 | RF07 | M | UC03 | CT09, CT10 | Cumprido |
| US06 | RF06 | M | UC02, UC03, UC04 | CT08 | Em parte |
| US06 | RF08 | M | UC04 | CT11, CT12 | Em falta |
| US07 | RF09 | S | UC03, UC04 | CT13 | Em parte |
| US08 | RF06 | M | UC02, UC03, UC04 | CT08 | Em parte |
| US08 | RF10 | M | UC02, UC05, UC08 | CT14, CT15, CT19 | Em parte |
| US09 | RF11 | M | UC06 | CT16, CT17 | Em falta |
| US10 | RF12 | M | UC05, UC06 | CT18, CT19 | Em parte |
| US11 | RF13 | S | UC05, UC06 | CT15, CT20 | Em parte |
| US12 | RF14 | M | UC07 | CT21 | Em parte |
| US13 | RF15 | M | UC08 | CT22 | Em parte |
| US14 | RF16 | M | UC09 | CT23 | Em parte |
| US15 | RF17 | S | UC09 | CT24, CT52 | Em falta |
| US16 | RF18 | M | UC10 | CT25 | Cumprido |
| US17 | RF19 | M | UC11 | CT26 | Em parte |
| US18 | RF20 | M | UC00, UC12 | CT27 | Em parte |
| US19 | RF21 | M | UC13 | CT28 | Em falta |
| US20 | RF22 | M | UC13 | CT29 | Em parte |
| US21 | RF23 | M | UC14 | CT30, CT31 | Em parte |
| US21 | RF26 | S | UC14 | CT34 | Em falta |
| US22 | RF24 | S | UC14 | CT32 | Em falta |
| US23 | RF25 | S | UC14 | CT33 | Em parte |
| US24 | RF27 | S | UC15 | CT35 | Em parte |
| US25 | RF28 | S | UC16 | CT36 | Em falta |
| US26 | RF29 | M | UC16 | CT37 | Em falta |
| US27 | RF30 | C | UC17 | CT38 | Em falta |
| US28 | RF31 | M | UC00 | CT50 | Em parte |
| US29 | RF32 | S | UC02 | CT53 | Cumprido |

## 2. Requisitos não funcionais e verificação

| RNF | Casos de teste ou verificação |
| --- | --- |
| RNF01 | CT48 |
| RNF02 | CT48 |
| RNF03 | CT49 |
| RNF04 | Lista de verificação |
| RNF05 | CT21, CT27, CT39, CT50 |
| RNF06 | CT08, CT10 |
| RNF07 | CT40 |
| RNF08 | CT06, CT41 |
| RNF09 | CT07 |
| RNF10 | CT14, CT18, CT42 |
| RNF11 | CT43 |
| RNF12 | CT44 |
| RNF13 | CT45 |
| RNF14 | CT45 |
| RNF15 | CT28 |
| RNF16 | CT46 |
| RNF17 | CT47 |
| RNF18 | Lista de verificação |
| RNF19 | Lista de verificação (estimativa do doc. 21) |

## 3. Verificação da cobertura

- **User Stories:** 29 (US01 a US29), todas com pelo menos um requisito funcional.
- **Requisitos funcionais:** 32 (RF01 a RF32). Sem caso de uso: nenhum. Sem caso de teste: nenhum.
- **Requisitos não funcionais:** 19. Sem caso de teste nem lista de verificação: nenhum.
- **Estado no protótipo v0:** 7 cumpridos, 16 em parte e 9 em falta (o RF31 em parte, porque o protótipo já tem o início de sessão, e o RF32 cumprido, porque já gera o ficheiro de calendário).

O RF06 aparece em três User Stories (US05, US06 e US08), porque a ligação pessoal serve para cancelar, para reagendar e para chegar na confirmação. O RF26 liga-se à US21 e às hipóteses H1 e H3 do documento 14.

## 4. Como manter a matriz

Quando um requisito, uma User Story, um caso de uso ou um caso de teste muda, a matriz é gerada de novo a partir dos documentos, e a verificação da secção 3 tem de continuar sem itens em falta. A verificação faz parte da Definition of Done dos documentos (documento 20).
