# Modelo OSI × TCP/IP

> Semana 1 de redes. Anotações por dia e fechamento no fim.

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

## Fechamento da semana

### OSI × TCP/IP

| # | Camada OSI | O que faz | Exemplo | TCP/IP | PDU |
|---|------------|-----------|---------|--------|-----|
| 7 | Aplicação | O que o programa usa pra conversar | **HTTP**, DNS | Aplicação | dados |
| 6 | Apresentação | Formato e criptografia | TLS, JSON | Aplicação | dados |
| 5 | Sessão | Abre e mantém a conversa | sessão TLS | Aplicação | dados |
| 4 | Transporte | Porta, entrega fim a fim | **TCP**, UDP | Transporte | segmento |
| 3 | Rede | Endereço lógico e rota | **IP** | Internet | pacote |
| 2 | Enlace | Entrega no mesmo link, por MAC | **Ethernet**, Wi-Fi, ARP | Acesso à rede | quadro |
| 1 | Física | Sinal no cabo ou no ar | cabo, rádio | Acesso à rede | bits |

PDU é o nome do "pacote" em cada camada. SAP é o ponto onde uma camada entrega pra de cima (na camada 4, a porta).

### MAC × IP

| | MAC | IP |
|---|-----|----|
| Camada | 2 | 3 |
| Muda? | Fixo na placa | Depende da rede |
| Alcance | Só a rede local | Ponta a ponta |
| No caminho | Cabeçalho do quadro troca a cada salto | Continua o mesmo |

### Na prática: meu React chamando a minha API .NET

`fetch("https://api.minhaapp.com/api/pedidos")`

1. **7** · O navegador monta o `GET /api/pedidos` com headers e o token.
2. **7** · O DNS traduz `api.minhaapp.com` pro IP.
3. **6/5** · O TLS negocia a chave e cifra tudo (HTTPS).
4. **4** · O TCP abre conexão com a porta 443 (handshake) e quebra em segmentos.
5. **3** · Cada segmento vira pacote com IP de origem e destino.
6. **2** · O ARP acha o MAC do roteador e o pacote vira quadro Ethernet/Wi-Fi.
7. **1** · Vira sinal. A cada roteador o quadro é refeito, o IP fica.
8. No servidor sobe ao contrário: proxy reverso/WAF, Kestrel, controller, resposta.

### Ligação com React/.NET

- Firewall fica nas camadas 3 e 4. O ataque no corpo do HTTP é camada 7: quem barra é a minha API e o WAF.
- Validação no React é só UX. Autenticação, autorização e validação ficam na API.
- Atrás do proxy reverso, `X-Forwarded-For` só vale vindo de proxy conhecido.
- Resposta com dado do usuário leva `Cache-Control: no-store`.

### Dúvidas que sobraram

- Onde exatamente o TLS fica: camada 6, 5 ou entre a 4 e a 7? Cada fonte diz uma coisa.
- Como o ARP spoofing funciona na prática (ver no Wireshark na semana 4).

### Perguntas de revisão

<details>
<summary>1. Por que o firewall de rede não barra um SQL injection?</summary>

Porque ele olha IP e porta (camadas 3 e 4). O SQL injection vai dentro do HTTP, na camada 7, pela porta 443 liberada. Quem barra é a validação da API e o WAF.
</details>

<details>
<summary>2. Num pacote indo do meu PC até a API, o que muda a cada roteador: o IP ou o MAC?</summary>

O MAC do cabeçalho do quadro (origem e destino do próximo salto). O IP de origem e destino continua o mesmo. O MAC da placa nunca muda.
</details>

<details>
<summary>3. Quais camadas do OSI viram a camada Aplicação do TCP/IP? E a Acesso à rede?</summary>

Aplicação = 5, 6 e 7. Acesso à rede = 1 e 2.
</details>

<details>
<summary>4. Qual a diferença entre proxy direto e reverso?</summary>

O direto fica do lado do cliente (usuários saem por ele). O reverso fica na frente dos servidores e faz TLS, balanceamento, cache e WAF.
</details>

<details>
<summary>5. O que a VPN protege e o que não protege?</summary>

Cifra o caminho até o servidor da VPN e me coloca dentro de outra rede. Não cifra do servidor da VPN até o site, e não dá anonimato: o provedor da VPN vê tudo.
</details>
