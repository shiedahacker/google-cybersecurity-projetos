**Português** · [English](README.en.md)

# Análise de um hash malicioso no VirusTotal com a Pirâmide da Dor

> **Contexto:** Google Cybersecurity Professional Certificate (curso Sound the Alarm: Detection and Response)
> **Habilidades:** VirusTotal, indicadores de comprometimento (IoCs), Pirâmide da Dor, MITRE ATT&CK, triagem de alertas no SOC

## Descrição do projeto

Nesta atividade, eu era analista de nível 1 no SOC de uma empresa de serviços financeiros. Um alerta mostrou que um funcionário recebeu por e-mail uma planilha protegida por senha, com a senha no próprio e-mail. Quando ele abriu o arquivo, um malware foi executado no computador.

Recebi o hash SHA256 do arquivo e usei o VirusTotal para decidir se ele era malicioso e para encontrar outros indicadores de comprometimento (IoCs). Depois, organizei esses IoCs na Pirâmide da Dor.

A atividade preenchida está em [`piramide-da-dor-virustotal.pdf`](piramide-da-dor-virustotal.pdf). Também registrei a investigação como o registro 2 do meu [diário de incidentes](../diario-de-incidentes/).

## Linha do tempo do alerta

| Horário | Evento |
|---|---|
| 13h11 | O funcionário recebe um e-mail com um anexo |
| 13h13 | O funcionário baixa e abre o arquivo usando a senha do e-mail |
| 13h15 | Vários executáveis não autorizados são criados no computador |
| 13h20 | O IDS detecta os executáveis e envia um alerta ao SOC |

**Hash SHA256:** `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b`

## O arquivo é malicioso?

Sim. Consultei o VirusTotal em 10/12/2026, e os números podem mudar com o tempo.

| Sinal | O que encontrei |
|---|---|
| Fornecedores | 53 de 70 marcaram o arquivo como malicioso |
| Pontuação da comunidade | -295 |
| Rótulo mais comum | trojan.flagpro/fragtor (trojan e backdoor) |
| Sandboxes | 4 sandboxes classificaram o arquivo como malware |

Os três sinais que o curso pede para olhar (proporção de fornecedores, pontuação da comunidade e análise dos fornecedores) apontam na mesma direção.

## IoCs na Pirâmide da Dor

![Pirâmide da Dor preenchida](piramide-da-dor.png)

| Nível da pirâmide | IoC | Onde encontrei |
|---|---|---|
| Valores de hash | MD5 `287d612e29b71c90aa54947313810a25` | Guia Details |
| Endereços IP | `207.148.109.242` | Guia Behavior, nos IPs resolvidos para org.misecure.com |
| Nomes de domínio | `org.misecure.com` (12 de 92 fornecedores o marcam) | Guias Relations e Behavior |
| Artefatos de rede/host | Requisição `GET http://org.misecure.com/index.html` | Guia Behavior, em HTTP Requests |
| Ferramentas | Internet Explorer automatizado via COM (`iexplore.exe -Embedding`) | Guia Behavior e resumo do código |
| TTPs | T1071 Protocolo de camada de aplicação (C2 via HTTP) e T1056 Captura de entrada | Guia Behavior, na matriz do MITRE ATT&CK |

**Observação sobre o IP:** só 1 de 92 fornecedores marca o 207.148.109.242 como malicioso, e o domínio resolve para vários outros IPs. Por isso, o domínio e o hash são indicadores mais confiáveis que esse IP.

## O que aprendi

- Na base da pirâmide ficam os IoCs fáceis de trocar, como hashes e IPs. No topo ficam os TTPs, que dão mais trabalho para o atacante mudar. Bloquear só o hash ajuda pouco.
- O VirusTotal mostra muitos domínios e IPs legítimos, como os do Google e da Microsoft. Usei a coluna de detecções para separar o que é suspeito.
- A senha no próprio e-mail é um truque para o arquivo criptografado passar pelo filtro de e-mail sem ser analisado.
- Nenhuma ferramenta sozinha resolve. O VirusTotal é um bom ponto de partida, mas eu confirmaria esses IoCs com outras fontes antes de bloquear tudo.
