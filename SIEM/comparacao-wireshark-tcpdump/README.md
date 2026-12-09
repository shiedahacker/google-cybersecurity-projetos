**Português** · [English](README.en.md)

# Comparação entre Wireshark e tcpdump

> **Contexto:** Google Cybersecurity Professional Certificate (curso Sound the Alarm: Detection and Response)
> **Habilidades:** análise de tráfego de rede, captura de pacotes, filtros de captura e de exibição, pesquisa em documentação oficial

## Descrição do projeto

Nesta atividade, pesquisei as diferenças e as semelhanças entre o Wireshark e o tcpdump, duas ferramentas que os analistas usam para capturar e analisar pacotes de rede. Usei principalmente as fontes oficiais: o guia do usuário do Wireshark, o site do tcpdump e a página de manual (man page) do tcpdump.

Depois, organizei o que aprendi em um diagrama de Venn. Cada círculo mostra o que é próprio de cada ferramenta, e o meio mostra o que elas têm em comum.

O diagrama preenchido está em [`comparacao-wireshark-tcpdump.pdf`](comparacao-wireshark-tcpdump.pdf).

![Diagrama de Venn comparando Wireshark e tcpdump](diagrama-wireshark-tcpdump.png)

## Análise

| Critério | Wireshark | tcpdump |
|---|---|---|
| Interface | Gráfica (GUI), com painéis de lista, detalhes e bytes dos pacotes | Linha de comando, sem interface gráfica |
| Licença | Código aberto, GPL v2 | Código aberto, BSD |
| Onde roda | Windows (com Npcap), macOS e Linux | Mais comum em Linux e Unix, usa a libpcap |
| Análise | Decodifica e colore centenas de protocolos e gera estatísticas | Mostra um resumo de cada pacote em texto |
| Filtros | Filtros de captura e filtros de exibição | Filtros de captura (sintaxe da libpcap) |
| Uso recomendado | Investigação detalhada de uma captura | Capturas rápidas, inclusive em servidores remotos via SSH |
| Limitação | Usa muita memória em capturas grandes | Saída em texto é mais difícil de ler em análises longas |

**Semelhanças:**
- As duas são gratuitas e de código aberto.
- As duas capturam tráfego ao vivo e salvam em arquivos pcap.
- As duas usam a sintaxe de filtro de captura da libpcap (BPF).
- As duas precisam de permissão especial para capturar tráfego da interface de rede.

## O que aprendi

- As duas ferramentas se completam. Posso capturar com o tcpdump em um servidor (`-w` salva o arquivo) e depois abrir o arquivo pcap no Wireshark para analisar com calma.
- O Wireshark é melhor para entender os detalhes de um protocolo. O tcpdump é melhor quando preciso de algo rápido ou não tenho interface gráfica.
- Ler a documentação oficial é o jeito mais seguro de confirmar como uma ferramenta funciona.
