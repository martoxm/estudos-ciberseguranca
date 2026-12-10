# Modelo OSI × TCP/IP

> Rascunho da semana 1. Preencher com as minhas palavras conforme vou estudando cada dia.

## 1 · O que é uma rede

- LAN é a rede local, da minha casa ou do escritório. É um dos tamanhos: PAN, LAN, MAN, WAN.
- WAN é rede de longa distância. A internet é a maior WAN.
- A internet é a rede pública de redes, ligadas pelos roteadores dos provedores.
- Os dados vão quebrados em pacotes, que podem ir por caminhos diferentes (comutação de pacotes).
- Deep web é só o que não está indexado, tipo meu e-mail. Dark web é a parte que precisa de Tor.

Eu achava que a internet era "uma rede grande". Na verdade é uma rede de redes.

Segurança: URL escondida não é proteção. Um `/api/admin` sem autenticação está exposto mesmo fora do Google.

## 2 · Camadas 7 a 5 e OSI × TCP/IP

- Frase pra decorar de cima pra baixo: a Aplicação Apresenta a Sessão, Transporta pela Rede e Enlaça o Físico (7 → 1).
- O TCP/IP junta as camadas 5, 6 e 7 do OSI numa só (Aplicação) e junta a 1 e a 2 em Acesso à rede. Fica com 4: Aplicação, Transporte, Internet, Acesso à rede.
- HTTP, DNS, TLS e o login com sessão moram nessas camadas de cima.
- Um firewall comum olha só até a camada 4 (IP e porta). O que vai dentro do HTTP é camada 7, então ele não vê. Pra isso existe o WAF.

Eu achava que o firewall protegia "tudo". Na verdade ele deixa passar a porta 443 inteira, e um SQL injection vai junto.

Segurança: proteger a camada 7 é trabalho da minha aplicação (validação, autenticação) e do WAF, não do firewall de rede.

## As 7 camadas do OSI

| # | Camada | O que faz | Protocolo/exemplo |
|---|--------|-----------|-------------------|
| 7 | Aplicação | | |
| 6 | Apresentação | | |
| 5 | Sessão | | |
| 4 | Transporte | | |
| 3 | Rede | | |
| 2 | Link de dados | | |
| 1 | Física | | |

## As camadas do TCP/IP e a equivalência com o OSI

| TCP/IP | Camadas OSI equivalentes |
|--------|--------------------------|
| | |

## PDU e SAP

-

## Endereçamento físico (MAC) × lógico (IP)

-

## Na prática: meu React chamando a minha API .NET

Por quais camadas passa uma requisição `GET /api/...` do navegador até a API?

1.

## O que ainda me confunde

-

## Perguntas de revisão

<details>
<summary>1. </summary>

</details>
