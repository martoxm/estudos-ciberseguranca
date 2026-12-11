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

## 3 · Camadas 4 a 1, encapsulamento e ARP

- O MAC identifica a placa de rede dentro da rede local. Ele é tipo o RG do equipamento: vem gravado e não muda.
- O IP é o endereço lógico, tipo o endereço de casa. É ele que leva o pacote de ponta a ponta.
- Encapsulamento é cada camada pegar o que veio da camada de cima e colocar o seu cabeçalho em volta (dados → segmento → pacote → quadro → bits). No destino cada camada tira o seu.
- O ARP descobre o MAC a partir do IP dentro da rede local ("quem tem o IP 192.168.0.1?").
- Em cada salto (roteador) o quadro é refeito: o MAC de origem e de destino no cabeçalho trocam, o IP continua o mesmo.

Eu achava que o MAC do equipamento mudava a cada salto. Na verdade o MAC da placa não muda: o que muda é o cabeçalho do quadro, que passa a ter o MAC do próximo salto. E encapsular não é esconder, é embrulhar com mais um cabeçalho.

Segurança: o ARP não tem autenticação, então qualquer um na mesma rede pode responder "sou eu" (ARP spoofing) e ficar no meio do caminho. Por isso HTTPS até na rede interna.

## 4 · Cliente-servidor, P2P, camadas e cluster

- Cliente-servidor: o cliente pede e o servidor responde. No meu caso o React é o cliente e a API .NET é o servidor.
- P2P: cada nó é cliente e servidor ao mesmo tempo, não tem um servidor central (ex.: torrent).
- Arquitetura em 3 camadas: apresentação (o front), regra de negócio (a API) e dados (o banco). Cada uma só conversa com a vizinha.
- Cluster: vários servidores trabalhando juntos como se fossem um só, pra aguentar carga e continuar no ar se um cair.

Eu achava que essas "camadas" eram as mesmas do OSI. Na verdade são camadas da aplicação, outra divisão: as 3 rodam em cima da camada 7.

Segurança: a API fica exposta pra qualquer um, não só pro meu front. Validação no React é só conforto pro usuário; quem barra de verdade é a API (autenticação, autorização e validação) e o banco nunca fica aberto direto.

## 5 · Cache, proxy e VPN

- Cache é guardar uma cópia perto de quem usa. Hit é quando acha, miss quando busca na origem, e o TTL diz por quanto tempo a cópia vale.
- Proxy direto fica do lado do cliente (a empresa sai pra internet por ele). Proxy reverso fica na frente dos servidores: TLS, balanceamento, cache e WAF (Nginx, Application Gateway, Cloudflare).
- VPN é um túnel criptografado que me faz aparecer dentro de outra rede. Site-to-site liga redes, acesso remoto liga o meu notebook.

Pegadinha: a VPN cifra só até o servidor da VPN, não até o site, e não me deixa anônimo.

Segurança: resposta com dado do usuário sem `Cache-Control: no-store` pode ficar no cache e ir pra outra pessoa. E atrás do proxy reverso o `X-Forwarded-For` pode ser forjado, então no ASP.NET só confiar nos proxies conhecidos.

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
