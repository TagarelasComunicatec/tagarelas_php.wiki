# Bem vindo a wiki Tagarelas

Passos necessários para iniciar o trabalho:.

1. Clone o diretório tagarelas_php no branch mais atual.
2. Instale o software [composer](https://getcomposer.org).
3. Instale o PHP
4. Reconstrua a base de banco de dados através da tela de linha de comando no diretório do projeto: 
Importante: O seu sistema de banco de dados Postgres Server já deve estar instalado e verifique a senha do config para que não haja erro de execução. 


Windows:

    php bin/console doctrine:schema:update --force

Linux ou Mac:

    sudo php bin/console doctrine:schema:update --force

