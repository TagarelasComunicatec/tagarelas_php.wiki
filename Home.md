# Bem vindo a wiki Tagarelas

Antes de começar: Faça os cursos de Symfony2 que disponibilizamos nos links abaixo:

Passos necessários para iniciar o trabalho, caso conheça o Symfony2:

1. Clone o diretório tagarelas_php (preferencialmente no último branch).

2. Instale o software  [**Openfire**][1] e configure o administrador. 
            (Veja as instruções em [**Openfire/Install Guide**][2])

3. Instale o software [composer](https://getcomposer.org).

4. Instale o PHP, apache2 e o Postgres SQL em seu equipamento, seguindo as instruções do seu sistema operacional.
   ( Para instalar Postgres SQL no mac [**clique aqui**][3] ).

5. Reconstrua as librarias do Symfony e a base de banco de dados através da tela de linha de comando no diretório do projeto:
 
         a. **composer update**
        
         b. Atualize a base de dados do Openfire (*que já deverá estar instalado e sua base criada no Postgres*)

             Windows:
                    php bin/console doctrine:schema:update --force 
              
             Linux ou Mac:
                    sudo php bin/console doctrine:schema:update --force 


Passos necessários para iniciar o trabalho e não conhece o Symfony2:

1. Faça o treinamento que está no diretório treinamento do projeto.
2. Sigas os passos acima.

**Importante:** _No seu sistema de banco de dados Postgres Server, altere a senha do usuário **postgres** para **123456** para que não haja erro de execução._ 




[1]: https://www.igniterealtime.org/projects/openfire
[2]: http://download.igniterealtime.org/openfire/docs/latest/documentation/install-guide.html
[3]: https://solidfoundationwebdev.com/blog/posts/how-to-install-postgresql-using-brew-on-osx