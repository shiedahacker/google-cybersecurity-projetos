**Português** · [English](README.en.md)

# Tíquete de alerta de phishing: investigação com playbook

> **Contexto:** Google Cybersecurity Professional Certificate (curso Sound the Alarm: Detection and Response)
> **Habilidades:** triagem de alertas no SOC, playbook de resposta a phishing, análise de e-mail, encaminhamento de tíquetes

## Descrição do projeto

Nesta atividade, continuei como analista de nível 1 no SOC de uma empresa de serviços financeiros. Na atividade anterior, confirmei no [VirusTotal](../piramide-da-dor-virustotal/) que o anexo de um e-mail era malicioso. Agora, segui o playbook de phishing da empresa para terminar a investigação e decidir se o tíquete A-2703 devia ser encerrado ou encaminhado.

Também registrei a investigação como o registro 3 do meu [diário de incidentes](../diario-de-incidentes/).

O tíquete preenchido está em [`tiquete-de-alerta-phishing.pdf`](tiquete-de-alerta-phishing.pdf).

### Visualização

![Página 1](pagina-1.png)

![Página 2](pagina-2.png)

## O alerta

| Campo | Valor |
|---|---|
| ID do tíquete | A-2703 |
| Alerta | SERVER-MAIL Tentativa de phishing com possível download de malware |
| Gravidade | Média |
| Remetente | Def Communications `<76tguyhh6tgftrt7tg.su>` `<114.114.114.114>` |
| Destinatário | `hr@inergy.com` `<176.157.125.93>` |
| Enviado em | Quarta-feira, 20 de julho de 2022, 09:30:14 |
| Assunto | Re: Infrastructure Egnieer role |
| Anexo | `bfsvc.exe` (hash já confirmado como malicioso) |

## Como segui o playbook

| Etapa do playbook | O que fiz | Resultado |
|---|---|---|
| 2. Avaliar o alerta | Analisei gravidade, remetente, destinatário, assunto, corpo e anexo | Vários sinais de phishing |
| 3.0. Tem links ou anexos? | Encontrei o anexo `bfsvc.exe`, sem abrir o arquivo | Sim, tem anexo |
| 3.1. É malicioso? | Usei o resultado do VirusTotal da atividade anterior | Sim, 53 de 70 fornecedores marcam o hash |
| 3.2. Atualizar e encaminhar | Mudei o status para **Escalated** (Encaminhado) e escrevi os comentários | Tíquete enviado ao nível 2 |

## Por que encaminhei o tíquete

- **O anexo é malicioso.** O hash do `bfsvc.exe` já foi confirmado no VirusTotal, e o playbook manda encaminhar quando o anexo é malicioso. A gravidade média também indica que pode ser preciso encaminhar.
- **O remetente não é confiável.** O nome "Def Communications" não combina com a assinatura "Clyde West", e o endereço `76tguyhh6tgftrt7tg.su` parece aleatório. O texto tem erros como "Egnieer" e "Ingergy".
- **O anexo não é o que diz ser.** O e-mail fala de um currículo, mas o arquivo é um executável (`.exe`). A senha veio no próprio e-mail, um truque comum para o arquivo passar pelos filtros sem ser analisado.

## O que aprendi

- O playbook deixa a decisão clara: com anexo malicioso, o tíquete vai para o nível 2, sem depender só da minha opinião.
- Um e-mail de phishing pode parecer uma candidatura de emprego normal. O RH é um alvo fácil porque recebe anexos de desconhecidos o tempo todo.
- Nunca abri o anexo. Analisei só os detalhes do e-mail e o hash, como o playbook orienta.
