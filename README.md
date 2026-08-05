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

### 1. CDP (Chrome Dev Tools Protocol) e WSS (WebSocket Secure)

No universo de Web Scraping avançado — especialmente quando usamos automação de navegadores modernos como o Playwright, Puppeteer ou bibliotecas de Stealth (como undetected-chromedriver) —, o CDP e o WSS são as engrenagens que permitem controlar um navegador por baixo dos panos.

* CDP (Chrome Dev Tools Protocol): É uma API nativa do Google Chrome (e navegadores baseados em Chromium) que permite aos desenvolvedores inspecionar, depurar e controlar programaticamente o navegador. É exatamente o que a aba Inspecionar do seu navegador usa, mas exposta para o código. Com o CDP, seu robô pode simular movimentos reais do mouse, alterar headers de rede em tempo de execução, injetar scripts, modificar a geolocalização e burlar propriedades que o JavaScript do site usa para checar se o navegador é automatizado.

* WSS (WebSocket Secure): É o protocolo de comunicação em tempo real criptografado (WebSocket sobre TLS/HTTPS). No contexto do CDP e de ferramentas de automação na nuvem (ou Browserless), o WSS é o canal seguro que o seu script Python usa para enviar comandos via CDP para um navegador remoto que está rodando em outro servidor. O seu código Python fala com o navegador na nuvem em tempo real através de uma conexão WSS.

### 2. O que é o EVOMI e como ele se encaixa nisso?

O Evomi (assim como concorrentes conhecidos como Bright Data, Oxylabs ou ScraperAPI) é um serviço profissional de infraestrutura de proxies e rotação de IPs — exatamente o conceito de Proxy Rotation que conversamos antes.

Em cursos avançados como esse do freeCodeCamp, chega um momento em que os sites de teste possuem proteções tão rígidas que um IP residencial comum ou um IP de datacenter gratuito é bloqueado instantaneamente. O Evomi resolve isso fornecendo uma enorme "piscina" (pool) de proxies limpos e residenciais.

No código do curso, você configura o Evomi para que cada requisição feita pelo Playwright/Scrapy passe obrigatoriamente pelos servidores deles, fazendo com que o site alvo veja milhões de acessos vindos de IPs reais espalhados pelo mundo, mascarando totalmente a identidade do robô.

### 3. Técnicas de Bloqueio de Robôs e Como Superá-las

Conforme os sites evoluem, as defesas contra Web Scraping se tornaram extremamente sofisticadas. As principais barreiras que você vai encontrar e as formas de combatê-las são:
### A. Rate Limiting (Bloqueio por volume de requisições)

* O que é: O site monitora quantos acessos um único IP faz por minuto. Se passar de um limite humanamente impossível (ex: 50 cliques em 1 segundo), o IP é banido temporariamente.

* Como sair: Usando Proxy Rotation (como o Evomi) combinada com delays aleatórios entre as requisições (time.sleep()) para simular o tempo de leitura de um ser humano.

### B. Fingerprinting (Impressão Digital do Navegador)

* O que é: Os sistemas anti-bot modernos (como Cloudflare, Akamai, Datadome) não olham apenas para o seu IP. Eles analisam centenas de variáveis do seu navegador: resolução da tela, fontes instaladas, placa de vídeo (via WebGL), suporte a áudio, versão exata do motor V8 do JavaScript, etc. Se você usa um script básico (requests ou um Selenium mal configurado), o navegador "grita" que é um robô.

* Como sair: Usando Headless Browsers avançados (como Playwright com patches de Stealth) ou ferramentas que mascaram o fingerprint para simular um navegador de usuário real de forma perfeita.

### C. Desafios de Captcha e Turnstile (Cloudflare)

* O que é: Aquelas telas de "Verifique se você é um humano" ou o desafio invisível da Cloudflare que roda no fundo da página analisando o movimento do seu mouse antes de liberar o conteúdo.

* Como sair:

    * Prevenção: Usando proxies residenciais de alta qualidade e navegadores com Stealth ativado para passar pela barreira sem disparar o Captcha.

    * Resolução automática: Integrando serviços de terceiros de desbUG de captcha (como 2Captcha, Anti-Captcha ou Capsolver) via API, que resolvem o quebra-cabeça para o seu robô em frações de segundo.

### D. Renderização via JavaScript (Single Page Applications)

* O que é: Sites construídos em React, Next.js ou Vue onde o HTML chega vazio para o servidor e o conteúdo é montado dinamicamente no navegador do usuário.

* Como sair: Abandonando scrapers puramente estáticos (requests + BeautifulSoup) e adotando ferramentas baseadas em navegador real (como Playwright ou Selenium) que executam o JavaScript por completo antes de raspar os dados.


### 1. Playwright vs. Puppeteer

Ambas são bibliotecas de automação de navegadores modernas (geralmente executando o Google Chrome/Chromium por trás), criadas para substituir o antigo Selenium, que é mais lento e pesado.

* Puppeteer: Foi criado pela equipe do Google Chrome. É excelente, mas historicamente focado 100% no ecossistema Chromium.

* Playwright: Criado pela Microsoft, é atualmente o padrão de ouro para Web Scraping avançado. Ele suporta múltiplos motores (Chromium, Firefox e WebKit/Safari), roda testes e raspagens em paralelo de forma nativa e é extremamente rápido.

### 2. O que são Proxies (Revisão e Aprofundamento)

Um proxy é um computador intermediário na internet. Quando o seu robô faz uma requisição para o Mercado Livre, em vez de o seu IP direto bater no servidor deles, o pedido vai para o servidor do proxy, que faz o acesso por você e te devolve a página.

* Sem proxy: O site vê que o IP 192.168.X.X (sua casa) abriu 500 páginas e te bloqueia.

* Com proxy: Cada requisição sai de um IP diferente do mundo, fingindo serem centenas de usuários distintos navegando.

3. Headless Browsers e Patches de Stealth

* Headless Browser: É um navegador que roda sem interface gráfica (sem janelas abrindo na sua tela). Ele roda 100% em segundo plano na memória RAM do computador ou do servidor, o que economiza muita energia e processamento.

* O Problema do Headless Padrão: Os sistemas anti-bot (como Cloudflare) conseguem identificar facilmente quando um navegador está rodando sem interface gráfica, injetando variáveis no JavaScript que denunciam o robô (ex: navigator.webdriver = true).

* Playwright com Patches de Stealth: O Stealth é um conjunto de modificações aplicadas ao navegador (como a biblioteca playwright-stealth) que altera o comportamento interno do Chromium para esconder qualquer indício de automação. Ele limpa as marcas de "robô", fingindo ser um navegador comum de usuário final.

### 4. Ferramentas que Mascaram o Fingerprint (Impressão Digital)

O Browser Fingerprinting é uma técnica avançada onde o site não olha apenas o seu IP, mas coleta dezenas de características do seu dispositivo para criar um "perfil único":

* Resolução da tela, quantidade de núcleos do processador, placa de vídeo (via WebGL), codecs de áudio suportados, fontes instaladas, etc.
    If um robô roda em um servidor Linux na nuvem (AWS), o fingerprint dele grita: "Sou um servidor, não um notebook Windows de um consumidor".

* Ferramentas de Mascaramento: Bibliotecas e navegadores anti-detect (como Fingerprint Suite ou extensões/patches embutidos no Playwright) falsificam essas propriedades de hardware no nível do navegador, fazendo com que o servidor do site acredite que você está acessando de um MacBook Pro em São Paulo, por exemplo.

### 5. A Arquitetura Completa: CDP, WSS, Evomi e Captchas

Você mencionou a cadeia tecnológica completa de um sistema profissional de scraping. Sim, em cenários ultra-rígidos, é exatamente isso que se usa. Veja como tudo se encaixa na prática:

* CDP (Chrome Dev Tools Protocol) e WSS (WebSocket Secure):

*       Se você rodar o navegador de forma local na sua máquina, o Playwright controla o Chrome diretamente.

*       Porém, se você escalar sua aplicação para rodar em servidores na nuvem (ou usar provedores de Browser-as-a-Service), o seu script Python precisa dar ordens para um navegador que está rodando em outro servidor. É aí que entra o CDP (para dar os comandos de navegação) trafegando de forma criptografada através de uma conexão WSS (WebSocket Secure).

* Infraestrutura de Proxies (Evomi / Bright Data):

*       Você configura o seu navegador headless (via Playwright) para passar todo o tráfego de rede através da pool de IPs residenciais do Evomi. Cada aba nova ou requisição troca de IP automaticamente.

* Técnicas de Delay Aleatório:

*       Mesmo com IP trocando e Stealth ativado, se o seu robô clicar em 5 links em exatos 0.2 segundos, o padrão robótico é evidente. Você programa pausas em formato de distribuição estatística (ex: time.sleep(random.uniform(2.5, 7.1))) para simular o tempo humano de leitura e clique.

* Resolução de Captchas de Terceiros:

*       Se, ainda assim, o sistema de segurança desafiar o seu robô com um Cloudflare Turnstile ou Captcha visual, o seu script intercepta a página, extrai a chave do desafio, envia via API para um serviço pago de resolução (como 2Captcha ou Capsolver), recebe a resposta resolvida em segundos, injeta na página e continua o fluxo automaticamente.

### Resumo para o seu projeto do Mercado Livre:

Para começar com o Mercado Livre, você não precisará implementar tudo isso no Dia

1. Comece usando o Playwright com delays humanos e uma lista básica de proxies do Evomi. Conforme o site começar a barrar (se barrar), você vai ativando as camadas de Stealth e mascaramento de fingerprint de forma gradual!


### 1. Quem faz a coleta do código do site?

* Nem o html.parser nem o lxml baixam nada da internet. Quem faz o trabalho de buscar o site na web é o requests, o Playwright ou o próprio motor do Scrapy. Eles trazem o código bruto (aquele textão de HTML).

### 2. O que o html.parser e o lxml fazem?

* Eles são interpretadores (parsers). O trabalho deles começa depois que o código HTML já foi baixado.

* Eles pegam aquele textão bruto e bagunçado de HTML e o transformam em uma árvore de objetos estruturada na memória, permitindo que o BeautifulSoup (ou outra ferramenta) consiga navegar pelas tags facilmente (ex: achar onde está a <div> do preço).

### Qual é a diferença entre eles?

* html.parser: É o analisador que já vem nativo do Python. Você não precisa instalar nada extra. Ele é bom, mas tende a ser um pouco mais lento e às vezes sofre com códigos HTML mal estruturados (o que é muito comum na internet).

* lxml: É uma biblioteca externa de terceiros (que você instala via pip install lxml). A grande vantagem dele é que ele é estremamente rápido (escrito em C por baixo dos panos) e muito mais tolerante a erros de HTML na página.


### 1. Rodar Localmente vs. Rodar na Nuvem (O Problema do seu Computador)

* Rodando Localmente: Como você bem lembrou, abrir instâncias de navegadores em segundo plano (mesmo que headless) consome muita Memória RAM e processamento. Se o seu computador não for robusto, rodar o robô de forma contínua (buscando promoções de hora em hora) vai deixar a sua máquina travada, além de consumir toda a sua internet residencial.

* Rodando na Nuvem: É o padrão da indústria. Servidores na nuvem (como AWS, DigitalOcean, Render ou servidores VPS baratos) aguentam o tranco, ficam ligados 24 horas por dia independentemente do seu computador estar ligado ou não, e têm conexões de internet de altíssima velocidade.

### 2. Se na nuvem o fingerprint grita "servidor", como resolver?

Aqui entra o grande segredo do Web Scraping avançado que você mencionou: as ferramentas de mascaramento de Fingerprint e os Patches de Stealth.

Quando você roda um navegador puro em um servidor Linux na nuvem, os sites detectam isso porque variáveis de hardware e sistema operacional ficam expostas. No entanto, ferramentas modernas mascaram isso completamente:

1. Spoofing de Hardware (Falsificação): Bibliotecas como o playwright-stealth ou extensões avançadas alteram o motor do navegador na nuvem para que ele minta para o site. Ele diz para o Mercado Livre: "Oi, eu sou um Google Chrome rodando em um Windows 11 com tela Full HD, placa de vídeo NVIDIA e arquitetura x86", mesmo estando hospedado em um servidor Linux na nuvem.

2. User-Agents e Headers Consistentes: O proxy residencial que você usa (como o Evomi) em conjunto com o Stealth faz com que a geolocalização do IP da nuvem bata perfeitamente com as características do navegador mascarado.

Ou seja: Sim, você pode (e deve) rodar na nuvem, desde que utilize os patches de Stealth corretos para blindar o seu navegador contra a detecção de servidores.

### 3. Resumo prático de como a sua arquitetura vai rodar:

* Onde roda: Em um servidor na nuvem leve (uma VPS barata ou serviço de container).

* O motor: Playwright configurado no modo Headless (rodando escondido na RAM da nuvem).

* A segurança de rede: As requisições passam pelo Evomi (trocando o IP para residencial a cada ciclo).

* A blindagem: O Playwright-Stealth ativado para maquiar o ambiente da nuvem e fingir que é um computador comum de um usuário.

* O destino: O dado limpo é capturado, validado pelo seu sistema (checando no MongoDB se já foi enviado) e despachado automaticamente para os seus grupos do WhatsApp e Telegram!