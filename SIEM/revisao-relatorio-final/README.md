**Português** · [English](README.en.md)

# Revisão do relatório final de uma violação de dados

> **Contexto:** Google Cybersecurity Professional Certificate (curso Sound the Alarm: Detection and Response)
> **Habilidades:** ciclo de vida de incidentes, leitura de relatório final, análise de causa raiz, lições aprendidas

## Descrição do projeto

Nesta atividade, eu era um analista de nível 1 recém-contratado no SOC de uma empresa de varejo de médio porte. Nessa empresa, o e-commerce responde por 80% das vendas. Antes de eu entrar, a empresa sofreu uma violação de dados de clientes. Na minha primeira semana, revisei o relatório final do incidente para entender o que aconteceu, quando, como a empresa respondeu e o que ela recomenda.

Registrei a revisão como o registro 4 do meu [diário de incidentes](../diario-de-incidentes/).

### Visualização

![Registro 4 do diário de incidentes](../diario-de-incidentes/registro-4.png)

## Meta 1: o que aconteceu

| Item | Resumo |
|---|---|
| Tipo de incidente | Roubo de dados seguido de extorsão |
| Dados afetados | Dados pessoais (PII) e financeiros de cerca de 50 mil clientes |
| Causa raiz | Falha no aplicativo web de e-commerce que permitia **navegação forçada** |
| Como funcionou | O atacante trocava o número do pedido na URL da página de confirmação de compra e via pedidos de outros clientes |
| Impacto | Cerca de US$ 100 mil em custos diretos e possível perda de receita |

O relatório explica a causa raiz na seção **Investigação**.

## Meta 2: quando aconteceu

| Data (horário do Pacífico) | Evento |
|---|---|
| 22/12/2022, 15h13 | Um funcionário recebe um e-mail que diz ter roubado dados de clientes e pede US$ 25 mil em criptomoeda. Ele acha que é spam e apaga o e-mail |
| 28/12/2022 | O mesmo remetente manda uma amostra dos dados roubados e aumenta o pedido para US$ 50 mil. O funcionário avisa a equipe de segurança |
| 28/12/2022, 19h20 | Data e hora do incidente registradas no resumo executivo |
| 28 a 31/12/2022 | A equipe investiga como os dados foram roubados e qual foi o tamanho do roubo |

## Meta 3: ações de resposta

- A equipe de segurança foi até o local para investigar.
- A equipe analisou os logs de acesso do aplicativo web. Uma única origem tinha um volume muito alto de pedidos em sequência.
- A empresa trabalhou com o setor de relações públicas para avisar os clientes sobre a violação.
- A empresa ofereceu serviços gratuitos de proteção de identidade aos clientes afetados.

## Meta 4: recomendações para evitar novos casos

| Recomendação | Por que ajuda |
|---|---|
| Varreduras de vulnerabilidade e testes de invasão de rotina | Encontrar falhas como essa antes do atacante |
| Lista de permissões (allowlist) de URLs, bloqueando o resto | Impedir o acesso a páginas fora do esperado |
| Só usuários autenticados podem acessar o conteúdo | Cada cliente vê apenas os próprios pedidos |

A proteção de identidade foi uma ação de resposta para os clientes afetados, não uma medida para evitar novos incidentes.

## O que aprendi

- A navegação forçada é simples: bastava mudar um número na URL. Controle de acesso em cada página resolve esse tipo de falha.
- O funcionário apagou o primeiro e-mail achando que era spam, e isso atrasou a resposta em seis dias. Treinar a equipe para reportar e-mails estranhos faz diferença.
- Os logs mostravam muitos pedidos sequenciais vindos de uma só origem. Um alerta no SIEM para esse padrão poderia ter detectado o ataque mais cedo.
- O cenário fala em mais de um milhão de usuários, mas o relatório diz cerca de 50 mil registros. Segui o número do relatório, que é a fonte oficial.
