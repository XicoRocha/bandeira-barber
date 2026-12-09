# Documento 13: Stakeholders e personas

Entrega E5 (feita em conjunto com a E6, 13/12/2026). Corresponde à secção 2.4 do relatório.

## 1. Stakeholders

As fontes estão em `docs/entrevistas/`: P1 é o proprietário, B1 o barbeiro e C1 a C7 os clientes.

| Stakeholder | Papel no sistema | Interesse | Influência | O que espera do sistema | Fonte |
| --- | --- | --- | --- | --- | --- |
| Proprietário (também barbeiro) | Product Owner; gere a barbearia e usa a área de gestão e a agenda | Alto | Alta | Uma página com a identidade da barbearia, simplicidade, reagendar com facilidade e subir a ocupação para perto de 80 % | Conversa de 17/11/2026, mensagem de 28/11/2026, P1 |
| Barbeiro funcionário | Usa a agenda do dia e regista faltas e marcações ao balcão | Alto | Média | Menos chamadas a interromper o trabalho; saber antes se um cliente costuma faltar; aviso ao cliente perto da hora do corte | B1 |
| Clientes que marcam | Marcam, recebem a confirmação e o lembrete, cancelam | Médio | Média: a adoção depende deles | Marcar rápido, só com o nome e o telemóvel, sem criar conta; lembrete por SMS ou WhatsApp na véspera; cancelar e reagendar com acesso direto | C1 a C7 |
| Clientes que aparecem sem marcar | Não usam o sistema, mas ocupam a agenda | Baixo | Baixa | Continuar a poder aparecer sem marcação | C5, C6 |
| Orientador | Valida as entregas e a metodologia | Médio | Alta (no projeto académico) | Coerência entre o relatório, o repositório e o quadro; evidência verificável | Pareceres das entregas |
| Equipa (Francisco Rocha e João Mouta) | Especifica e, se for o caso, desenvolve o sistema | Alto | Alta | Requisitos claros e validados pelo Product Owner | — |
| Fornecedor de SMS e de email (a escolher na E7) | Envia as confirmações e os lembretes | Baixo | Média: condiciona o custo e a entrega das mensagens | Uso dentro dos termos e do volume contratado | — |
| Fornecedor de alojamento e base de dados (a escolher na E7) | Aloja a aplicação e os dados | Baixo | Média | Uso dentro dos termos do plano | — |
| BUK (fornecedor atual) | Plataforma de marcações usada hoje | Baixo | Baixa | — (afetada pela substituição; os dados atuais podem ter de ser exportados) | Conversa com o proprietário |
| CNPD (autoridade de proteção de dados) | Fiscaliza o cumprimento do RGPD | Baixo | Alta (obrigações legais) | Tratamento de dados pessoais conforme o RGPD | União Europeia (2016) |

### Interesse e influência

| | Interesse baixo | Interesse alto |
| --- | --- | --- |
| **Influência alta** | Manter satisfeitos: CNPD, orientador | Gerir de perto: proprietário, equipa |
| **Influência média ou baixa** | Monitorizar: fornecedores, BUK, clientes sem marcação | Manter informados: barbeiro, clientes que marcam |

## 2. Personas

Os nomes são fictícios. Cada característica vem das respostas indicadas na linha «Fontes»; o que não foi recolhido não é inventado.

### Persona 1: Rui, proprietário e barbeiro

| | |
| --- | --- |
| **Papel** | Dono da barbearia; corta e gere o negócio, com um barbeiro a trabalhar com ele |
| **Contexto** | Cerca de 87 marcações por semana; ocupação de 55 % em outubro de 2026; 16,6 % das marcações canceladas. Usa a BUK, que paga a 33 € por mês. Cerca de 65 % das marcações chegam pela BUK, 33 % são feitas pelos barbeiros e 1,6 % pelo Google |
| **Objetivos** | Subir a ocupação para perto de 80 %; uma página com a identidade da barbearia; um sistema simples; mudar e reagendar marcações sem esforço |
| **Frustrações** | A página da BUK é igual à de todas as barbearias que a usam; os cancelamentos deixam vagas; o histórico depende das fichas de cliente (ao apagar clientes perdeu o registo de faltas de outubro) |
| **Citações** | «o site é sempre igual para todos»; «Simplicidade, maior personalização e praticidade na hora de mudar e reagendar marcações»; «Chegar á taxa de ocupação perto dos 80%» |
| **O que precisa do sistema** | Personalizar o aspeto da página; ver a ocupação e os cancelamentos; reagendar depressa; regras de atraso (acima de 20 minutos pode reagendar); texto do lembrete escrito por ele |
| **Fontes** | Conversa de 17/11/2026, mensagem de 28/11/2026, P1 e capturas da BUK (9/12/2026) |

### Persona 2: Tiago, barbeiro

| | |
| --- | --- |
| **Papel** | Barbeiro funcionário |
| **Contexto** | Vê a agenda do dia na BUK; é ele que regista as faltas dos seus clientes |
| **Objetivos** | Trabalhar sem interrupções; não ficar com horas paradas |
| **Frustrações** | Clientes que telefonam em vez de marcar online; quando um cliente falta, fica parado nessa hora |
| **Citações** | «Pessoal que liga em vez de marcar na aplicação.»; «Sou eu que tenho que marcar a falta e fico parado nessa hora.» |
| **O que precisa do sistema** | Que mais clientes marquem online; saber se um cliente costuma faltar; um aviso ao cliente cerca de 1 hora antes do corte |
| **Fontes** | B1 |

### Persona 3: Miguel, cliente

| | |
| --- | --- |
| **Perfil** | Entre 20 e 27 anos (C1 não indicou a idade); vai ao barbeiro de 1 em 1 a 4 em 4 meses |
| **Como marca hoje** | Por mensagem ou telefone, ou aparece sem marcar (5 em 7); dois marcam por aplicação, um deles na BUK da Bandeira Barber |
| **Objetivos** | Marcar depressa, sem dar muitos dados |
| **Frustrações** | Ter de criar conta («criar uma conta chateia porque sao contas para tudo»); processos longos; marcações que não ficam registadas; para cancelar na BUK tem de ir ao email procurar a ligação («Era fixe termos um acesso mais direto») |
| **Lembretes** | Só o cliente da Bandeira Barber (C1) recebe lembrete, pela BUK. Quem indicou preferência quer SMS (2) ou WhatsApp (2), na véspera ou um a dois dias antes; para C1 «qualquer um serve» |
| **Conta** | 5 em 7 preferem só o nome e o telemóvel (um aceitaria conta com o Google); 1 prefere criar conta; 1 criou conta porque a aplicação o obrigava |
| **O que o faria desistir** | «Se for muito complicado e demorada a marcação online prefiro fazer presencialmente.»; «Esquecer me que essa opção existe»; ter de pagar um valor extra pelo serviço; poder continuar a aparecer sem marcar |
| **Fontes** | C1 a C7 |

### O que as personas mostram para o produto

- **Ocupação e cancelamentos, mais do que faltas.** As faltas registadas são poucas (0,2 % a 0,6 % na BUK), mas 15 % a 17 % das marcações são canceladas e a ocupação está nos 55 %. Reagendar e voltar a ocupar as vagas é mais importante do que evitar faltas, e cancelar ou reagendar tem de ser direto, sem procurar o email (C1).
- **A marcação online tem de ser mais rápida do que telefonar.** Sem conta, com o nome e o telemóvel, para tirar chamadas ao barbeiro.
- **Lembrete com momento configurável.** Os clientes preferem a véspera e o barbeiro pede 1 hora antes. Pode haver mais do que um lembrete, o que é compatível com a evidência de que várias notificações funcionam melhor do que uma (Robotham et al., 2016).
- **Marcações ao balcão e clientes sem marcação** continuam a existir (33 % são feitas pelos barbeiros) e têm de ficar registadas no mesmo sistema.
- **A identidade visual** da barbearia é o que o proprietário mais aponta como falta na BUK.

## 3. Limitações

- Os clientes que responderam têm entre 20 e 27 anos; C1 é familiar e C2 a C7 são amigos de um elemento da equipa. Só C1 é cliente da Bandeira Barber. A persona do cliente não representa clientes mais velhos e deve ser validada com clientes da barbearia na fase de testes.
- Um dos clientes (C2) tem um familiar como barbeiro.
- O número de faltas de outubro de 2026 na BUK passou de 8 (indicado pelo proprietário a 28/11/2026) para 1, porque o proprietário apagou fichas de clientes. As taxas de faltas da BUK são, por isso, um mínimo.
- As respostas foram dadas por escrito, sem possibilidade de aprofundar.
