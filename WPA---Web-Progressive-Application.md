# Introdução

WPA permite que ao entrar a primeira vez em um browser, o usuário possa criar um link em seu Smartphone ou Tablet. Essa API é progressiva, responsava, independente de conectividade, App-like, está sempre atualizada, segura (só funciona com HTTPS), instalável e linkável. [( Maiores detalhes clique aqui)](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#0)

**[Passos para instalar o WPA no Google Chrome](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#1)**

# Arquitetura do shell de sua aplicação

## O que é um app shell?

Um app shell é o mínimo de páginas HTML, CSS e Javascript necessárias para alimentar uma interface WPA e é um dos componentes que garante um bom desempenho e uma aplicação confiável. Sua primeira carga ocorre de forma extremamente rápida e imediatamente é armazenada em cache. Isto significa que os arquivos são carregados uma vez pela rede e depois salvos no dispositivo local. A cada momento subsequente que o usuário abre o aplicativo, os arquivos shell são carregados a partir do cache do dispositivo local, o que resulta sempre em uma inicialização rápida.

A arquitetura do shell separa a infra-estrutura básica do aplicativo e a interface do usuário dos dados. Toda a UI e a infraestrutura são armazenadas em cache local usando um [service work](https://developers.google.com/web/fundamentals/getting-started/primers/service-workers), de modo que nas cargas subsequentes, o aplicativo WPA 's precisa recuperar os dados necessários em vez de carregar tudo.

Um [service work](https://developers.google.com/web/fundamentals/getting-started/primers/service-workers) é um script que o navegador executa em segundo plano, separado de uma página da Web, abrindo a porta para recursos que não precisam de uma página ou interação do usuário

![imagem application shell](https://codelabs.developers.google.com/codelabs/your-first-pwapp/img/156b5e3cc8373d55.png)




 

