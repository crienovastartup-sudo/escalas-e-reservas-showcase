# Escalas de Equipe e Reservas de Alojamento

> **Vitrine.** O código-fonte deste sistema é privado. Este repositório mostra o que o sistema faz.
> Projeto sob gestão de [David Araújo](https://www.linkedin.com/in/davidjaraujo) · INTERA Technology

![Calendário de escalas](screenshots/01-escala.png)

## O problema

Organizações com muitos voluntários e grupos visitantes montam escalas e reservas em planilhas, com conflitos de data e pouca visibilidade.

## A solução

Dois aplicativos web: um para escalar equipes por setor e turno, outro para grupos reservarem alojamento com regras definidas pelo administrador.

## Funcionalidades

**Escalas**
- Calendário de escalas por setor, turno e voluntário
- Replicar uma escala para outra data com um toque
- Relatórios em PDF por data, por voluntário, por setor e geral
- Contagem de participantes por sessão, com abertura e fechamento da sessão
- Mensagens internas entre a equipe
- Interface em mais de um idioma

**Reservas de alojamento**
- Painel anual com total de grupos, participantes e pedidos pendentes
- Calendário mensal com ocupação por semana e por quarto
- Login por grupo, gerado pelo administrador
- Cadastro de quartos, bloqueio de datas e reservas avulsas
- Pedidos de alteração e cancelamento pelo próprio grupo
- Histórico de alterações

## Telas

**Escalas**

| Escala do dia | Contagem por sessão | Menu |
| --- | --- | --- |
| ![](screenshots/02-escala-do-dia.png) | ![](screenshots/03-controle-sessao.png) | ![](screenshots/04-escala-menu.png) |

**Reservas**

| Painel | Calendário de ocupação |
| --- | --- |
| ![](screenshots/05-reservas-painel.png) | ![](screenshots/06-reservas-calendario.png) |

*Nomes e fotos de pessoas ocultados nas imagens.*

## Tecnologias

HTML · JavaScript · Cloudflare Workers · Cloudflare D1 (SQLite) · Google Apps Script

## Demonstração

Demonstração disponível sob solicitação pelo [LinkedIn](https://www.linkedin.com/in/davidjaraujo).

---

**English:** Two web apps: volunteer scheduling by department and shift (one-tap replication, PDF reports, session head count, internal messaging) and group lodging reservations (annual dashboard, monthly occupancy calendar, room management, date blocking and change requests). Source code is private; demo on request.
