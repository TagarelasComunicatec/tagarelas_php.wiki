# Introdução

(Fonte : [https://codelabs.developers.google.com/codelabs/your-first-pwapp](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#0))


[WPA](https://developers.google.com/web/progressive-web-apps) permite que ao entrar a primeira vez em um browser, o usuário possa criar um link em seu Smartphone ou Tablet. Essa API é progressiva, responsava, independente de conectividade, App-like, está sempre atualizada, segura (só funciona com HTTPS), instalável e linkável [(para maiores detalhes clique aqui)](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#0). 

## Veja também: **[Passos para instalar o WPA no Google Chrome](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#1)**

# Arquitetura do application shell

## 1. O que é um app shell?

Uma aplicação shell é o mínimo de páginas HTML, CSS e Javascript necessárias para alimentar uma interface WPA e é um dos componentes que garante um bom desempenho e uma aplicação confiável. Sua primeira carga ocorre de forma extremamente rápida e imediatamente é armazenada em cache. Isto significa que os arquivos são carregados uma vez pela rede e depois salvos no dispositivo local. A cada momento subsequente que o usuário abre o aplicativo, os arquivos shell são carregados a partir do cache do dispositivo local, o que resulta sempre em uma inicialização rápida.

A arquitetura da aplicação shell separa a infra-estrutura básica do aplicativo e a interface do usuário dos dados. Toda a UI e a infraestrutura são armazenadas em cache local usando um [service work](https://developers.google.com/web/fundamentals/getting-started/primers/service-workers), de modo que nas cargas subsequentes, o aplicativo WPA 's precisa recuperar os dados necessários em vez de carregar tudo.

Um [service work](https://developers.google.com/web/fundamentals/getting-started/primers/service-workers) é um script que o navegador executa em segundo plano, separado de uma página da Web, abrindo a porta para recursos que não precisam de uma página ou interação do usuário

![imagem application shell](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/156b5e3cc8373d55.png)

Por outro lado o aplicação shell é similar a um pacote de códigos que você pode publicar para uma Application Store (e.g. Play Store do Android). Este é componente do core necessário para pegar sua aplicação fora da chamada web. Mas esta aplicação não contém dados.

## 2. Por que usar uma arquitetura WPA?

Um aplicativo WPA permite focar na velocidade de desenvolvimento, dando a aplicação propriedades similares a aplicações nativas: carregando rapidamente e com atualizações regulares sem a necessidade de um aplicativo específico na Play Store.

## 3. Arquitetando uma Aplicação Shell(app shell)
_** Códigos Fonte encontram-se no [CodLabs do Google](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#2) **_

O primeiro passo é quebrar a arquitetura é explorar os componentes do core do app shell

Pergunte a si mesmo:

1. O que é necessário para ter uma tela imediatamente?
2. Que componentes UI (User Interface) são necessários para sua app shell?
3. Que recursos suportados serão necessários para sua app shell? (e.g. imagens, Javascript, estilos, etc).

![Imagem de um telefone celular com o primeiro aplicativo](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/166c3b4982e4a0ad.png)

## 4. Implementando um App Shell

Existem várias maneiras de começar um projeto, e geralmente o Google recomenda o [Web Starter Kit](https://developers.google.com/web/tools/starter-kit/). Mas nesse caso, para manter o projeto o mais simples possível e concentrar nos WPA, existem recursos disponíveis de maior facilidade.

### Criando o HTML para um App Shell

**Componentes necessários para criar um exemplo de aplicação simples:**

1. Header com um titulo e botões add/refresh.
2. Container para rotinas estrangeiras.
3. Uma template.
4. Caixa de diálogo para adicionar novas cidades.
5. Uma imagem  indicador de Loading.

Crie uma página índex.html com o seguinte código [( Arquivos Fontes)](https://github.com/googlecodelabs/your-first-pwapp/archive/master.zip):

    <!DOCTYPE html>
    <html>
    <head>
      <meta charset="utf-8">
      <meta http-equiv="X-UA-Compatible" content="IE=edge">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Weather PWA</title>
      <link rel="stylesheet" type="text/css" href="styles/inline.css">
    </head>
    <body>
      <header class="header">
          <h1 class="header__title">Weather PWA</h1>
          <button id="butRefresh" class="headerButton"></button>
          <button id="butAdd" class="headerButton"></button>
      </header>

      <main class="main">
        <div class="card cardTemplate weather-forecast" hidden>
        </div>
      </main>

      <div class="dialog-container">
  
      </div>

      <div class="loader">
         <svg viewBox="0 0 32 32" width="32" height="32">
           <circle id="spinner" cx="16" cy="16" r="14" fill="none"></circle>
        </svg>
      </div>

      <!-- Insert link to app.js here -->
    </body>
    </html>

### JavaScript para esse código

Para trabalhar é preciso incluir o código app em javascript (scripts/app.js). Nele estão:

1. um objeto app que contém algumas das chaves necessárias para a aplicação.
2. Events Listeners para todos os botões dentro do <header> (add/refresh) e o botão de adicionar cidades (add/cancel).
3. um método para adicionar vou atualizar cartões do tempo (Forecast Cards).
4. Um método para obter os dados mais recentes de precisão do tempo da base de dados pública de previsão do tempo (app.Forecast).
5. Um método para interagir os cartões correntes e chamar app.getForecast para obter os dados mais recentes de previsão do tempo (app.updateForecasts).
6. Alguns dados fake (initialWeatherForecas) para testes.

## 5. Colocando tudo junto e preparar o teste

1. Para ver como os dados de previsão de tempo é renderizados, descimente as seguintes linhas no final de seu arquivo índex.html:

    **script src="scripts/app.js" async** 

2. Após isso descomente a seguinte linha no final do arquivo _**app.js**_  
    
    **app.updateForecastCard(initialWeatherForecast);**

Recarrege sua aplicação. O resultado deve ser facilmente formatado com os dados fakes.

![Imagem da aplicação de previsão do tempo](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/166c3b4982e4a0ad.png).

## 6. Usar o service workers para cachear a App Shell.

WPA precisa ser rápido, e instalável, que significa que a aplicação poderá trabalhar online, offline, e dentro de intermitências, conexões lentas (e.g. [Facebook](www.facebook.com)). Para melhorar isso, necessitamos cachear a app shell usando service worker.

Para se familiar com service worker, existe uma compreensão básica lendo [Introdução de Services Workers](https://developers.google.com/web/fundamentals/primers/service-worker/) sobre como ele pode ser feito, como funciona seu ciclo de vida e mais. Uma vez completado esse código teste, certifique-se do seu funcionamento através do [Debugging do Service Workers](http://goo.gl/jhXCBy), para um mergulho maior dentro do trabalho com Service Workers.

Os recursos fornecidos pelos Service Workers devem ser convidados como uma PA, e adicionados somente _**se suportados pelo navegador**_. E.g., com os Service Workers, você pode armazenar em cache o shell e os dados para seu aplicativo, de modo que esteja disponível mesmo quando a rede não estiver. Quando os Service Workers não são suportados, o código off-line não é chamado, e o usuário obtém uma visão comum do aplicativo. Usar a detecção de recursos para fornecer aprimoramento progressivo tem pouca sobrecarga e não vai quebrar em navegadores mais antigos que não suportam esse recurso.


_**Lembre-se: **a funcionalidade do Service Workers só está disponível nas páginas acessadas via HTTPS (http:localhost) e equivalentes também funcionarão, para facilitar testes). Para saber mais sobre o funcionamento desta restrição, confira [Preferências de segurança de Services Workers](http://www.chromium.org/Home/chromium-security/prefer-secure-origins-for-powerful-new-features)._

### Restrar o Service Worker se ele está disponível

O primeiro passo para fazer uma aplicação trabalhar off-line  é registrar o Service Worker, um script que necessita de uma nacionalidade em backgound sem a necessite de abrir uma página web ou interação do usuário.

São dois passos simples:

1. Avisar o browser para registrar o arquivo JavaScript com um Service Worker.
2. Criar um arquivo Javascript contendo o Service Worker.

Para checar se o browser suporta Service Workers, e se le tem, registre o Service Worker. Adiciona o seguinte código no arquivo app.js ( **após o comentário TODO add server worker code here **)

    if ('serviceWorker' in navigator) {
       navigator.serviceWorker
             .register('./service-worker.js')
             .then(function() { console.log('Service Worker Registered'); });
    }

Para carregar as páginas dentro do serviço offline, adicione as linhas no arquivo service-worker.js

    var cacheName = 'weatherPWA-step-6-1';
    var filesToCache = [];

    self.addEventListener('install', function(e) {
       console.log('[ServiceWorker] Install');
        e.waitUntil(
             caches.open(cacheName).then(function(cache) {
                console.log('[ServiceWorker] Caching app shell');
             return cache.addAll(filesToCache);
        })
       );
    });

Abaixo você pode usar Dev Tools para compreender e debugar Service Workers. Antes de recarregar sua página abra **Dev Tools**, selecione **Service Workers** dentro de **Application**. Você deverá ver o seguinte conteúdo:

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/ed4633f91ec1389f.png)

Você verá uma página em branco como acima, Isto significa que a página corrente não possui nenhum Service Workers registrado. 

Recarregue sua página. O Service Workers deve parecer como abaixo:

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/bf15c2f18d7f945c.png)

Adicione um **activate** event listener seguindo o evento **install** dentro do seu arquivo s_**ervice-worker,js**_:

    self.addEventListener('activate', function(e) {
         console.log('[ServiceWorker] Activate');
    });

O evento activate deverá alterar o conteúdo da pagina dev tools:

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/1f454b6807700695.png)

Atenção, em virtude de estar realizando testes é possível que você tenha no seu dev tools o seguinte erro:

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/b1728ef310c444f5.png)

Agora expanda o **activate** event listener para incluir alguma lógica para alterar o cache. Altere o seu código com as linhas seguintes:

    self.addEventListener('activate', function(e) {
         console.log('[ServiceWorker] Activate');
         e.waitUntil(
            caches.keys().then(function(keyList) {
                return Promise.all(keyList.map(function(key) {
                    if (key !== cacheName) {
                        console.log('[ServiceWorker] Removing old cache', key);
                        return caches.delete(key);
                    }
                }));
            })
        );
        return self.clients.claim();
    }); 

Finalmente, (Ufaaa....) altere a lista de arquivos necessários para a app shell. Dentro deste array você precisa incluir todos os arquivos que sua aplicação necessita, incluindo imagens, JavaScript, CSS's, etc. No topo de seu arquivo **service-worker.js**, altere _var filesToCache = []_ para o código:

    var filesToCache = [
        '/',
        '/index.html',
        '/scripts/app.js',
        '/styles/inline.css',
        '/images/clear.png',
        '/images/cloudy-scattered-showers.png',
        '/images/cloudy.png',
        '/images/fog.png',
        '/images/ic_add_white_24px.svg',
        '/images/ic_refresh_white_24px.svg',
        '/images/partly-cloudy.png',
        '/images/rain.png',
        '/images/scattered-showers.png',
        '/images/sleet.png',
        '/images/snow.png',
        '/images/thunderstorm.png',
        '/images/wind.png'
    ];

### Carregar o App Shell do cache.

Service Workers fornece a capacidade de interceptar pedidos feitos a partir da nossa WPA e identifica-los no serviço técnico. Isso significa que podemos determinar como queremos lidar com o pedido e potencialmente servir a essa própria resposta em cache.

Por exemplo:

De:
    self.addEventListener('fetch', function(event) {
        // Do something interesting with the fetch here
    });

Para:

    self.addEventListener('fetch', function(e) {
        console.log('[ServiceWorker] Fetch', e.request.url);
        e.respondWith(
           caches.match(e.request).then(function(response) {
           return response || fetch(e.request);
        })
      );
    });


### Teste novamente

Recarregue o Cache Storage dentro do panel Application de Dev Tools. Expand a seção e a página abaixo deverá ser vista. 

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/ab9c361527825fac.png)

Em seguida retorne para o Service Worker de Dev Tools e habilite o checkbox _**Offline**. Depois o habilite novamente. você deverá ver um aviso amarelo dentro do panel **Network**. Isto indica que você está offline.

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/7656372ff6c6a0f7.png)

Se você carregar a página.... Ela funciona!!! 

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/8a959b48e233bc93.png)

## 7. Suporte para uma  integração nativa.

Digitar URL's muito grandes no teclado mobile pode ser complicado. Com o recurso _**"Adicionar à tela inicial"**_, os usuários podem optar por adicionar um link de atalho nos seus dispositivos, assim como eles instalariam um aplicativo nativo de uma loja, com muito menos trabalho.

### WPA instala banners e adiciona um home screen para o Chrome no Android

Os banners de instalação de aplicativos na Web permitem que seus usuários adicionem rapidamente seu aplicativo da Web na tela de aplicativos do Android, facilitando o acesso e o fechamento do seu aplicativo. Adicionar banners de instalação de aplicativos é fácil e o Chrome lida com a maior parte do trabalho, facilitando o processo de distribuição. Para isso é preciso incluir um arquivo _**manifest**_ (manifest.json) no seu diretório raiz do seu site, com os detalhes sobre o aplicativo.

O _Android Chrome_ usa, então, um conjunto de critérios, incluindo o uso de um service worker, status de SSL e heurísticas de frequencia de vistas para determinar quando mostrar o banner. Alem disso, um usuário pode adiciona-lo manualmente através do botão de menu "Adicionar à tela inicial" no _Android Chrome_.

### Declarando um manifesto.json

O manifesto de WPA é um arquivo json simples que permite que o desenvolvedor, controle como sua aplicação será carregada para o usuário dentro das áreas que eles pode esperar ver a apps ( por exemplo a tela inicial do Mobile), diretamente de forma que o usuário possa carregá-lo a qualquer momento.

No arquivo manifest.json você pode:

* Ter presença na tela inicial do Android.
* Executar em tela cheia do Android sem uma barra de endereço.
* Controlar a orienta;ção da tela para uma melhor visualização
* Definir uma "splash screen"

Crie um arquivo manifest.json na sua tela de trabalho (no caso de nosso laboratório  na página onde se localiza índex.html)

    {
      "name": "Weather",
      "short_name": "Weather",
      "icons": [{
         "src": "images/icons/icon-128x128.png",
         "sizes": "128x128",
         "type": "image/png"
       }, {
          "src": "images/icons/icon-144x144.png",
          "sizes": "144x144",
          "type": "image/png"
       }, {
          "src": "images/icons/icon-152x152.png",
          "sizes": "152x152",
          "type": "image/png"
        }, {
          "src": "images/icons/icon-192x192.png",
          "sizes": "192x192",
          "type": "image/png"
        }, {
          "src": "images/icons/icon-256x256.png",
          "sizes": "256x256",
          "type": "image/png"
        }],
      "start_url": "/index.html",
      "display": "standalone",
      "background_color": "#3E4EB8",
      "theme_color": "#2F3BA2"
    }

o arquivo **manifest.json** suporta uma série de ícones, destinados a diferentes tamanhos de tela. No momento da escrita, o Chrome e o Opera Mobil, **os únicos navegadores** que suportam esse arquivo, **não usarão nada menor que _192px_**.

Uma maneira fácil de rastrear como o aplicativo é executado é adicionar uma sequencia de consulta ao parâmetro start_url e, em seguida, usar um conjunto de análise para rastrear a cadeira de consulta. Se você usar esse método, lembrete-se de atualizar  a lista de arquivos armazenados em cache pelo **app shell** para garantir que o arquivo com a sequencia de consulta esteja em cache.

Par ser reconhecido pelo browser, insira dentro das tags <HEAD></HEAD> do arquivo index.html, a referência do arquivo **manifest.json**:

    <link rel="manifest" href="/manifest.json">

### Melhores Práticas

* Como utilizamos o [Symfony Framework](http://symfony.com), insira no seu arquivo template _**base.html.twig**_, pois ele ser inserido em todas as páginas de seu projeto. Dessa forma, o arquivo _**manifest.json**_ poderá permitir que o usuário possa instalar o app shell a partir de qualquer página.

* No arquivo _**manifest.json**_ _o short_name_ será o nome que constará junto com ícone q na home screen do Android.

* Deve se definir o conjunto de ícones para diferentes telas de Mobiles. O Chrome tentará usar o ícone mais próximo de 48dp, por exemplo 96px em um dispositivo 2x ou 144px para um disposito 3x.

* Lembre-se de incluir um ícone com um tamanho sensível para uma tela inicial e não esqueça de definir o _**background_color**_.

Para maiores informações leia: [Using app install banners](https://developers.google.com/web/fundamentals/engage-and-retain/simplified-app-installs/)

### Adições para elementos da Homescreen no Safari no IOS-X.

Em seu arquivo _**index.html**_ insira as linhas abaixo do final do seu elemento <head>:

      <!-- Add to home screen for Safari on iOS -->
      <meta name="apple-mobile-web-app-capable" content="yes">
      <meta name="apple-mobile-web-app-status-bar-style" content="black">
      <meta name="apple-mobile-web-app-title" content="Weather PWA">
      <link rel="apple-touch-icon" href="images/icons/icon-152x152.png>

### Criando aplicativo para o Windows Mobile.

Da mesma forma que incluímos os parâmetros para o IOS, abaixo inclua os itens abaixo para mobiles com sistema operacional Windows

    <meta name="msapplication-TileImage" content="images/icons/icon-144x144.png">
    <meta name="msapplication-TileColor" content="#2F3BA2">

### Testando seu aplicativo

No _**DevTools**_ abra o painel** Manifest** dentro do painel **Application**. Se você adicional as informações do manifesto corretamente, você poderá ver isso analisado e exibido em um formato amigável para esse painel.

Você também pode testar o recurso **Adicionar** a tela inicial desse painel. Clique no botão _**Adicionar a Homescreen**_. Você poderá ver uma mensagem _**"adicionar esse site ao seu shell"**_ abaixo da barra de UL, como na tela abaixo:

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/cbfdd0302b611ab0.png) 

Este é o equivalente de desktop do complemento do dispositivo mobile à tela inicial. A partir teste do acionamento do ícone da aérea de trabalho, você pode ter certeza que os usuários podem adicionar seu aplicativo aos seus dispositivos.

A segunda maneira de testar é via _**Web Server**_ para o Chrome. Com essa abordagem, você carrega seu servidor de desenvolvimento local (em sua área de trabalho ou laptop) a outros computadores e. em seguida, você acessa seu WPA a partir de um dispositivo móvel de trabalho.

**_Importante:_ A abertura de uma porta para acesso remoto é útil para testar esta etapa. mas pode ser bloqueada pelas regras de seu firewall interno ou administrador de rede de seu computador. Portanto, por motivos de segurança, quando você concluir o teste, desative  opção _Acessível na rede local _e reinicie o servidor WPA dentro do seu Chrome.**

Dentro da tela de administração do plugin WP Server, selecione **_Acessible on local network_**:

![](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/81347b12f83e4291.png)

Reinicie o seu servidor WPA, quando fizer isso, poderá ver uma URL que permite que o aplicativo seja acessado dentro de sua rede interna.

Para o Safari e Internet Explore for Mobile, você pode adicionar a homescreen e verificar o que aparece na tela de splash de seu aplicativo.

## 8. Deploy para um servidor seguro.

O último passo e executar um deploy de sua aplicação para um servidor HTTPS. Se você não possui um, uma abordagem mais fácil e simples de usar é hospedar o conteúdo estático no Firebase, é muito simples de usar, serve em conteúdo em HTTPS e é suportado por um CDN global.

Veja também: [Page Speed Insight Rules](https://developers.google.com/speed/docs/insights/rules)

**_Importante_**: Esta etapa exige que você tenha o _**Node.js**_ e _**NPM**_ instalado em seu sistema no Servidor. Se não estiver, você pode usar outro provedor de hospedagem que suporte o HTTPS. Utilizamos o Firebase porque redireciona automaticamente usuários de HTTP para HTTPS. Se você usa um provedor diferente, certifique-se que eles sempre são redirecionador para o HTTPS.


### Deploy no Firebase

Se você é um novato no Firebase, você necessitará criar uma conta e instalar algumas ferramentas primeiro:

1. crie uma conta [Firebase](https://firebase.google.com/console/)
2. Instale o Firebase tools via nom

    npm install -g firebase-tools

Uma vez que a conta foi criada e você assinou, você está pronto para o _**Deploy**_

1. crie um novo aplicativo em [Firebase Account](https://firebase.google.com/console/)
2. Verifique sua conta no Firebase
3. Inicialize sua aplicação e informe o diretório (Web, no caso do Symfony) do seu servidor: _**Firebase init_**.
4, Finalmente execute o Deploy de sua aplicação para o Firebase **_Firebase Deploy_**
5. Está pronto, sua aplicação estará armazenada no domínio:

    https://YOUR-FIREBASE-APP.firebaseapp.com

Maiores detalhes em: [ Firebase Hosting Guide](https://firebase.google.com/docs/hosting/)
