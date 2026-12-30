# Documento 21: Modelo de domínio, arquitetura e tecnologias

Entrega E7 (20/12/2026). Corresponde às secções 4.1 (modelo de domínio), 3.2 (arquitetura) e 3.3 (tecnologias) do relatório.

O modelo de domínio sai dos requisitos funcionais (documento 17) e dos casos de uso (documento 19), e foi comparado com o esquema da base de dados do protótipo (`db/schema.sql`, ramo `prototipo-v0`). A arquitetura e as tecnologias respondem aos requisitos não funcionais (documento 18), em especial ao RNF04 (fornecedores com dados na UE), ao RNF09 (sem marcações sobrepostas), ao RNF10 (envio das mensagens) e ao RNF19 (custo mensal até 33 €). Os preços foram consultados a 15/12/2026 (fontes no fim) e têm de ser confirmados na contratação.

## 1. Modelo de domínio (secção 4.1)

![Modelo de domínio](doc21/modelo-dominio.png)

Fonte do diagrama: [`doc21/modelo-dominio.dot`](doc21/modelo-dominio.dot) (Graphviz).

### 1.1 Entidades

| Entidade | O que representa | Atributos principais | Requisitos |
| --- | --- | --- | --- |
| Configuração | Dados e regras da barbearia (um só registo) | Nome, morada, telefone, textos da página, logótipo, cores, fotografias, limite de cancelamento online (horas), limite de atraso (20 min por omissão), meta de ocupação, canais ativos, prazo de conservação dos dados | RF09, RF13, RF17, RF21, RF22, RF24; RNF03 |
| Conta | Acesso à área de gestão | Email, nome, hash da palavra-passe, papel (proprietário ou barbeiro), ativa | RF20; RNF05, RNF07 |
| Barbeiro | Profissional que atende | Nome, ativo, ordem | RF02, RF03, RF14 |
| Horário | Bloco de trabalho semanal de um barbeiro (pode haver vários por dia) | Dia da semana, início, fim | RF02, RF19 |
| Bloqueio | Período em que o barbeiro não atende | Tipo (folga, férias, pausa), início, fim, motivo | RF02, RF19 |
| Serviço | O que se marca | Nome, descrição, duração em minutos, preço, ativo | RF01, RF18 |
| Cliente | Quem marca, identificado pelo telemóvel | Nome, telemóvel em formato internacional (E.164, único), email opcional, notas, data de apagamento | RF04, RF27, RF28; RNF01 |
| Marcação | Reserva de um serviço com um barbeiro numa hora | Início, fim, preço, estado (ativa, concluída, falta, cancelada), origem (online, telefone, mensagem, balcão, sem marcação), código da ligação pessoal, data de criação e de cancelamento | RF02 a RF08, RF15, RF16, RF23, RF25; RNF06, RNF09 |
| Alteração da marcação | Registo de cada mudança de uma marcação | Tipo (criação, cancelamento, reagendamento, reagendamento por atraso, mudança de estado), início anterior e novo, quem fez (cliente ou conta), data | RF07, RF08, RF17, RF23, RF26 |
| Modelo de mensagem | Texto definido pelo proprietário | Tipo (confirmação, lembrete, cancelamento), canal, texto com campos automáticos | RF11 |
| Lembrete | Regra de envio configurada | Antecedência (por exemplo, véspera às 20:00 ou 1 hora antes), canal, ativo | RF12, RF13 |
| Mensagem | Cada envio concreto (funciona como fila) | Canal, destino, texto final, data prevista, data de envio, estado (pendente, enviada, falhou), tentativas, identificador no fornecedor, erro | RF10, RF12; RNF10 |
| Pedido de apagamento | Pedido do titular ao abrigo do RGPD | Data do pedido, meio, data de execução, conta que executou | RF29; RNF03 |
| Inscrição em lista de espera | Cliente à espera de vaga (Could) | Dia, barbeiro (opcional), data de inscrição, data do aviso | RF30 |

### 1.2 Relações e regras

- Um barbeiro tem vários horários, vários bloqueios e várias marcações; uma conta de papel «barbeiro» está ligada a um barbeiro, e a conta do proprietário pode estar ligada a um barbeiro, porque ele também corta.
- Uma marcação tem um barbeiro, um serviço e um cliente; o cliente pode ter várias marcações.
- Uma marcação tem uma ou mais alterações (pelo menos a criação). É daqui que saem a taxa de reagendamento e a taxa de vagas reocupadas (RF23, RF26), que o protótipo não consegue calcular.
- Uma marcação tem zero ou mais mensagens. Cada mensagem vem de um modelo e, se for um lembrete, da regra que a gerou. Não pode haver duas mensagens da mesma regra para a mesma marcação, o que impede lembretes repetidos.
- **Sem sobreposição (RNF09).** Duas marcações ativas ou concluídas do mesmo barbeiro não podem ter intervalos que se cruzem. A regra é uma restrição da base de dados (restrição de exclusão do PostgreSQL), como já está no protótipo.
- **Fim da marcação.** O fim é o início mais a duração do serviço, e a marcação tem de caber num horário do barbeiro, fora dos bloqueios (verificado pela aplicação, RF02).
- **Estados.** «Falta» e «concluída» só se registam depois da hora de início (RF16). O diagrama de estados está na secção 4.2.
- **Apagamento (RF28, RNF03).** Ao apagar um cliente, o nome, o telemóvel e o email ficam vazios e regista-se a data de apagamento; as marcações mantêm-se, sem dados pessoais, e continuam a contar nos indicadores.

### 1.3 Diferenças em relação ao protótipo

| No protótipo (`db/schema.sql`) | No modelo de domínio | Porquê |
| --- | --- | --- |
| Origem só `online` ou `admin` | Cinco origens: online, telefone, mensagem, balcão, sem marcação | RF15, RF25 (saber se os clientes passam a marcar online) |
| Sem histórico; o reagendamento não é registado | Entidade «Alteração da marcação» | RF08, RF17, RF23, RF26 |
| Um só lembrete, com o campo `reminder_sent_at` na marcação | Regras de lembrete e mensagens com estado | RF12 (vários lembretes), RNF10 (falhas registadas) |
| Textos das mensagens fixos no código | Modelos de mensagem editáveis | RF11 |
| `settings` sem identidade visual, meta, limite de atraso nem canais | Configuração com esses campos | RF13, RF17, RF21, RF24 |
| Telemóvel obrigatório e único | Telemóvel único, mas vazio depois do apagamento | RF28, RNF03 |
| Sem pedidos de apagamento nem lista de espera | Entidades novas | RF29, RF30 |
| Restrição `no_overlap` para marcações `booked` e `completed` | Mantém-se (ativa e concluída) | RNF09 |

## 2. Arquitetura (secção 3.2)

![Arquitetura](doc21/arquitetura.png)

Fonte do diagrama: [`doc21/arquitetura.dot`](doc21/arquitetura.dot) (Graphviz).

A solução é uma única aplicação web (um monólito), com a base de dados no mesmo servidor e dois fornecedores externos para as mensagens. Para uma barbearia com cerca de 377 marcações por mês e dois barbeiros, dividir em serviços separados só aumentava o custo e a manutenção (R14).

| Parte | O que faz | Onde corre |
| --- | --- | --- |
| Browser | Página pública e marcação (cliente); agenda e gestão (barbeiros e proprietário). Funciona no telemóvel sem instalar nada (RNF12) | Dispositivo de cada utilizador |
| Aplicação web | Páginas, ações do servidor e API. Verifica a sessão e o papel em cada pedido da área de gestão (RNF05) e o código da ligação pessoal (RNF06) | Servidor na UE (secção 3.3) |
| Base de dados | Guarda o modelo de domínio; garante que não há sobreposições (RNF09) | Mesmo servidor, sem acesso direto da Internet; cópia de segurança diária |
| Tarefa dos lembretes | A cada 5 minutos cria as mensagens que chegaram à hora, envia as pendentes e volta a tentar as que falharam (RNF10) | Mesmo servidor (tarefa agendada) |
| Fornecedor de email | Envia confirmações e lembretes por email | Externo (secção 3.3) |
| Fornecedor de SMS | Envia os lembretes por SMS | Externo (secção 3.3) |

Decisões:

1. **As mensagens passam por uma fila na base de dados** (entidade «Mensagem»). A marcação nunca fica à espera do fornecedor, e se o envio falhar fica registado e é repetido (RNF10, UC05).
2. **A tarefa corre a cada 5 minutos**, e não uma vez por dia como no protótipo (`vercel.json`, às 17:00), para cumprir os 5 minutos de tolerância do RNF10 e permitir o lembrete «1 hora antes».
3. **As horas guardam-se com fuso horário e mostram-se na hora de Lisboa** (RNF11).
4. **A comunicação é sempre por HTTPS** (RNF07), com certificado renovado automaticamente.

## 3. Tecnologias e custos (secção 3.3)

### 3.1 Tecnologias

| Camada | Tecnologia | Justificação | Alternativa considerada |
| --- | --- | --- | --- |
| Aplicação | Next.js com TypeScript | Já usada no protótipo; junta páginas e servidor num só projeto; a equipa conhece-a | Separar frontend e API (mais peças para manter) |
| Base de dados | PostgreSQL | Restrição de exclusão para impedir sobreposições (RNF09), já testada no protótipo; transações | MySQL (sem restrição de exclusão equivalente) |
| Alojamento | Servidor virtual na UE com a aplicação e a base de dados (proposta: Hetzner, Alemanha) | Cumpre o RNF04 e cabe no RNF19 (secção 3.3); permite uso comercial | Vercel Pro com Supabase (ver 3.3) |
| Email | Brevo | Plano gratuito de 300 emails por dia, que chega para as cerca de 750 por mês; servidores em França e Alemanha (RNF04) | Resend, usado no protótipo; empresa dos EUA, localização dos dados não confirmada |
| SMS | Infobip | Preço mais baixo dos dois comparados para Portugal; empresa europeia | Twilio, usado no protótipo (secção 3.2) |
| WhatsApp | Não entra no MVP | Ver secção 3.2 | — |

### 3.2 Comparação dos canais de mensagens

**SMS: preço por mensagem (um segmento), sem IVA, consultado a 15/12/2026**

| Destino | Infobip | Twilio |
| --- | --- | --- |
| Portugal | 0,0345 € | 0,0501 USD (≈ 0,046 €) |
| Reino Unido | 0,0350 € | 0,056 USD |
| Espanha | 0,0610 € | não consultado |
| França | 0,0674 € | 0,0798 USD |
| Alemanha | 0,0830 € | não consultado |
| Brasil | 0,0273 € | 0,0599 USD |
| Angola | 0,0520 € | não consultado |
| Cabo Verde | 0,1300 € | não consultado |

A conversão de dólares para euros usa a taxa implícita na tabela da Infobip (0,0345 € = 0,03762 USD, ou seja, 1 USD ≈ 0,917 €). Os preços da Infobip são médias entre as redes de cada país.

**Cuidado com os acentos.** Um SMS só tem 160 caracteres se usar o alfabeto GSM; letras como «ã», «õ», «á» ou «ç» passam a mensagem para outro formato, com 70 caracteres por segmento, e cada segmento é pago à parte. Um lembrete com acentos e a ligação pessoal ocupa facilmente dois segmentos e duplica o custo. Por isso o texto do SMS é escrito sem esses caracteres e com até 160 caracteres, e o RF11 mostra quantos segmentos ocupa. Exemplo, com um domínio fictício e um código de 22 caracteres (RNF06): `Bandeira Barber: lembrete do seu corte amanha as 15:30 com o Rui. Cancelar ou mudar: bb.pt/m/<codigo>` (cerca de 120 caracteres).

**Email.** O Brevo tem um plano gratuito de 300 emails por dia, sem prazo, com servidores em França e na Alemanha. Com 377 confirmações e até 377 lembretes por mês (cerca de 25 por dia), o custo é 0 €. Limitação: o email só chega a quem o deu (é opcional, RNF01).

**WhatsApp.** Uma mensagem de modelo «utilidade» (lembrete) para Portugal custa cerca de 0,0142 € (tabela da Meta, citada por um parceiro oficial), ou seja, cerca de 5,35 € por 377 lembretes. É o canal mais barato e é o preferido por alguns clientes. Não entra no MVP porque exige uma conta empresarial verificada pela Meta, um número próprio, modelos aprovados pela Meta e um fornecedor intermediário, e porque só chega a quem tem WhatsApp. Fica como canal a avaliar no 2.º semestre.

### 3.3 Custo mensal e decisão sobre o RNF19

Volume: 87 marcações por semana × 52 ÷ 12 ≈ **377 marcações por mês**. As contas usam o preço da Infobip para Portugal (0,0345 €) e mostram também o valor com IVA a 23 %, por não se saber se a barbearia o pode deduzir.

| Cenário de mensagens | SMS por mês | Infobip, sem IVA | Infobip, com IVA | Twilio, sem IVA |
| --- | --- | --- | --- | --- |
| A. Como no RNF19: confirmação e 1 a 2 lembretes, tudo por SMS | 754 a 1 131 | 26,01 € a 39,02 € | 32,00 € a 47,99 € | 34,64 € a 51,96 € |
| B. **Proposta:** confirmação no ecrã e por email; 1 lembrete por SMS na véspera, com a ligação; 2.º lembrete (1 hora antes) só por email | 377 | **13,01 €** | **16,00 €** | 17,32 € |
| C. Como B, mais confirmação por SMS só nas marcações feitas pelos barbeiros (33 %) | 501 | 17,28 € | 21,26 € | 23,02 € |
| D. Como B, mas os dois lembretes por SMS | 754 | 26,01 € | 32,00 € | 34,64 € |

**Números estrangeiros.** O proprietário tem clientes com números estrangeiros, mas não se sabe quantos. Se 10 % dos SMS (38 por mês) forem para números estrangeiros, o cenário B sobe cerca de 1,01 € (todos para Espanha), 1,84 € (todos para a Alemanha) ou 3,63 € (todos para Cabo Verde, o destino mais caro da tabela). A percentagem é uma hipótese da equipa, a confirmar com o proprietário.

**Ligação pessoal nas marcações em cima da hora** (revisto a 30/12/2026, parecer da E7). No cenário B, quem não dá email só recebe a ligação pessoal no lembrete da véspera. Se a marcação for criada depois desse lembrete (por exemplo, no próprio dia), a confirmação sai logo por SMS, com a ligação, em vez do lembrete (RF10). O número de SMS não aumenta, porque essa marcação já não recebe o lembrete.

**Alojamento.**

| Opção | Custo por mês | Observações |
| --- | --- | --- |
| H1. Servidor virtual Hetzner (CX23, Alemanha) com a aplicação e o PostgreSQL | 5,99 € sem IVA (7,37 € com IVA), mais cópias de segurança automáticas (preço a confirmar; estimado em cerca de 1,50 € com IVA) | Dados na UE; uso comercial permitido. Exige manutenção (atualizações e cópias de segurança), documentada para o proprietário (RNF18, R14) |
| H2. Vercel Pro (aplicação) e Supabase Free (base de dados em Frankfurt) | 20 USD (≈ 18,34 €) sem IVA | O Supabase Free não tem cópias de segurança automáticas e suspende projetos sem atividade durante uma semana. A Vercel é uma empresa dos EUA (certificada no Data Privacy Framework) |
| H3. Vercel Hobby e Supabase Free (como no protótipo) | 0 € | **Excluída:** o plano Hobby da Vercel só permite uso pessoal e não comercial |

**Totais por mês, com IVA, sem o domínio** (o domínio soma cerca de 1,59 € por mês, ver abaixo):

| Combinação | Total | Cumpre o RNF19 (≤ 33 €)? |
| --- | --- | --- |
| H1 + Brevo gratuito + cenário B | ≈ 7,37 + 1,50 + 0 + 16,00 = **≈ 24,90 €** | Sim, com margem para números estrangeiros |
| H1 + Brevo gratuito + cenário C | ≈ 30,10 € | Sim, com pouca margem |
| H1 + Brevo gratuito + cenário D | ≈ 40,90 € | Não |
| H2 + Brevo gratuito + cenário B | ≈ 18,34 € (sem IVA) + 16,00 € = **≈ 34,30 €** | Não, mesmo sem o IVA da Vercel |

**Proposta da equipa (validada pelo proprietário a 29/12/2026, documento 24):** alojamento H1, email pelo Brevo e cenário B, com um custo estimado de cerca de 25 € por mês com IVA, abaixo dos 33 € que paga hoje à BUK. **Domínio:** um `.pt` custa 15,49 € mais IVA no primeiro ano (19,05 € com IVA) e 13,39 € mais IVA nas renovações, na OVHcloud (consultado a 30/12/2026), ou seja, cerca de 1,59 € por mês com IVA; com ele, o total do cenário B fica em cerca de 26,50 €. Se o proprietário quiser confirmação por SMS nas marcações feitas pelos barbeiros, o cenário C também cabe no RNF19, mas com pouca margem.

**Custo com a meta de ocupação** (acrescentado a 30/12/2026, parecer da E7). Os 377 SMS correspondem à ocupação atual (cerca de 55 %). Se a meta de 80 % for atingida, as marcações sobem na mesma proporção, para cerca de 548 por mês (377 × 80 ÷ 55). No cenário B, os SMS passam a 18,91 € sem IVA (23,25 € com IVA) e o total, com o alojamento (8,87 €) e o domínio (1,59 €), a cerca de 33,70 € com IVA, um pouco acima dos 33 € (sem IVA, cerca de 27,40 €). Se isso acontecer, as opções são: o proprietário aceitar o valor, como o RNF19 prevê; enviar o lembrete por email, e não por SMS, a quem deu email; ou negociar o preço com a Infobip com o volume real. Os números estrangeiros somam ao valor acima.

**Consequências nos outros documentos** (a acertar com o Francisco):

- **RF10 e US08.** A confirmação passa a ser mostrada no ecrã e enviada por email quando o cliente deu email; a ligação pessoal segue sempre no lembrete por SMS. A confirmação por SMS fica como opção do proprietário (cenário C).
- **RF13.** O canal fica escolhido por tipo de mensagem e por lembrete (por exemplo, véspera por SMS e 1 hora antes por email).
- **RNF19.** O volume passa de «750 a 1 130 mensagens» para «cerca de 377 SMS por mês», com a proposta acima.
- **R8 e R9.** Os riscos passam a ter números: 16 € de SMS por mês no cenário B e a dependência de dois fornecedores (Infobip e Brevo).

## 4. Fornecedores e localização dos dados (RNF04)

| Fornecedor | Função | Sede | Onde ficam os dados | Estado |
| --- | --- | --- | --- | --- |
| Hetzner | Servidor e base de dados (H1) | Alemanha | Centros de dados na Alemanha e na Finlândia (ISO/IEC 27001) | Confirmado na página do fornecedor; acordo de subcontratação a assinar na contratação |
| Brevo | Email | França | Servidores em França e na Alemanha | Confirmado na página do fornecedor |
| Infobip | SMS | Croácia (UE) | Centros de dados na UE por omissão; a pedido, a conta fica com os dados só na UE («EU region-locked»), o que também limita o suporte a pessoal na UE ou em países com proteção adequada | Confirmado na página de subcontratantes da Infobip (30/12/2026). Pedir a opção só UE ao abrir a conta, para cumprir o RNF04; não foi encontrado se tem custo |
| Supabase (só em H2) | Base de dados | EUA | Região de Frankfurt (eu-central-1), à escolha | Região confirmada na documentação |
| Vercel (só em H2) | Aplicação | EUA | Não confirmado; empresa certificada no Data Privacy Framework | A confirmar |
| Twilio (alternativa) | SMS | EUA | Não confirmado | Não escolhido |

O texto das mensagens leva o nome do cliente, a hora e a ligação pessoal; por isso o fornecedor de SMS e o de email também são subcontratantes e têm de ter acordo de subcontratação (RGPD, art. 28.º).

## 5. Pendências

1. ~~Confirmar com o proprietário o cenário de mensagens e o alojamento~~: feito a 29/12/2026 (cenário B; manutenção do servidor delegada na equipa).
2. Perguntar ao proprietário, ou ver no histórico da BUK, quantos clientes têm número estrangeiro e de que países.
3. Confirmar o preço das cópias de segurança da Hetzner e se a barbearia deduz o IVA (o preço do domínio foi consultado a 30/12/2026).
4. Confirmar se a opção de dados só na UE da Infobip tem custo e se aceita uma conta deste tamanho sem contrato anual (a localização foi confirmada a 30/12/2026).
5. Atualizar o esquema da base de dados do protótipo com as diferenças da secção 1.3 (2.º semestre).

## Fontes (consultadas a 15/12/2026)

- Infobip, SMS pricing: https://www.infobip.com/pricing/sms
- Twilio, SMS pricing Portugal: https://www.twilio.com/en-us/sms/pricing/pt; Reino Unido: https://twilio.com/sms/pricing/gb; França: https://twilio.com/sms/pricing/fr; Brasil: https://twilio.com/sms/pricing/br
- Brevo, Transactional email (plano gratuito e localização dos dados): https://www.brevo.com/pricing/transactional-email/see-all-features/
- Meta, Pricing on the WhatsApp Business Platform: https://developers.facebook.com/docs/whatsapp/pricing; tarifas para Portugal citadas por Whautomate: https://whautomate.com/whatsapp-business-api-pricing-portugal
- Hetzner, Cloud: https://www.hetzner.com/cloud/; preço do CX23 após o ajuste de 15/06/2026: https://betterstack.com/community/guides/web-servers/hetzner-cloud-review/
- Vercel, Fair Use Guidelines (uso comercial): https://vercel.com/docs/limits/fair-use-guidelines; preços: https://vercel.com/pricing
- Supabase, Regions: https://supabase.com/docs/guides/platform/regions; Project Pausing: https://supabase.com/docs/guides/platform/free-project-pausing; Pricing: https://supabase.com/pricing
- Protótipo: `db/schema.sql`, `src/lib/notify.ts` e `vercel.json`, ramo `prototipo-v0`
- Infobip, subcontratantes e localização dos dados (consultado a 30/12/2026): https://www.infobip.com/policies/processors
- OVHcloud, nomes de domínio .pt (consultado a 30/12/2026): https://www.ovhcloud.com/pt/domains/tld/pt/
