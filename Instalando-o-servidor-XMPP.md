Esse documento foi inspirado na documentação do Openfire contida no endereço[Openfire documentation](http://download.igniterealtime.org/openfire/docs/latest/documentation/install-guide.html).

# Como instalar Openfire Server

_Openfire é um poderoso servidor de chat e instant messaging(IM) que implementa o protocolo XMPP. Para a completa lista de features e informações específicas do aplicativo visite o site do [Openfire](http://www.igniterealtime.org/projects/openfire/)._

## Antes de instalar:
_**No ambiente de trabalho do Tagarelas, instale antes o WAMP e o POSTGRES**_


### Instalação Windows:

Baixe o servidor Openfire na opção [download](http://www.igniterealtime.org/downloads/index.jsp). Recomendação: No sistema operacional Windows o Openfire sugere um serviço para rodá-lo. 

### Instalação no Linux e no Mac-OS/X: 
Veja as instruções na [Documentação Openfire](http://download.igniterealtime.org/openfire/docs/latest/documentation/install-guide.html)

Visão Geral

Para completar a instalação do Openfire, você necessita de cada um dos seguintes passos sejam executados:

* Banco de Dados
* Instalando o Servidor
* Console do Admininistrador

Estrutura do diretório Openfire:

        openfire/
                  |- readme.html
                  |- license.html
                  |- conf/
                  |- bin/
                  |- jre/
                  |- lib/
                  |- plugins/
                       |- admin/
                  |- resources/
                       |-database/
                       |-security/
                       |- documentation/


* O diretório **conf** contém os arquivos de configuração do openfire.
* O diretório **bin** contém os programas do servidor. Para cada distribuição há executáveis distintos.
* O diretório **jre** contém o runtime java.
* O diretório **lib** contém a biblioteca java necessárias para o servidor Openfire.
* O diretório **plugins** contém aplicativos do tipo plugin. Por default Openfire instala esses plug-ins através do administrador baseado em Web (http://localhost:9090) em seu computador.
* O diretório **resources/database** contém os arquivos da criação do banco de dados SQL para criar o banco de dados Openfire, assim como os scripts de atualização do banco
* O diretório **resources/security**  contém as chaves públicas e privadas do Openfire par suportar conexões SSL seguras.
* O diretório **documentation** contém toda a documentação do servidor.

## Banco de Dados
Openfire pode carregar seus dados em um banco de dados interno ou você pode usar um banco de dados externo, no nosso caso POSTGRESQL. Para proceder com a instalação do Openfire, o servidor de banco de dados deve estar pronto ( no nosso caso, o database **tagarelas**, no POSTGRESQL).

## Configurando o servidor
No endereço http://localhost:9090 o servidor Openfire, no primeiro acesso, realiza o setup inicial do sistema.

## Console do administrador
Após completar os passos anteriores, Openfire estará configurado e você pode usá-lo no console do administrador( http://localhost:9090) e configurá-lo conforme as especificações da rede social tagarelas.




