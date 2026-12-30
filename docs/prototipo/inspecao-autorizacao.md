# Inspeção da autorização no protótipo v0 (evidência do risco R7)

| | |
| --- | --- |
| Data | 30/12/2026 |
| Feita por | Francisco Rocha |
| Versão inspecionada | Ramo `prototipo-v0`, commit `422da54` (28/09/2026) |
| Método | Leitura do código. Não foi feito nenhum pedido real contra o protótipo em execução; a confirmação fica para o caso de teste CT39 (documento 23), no desenvolvimento |
| Requisitos | RNF05 (autorização verificada no servidor em cada pedido), RF31 (terminar sessão invalida a sessão no servidor) |

## 1. Onde é verificada a sessão

O ficheiro `src/lib/auth.ts` define `requireStaff()`, com o comentário «Usar em todas as páginas e server actions da gestão». A tabela mostra onde é chamada.

| Ficheiro | Chama `requireStaff` ou `requireOwner`? |
| --- | --- |
| `src/app/admin/(painel)/layout.tsx` (layout de toda a gestão) | Sim |
| `src/app/admin/(painel)/page.tsx` (início) | Sim |
| `src/app/admin/(painel)/definicoes/page.tsx` | Sim |
| `src/app/admin/(painel)/agenda/page.tsx` | **Não** |
| `src/app/admin/(painel)/clientes/page.tsx` | **Não** |
| `src/app/admin/(painel)/clientes/[id]/page.tsx` | **Não** |
| `src/app/admin/(painel)/estatisticas/page.tsx` | **Não** |
| As 11 server actions de `src/app/admin/actions.ts` (estados, marcações, bloqueios, clientes, definições, serviços, barbeiros, contas e palavra-passe) | Sim |
| `src/app/api/cron/route.ts` (lembretes) | Verifica o cabeçalho `Authorization: Bearer ${CRON_SECRET}` |

## 2. O problema

As quatro páginas assinaladas leem dados pessoais e de negócio (a agenda com nomes e telemóveis, a lista e a ficha dos clientes, as estatísticas) e dependem só da verificação feita no layout. No App Router do Next.js, o layout não volta a ser executado numa navegação entre páginas que estão debaixo dele, e o guia de autenticação do Next.js recomenda por isso fazer as verificações junto aos dados e não no layout. Um pedido de navegação feito diretamente ao servidor pode, assim, pedir só o conteúdo da página, sem passar pela verificação do layout. É esta a falha descrita no risco R7.

Há uma segunda falha, ligada ao RF31: terminar sessão (`logout`) só apaga o cookie no browser. O token de sessão continua válido até 30 dias (`MAX_AGE`) e não é invalidado no servidor, por isso uma cópia do token continua a dar acesso.

## 3. O que muda no desenvolvimento

1. Cada página e cada ação da gestão verifica a sessão e o papel no servidor, numa camada de acesso aos dados única, e não no layout (RNF05, decisão da secção 3.2 do relatório).
2. As sessões ficam guardadas na base de dados, para que terminar sessão e desativar uma conta as invalidem logo (RF31, RF20).
3. O CT39 (pedido a cada página da gestão sem sessão e com a sessão de outro barbeiro) e o CT50 passam a correr nos testes automáticos (T4).

## Fontes

- Next.js, Authentication (guia do App Router; secção sobre verificações nos layouts e Data Access Layer): https://nextjs.org/docs/app/guides/authentication (consultado a 30/12/2026)
