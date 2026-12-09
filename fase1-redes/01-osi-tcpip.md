# Modelo OSI × TCP/IP

> Rascunho da semana 1. Preencher com as minhas palavras conforme vou estudando cada dia.

## Dia 1 · O que é uma rede

Rede é um conjunto de dispositivos trocando dados por regras combinadas, que são os protocolos.

**Tamanhos de rede**

- PAN: pessoal, tipo Bluetooth.
- LAN: rede local, como a da minha casa ou do escritório.
- MAN: cidade.
- WAN: longa distância, por exemplo os links entre filiais de uma empresa.

**Internet, intranet e extranet**

- A internet é a maior WAN que existe: uma rede pública feita de várias redes interligadas.
- Intranet são os serviços internos da empresa, tipo o ERP rodando na rede interna.
- Extranet é um pedaço da intranet aberto para parceiros ou clientes.

**Comutação de pacotes**

A mensagem é quebrada em pacotes. Eles podem ir por caminhos diferentes e são remontados no destino. É isso que faz a internet continuar funcionando quando um caminho cai.

**Quem define os padrões**

- O IETF publica os padrões da internet como RFCs. O HTTP/1.1, por exemplo, é a RFC 9112.
- O IEEE cuida de Ethernet (802.3) e Wi-Fi (802.11).

**Surface, deep e dark web**

- Surface web é o que o Google indexa.
- Deep web é tudo que não está indexado, e é a maior parte. Meu e-mail, o internet banking e a API do meu sistema estão nela, e isso é normal.
- Dark web é uma parte pequena que só abre com software próprio, tipo Tor (.onion). É lá que circulam vazamentos de senha.

**O que corrigi**

- Eu achava que LAN "é o tamanho da rede". Na verdade LAN é um dos tamanhos (o local). A classificação por tamanho é PAN, LAN, MAN, WAN.
- Eu escrevi que a internet é "a maior rede". Mais preciso: é a maior WAN, e não é uma rede só, é uma rede de redes ligadas por roteadores dos provedores.
- Nas minhas frases faltou comutação de pacotes e deep × dark web. Ficaram anotados acima.

**Ligação com segurança**

Uma URL que não aparece no Google não está protegida. Se eu tenho um `/api/admin` sem autenticação, qualquer um que descobrir o endereço acessa. Segurança por obscuridade não conta.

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
