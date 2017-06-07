# Introdução

WPA permite que ao entrar a primeira vez em um browser, o usuário possa criar um link em seu Smartphone ou Tablet. Essa API é progressiva, responsava, independente de conectividade, App-like, está sempre atualizada, segura (só funciona com HTTPS), instalável e linkável. [( Maiores detalhes clique aqui)](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#0)

**[Passos para instalar o WPA no Google Chrome](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#1)**

# Arquitetura do shell de sua aplicação

## 1. O que é um app shell?

Uma aplicação shell é o mínimo de páginas HTML, CSS e Javascript necessárias para alimentar uma interface WPA e é um dos componentes que garante um bom desempenho e uma aplicação confiável. Sua primeira carga ocorre de forma extremamente rápida e imediatamente é armazenada em cache. Isto significa que os arquivos são carregados uma vez pela rede e depois salvos no dispositivo local. A cada momento subsequente que o usuário abre o aplicativo, os arquivos shell são carregados a partir do cache do dispositivo local, o que resulta sempre em uma inicialização rápida.

A arquitetura da aplicação shell separa a infra-estrutura básica do aplicativo e a interface do usuário dos dados. Toda a UI e a infraestrutura são armazenadas em cache local usando um [service work](https://developers.google.com/web/fundamentals/getting-started/primers/service-workers), de modo que nas cargas subsequentes, o aplicativo WPA 's precisa recuperar os dados necessários em vez de carregar tudo.

Um [service work](https://developers.google.com/web/fundamentals/getting-started/primers/service-workers) é um script que o navegador executa em segundo plano, separado de uma página da Web, abrindo a porta para recursos que não precisam de uma página ou interação do usuário

![imagem application shell](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/156b5e3cc8373d55.png)

Por outro lado o aplicação shell é similar a um pacote de códigos que você pode publicar para uma Application Store (e.g. Play Store do Android). Este é componente do core necessário para pegar sua aplicação fora da chamada web. Mas esta aplicação não contém dados.

## 2. Por que usar uma arquitetura WPA?

Usando uma estrutura WPA permite focar na velocidade, dando usa aplicação propriedades similares a aplicações nativas: carregando rapidamente e com atualizações regulares sem a necessidade de um aplicativo específico na Play Store.

## 3. Arquitetando uma Aplicação Shell(app shell)
_**[Fonte CodLabs do Google](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#2)**_

O primeiro passo é quebrar a arquitetura é explorar os componentes do core do app shell

Pergunte a si mesmo:

1. O que é necessário para ter uma tela imediatamente?
2. Que componentes UI (User Interface) são necessários para sua app shell?
3. Que recursos suportados serão necessários para sua app shell? (e.g. imagens, Javascript, estilos, etc).

[Imagem de um telefone celular com o primeiro aplicativo](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/166c3b4982e4a0ad.png)

## 4. Implementando um App Shell






 