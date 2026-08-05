# curso-avancado-scrape-website
Curso freeCodeCamp "Web Scraping with Python &amp; JavaScript – MERN Stack Full Course"


Proxy Rotation (ou rotação de proxies) é uma técnica automatizada em que um sistema troca o endereço IP (o proxy) utilizado para fazer requisições na internet a cada nova requisição ou a cada determinado intervalo de tempo.

Em vez de acessar um site centenas de vezes usando sempre o mesmo IP da sua rede ou de um único servidor, o seu programa alterna entre dezenas, centenas ou até milhares de IPs diferentes de forma transparente.

### Por que a rotação de proxies é necessária? (Principalmente no Web Scraping)
Quando você está desenvolvendo robôs de raspagem de dados (como os que você está estudando com Scrapy), você esbarra em barreiras de segurança dos sites:

1. Bloqueio por IP (Rate Limiting): Se o seu robô acessar uma página 50 vezes em poucos segundos, o servidor do site percebe que o tráfego não é humano e bloqueia o seu endereço IP.

2. CAPTCHAs: Sites como Cloudflare começam a exigir a resolução de quebra-cabeças visuais para liberar o acesso quando detectam muitas requisições vindas do mesmo lugar.

3. Geolocalização e Preços Dinâmicos: Alguns sites mudam o conteúdo ou bloqueiam o acesso dependendo do país ou região de onde vem a requisição.

Com a proxy rotation, cada requisição (ou cada bloco de requisições) finge vir de um usuário diferente, em uma cidade ou país diferente, fazendo com que o seu robô passe despercebido pelos sistemas anti-bot.

### Como funciona na prática?
1. A Pool de Proxies (Piscina de IPs): Você contrata um serviço de proxies (ou monta a sua própria infraestrutura) que te dá acesso a uma lista gigante de IPs limpos e válidos.

2. O Intermediário: No seu código (no Scrapy, por exemplo, usando os Middlewares que conversamos antes), você configura um endereço de proxy "mestre" ou uma lista.

3. **A Troca Automática:**

* A cada página que o seu robô baixa, o serviço de proxy troca o IP de saída.

* Se o IP A for banido pelo site, a próxima requisição usa o IP B, mantendo o seu fluxo de raspagem funcionando sem interrupções.

### Tipos mais comuns de Proxies usados em rotação:
* Proxies de Datacenter: São IPs vindos de servidores em nuvem (como AWS, DigitalOcean). São rápidos e baratos, mas mais fáceis de serem detectados e bloqueados por sites modernos.

* Proxies Residenciais: São IPs reais de pessoas comuns conectados em operadoras de internet residencial (Claro, Vivo, Comcast). São extremamente difíceis de bloquear porque parecem usuários reais navegando da própria casa.