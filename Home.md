Esta wiki tem por objetivo esclarecer o uso do plUgin Dyanmic Security do MQTT.

Por padrão o mqtt utiliza um arquivo de configuração de usuários que é prático e fácil de se utilizar, mas que não traz muitas possibilidades de configuração de elementos de segurança que possibilitem o uso de vários usuários de forma segura e que permita a habilitação e exclusão de tópicos de acordo com permissões.

Essa página objetiva apresentar um plugin Dyanmic Security do mosquitto que traz possibilidades de configuração de segurança poderosas do que o padrão do servidor mosquitto.

* O protocolo MQTT funciona utilizando tópicos onde se pode publicar mensagens e se inscrever para receber mensagens. Por padrão todos os usuários do do mosquitto podem publicar e se inscrever em quaisquer tópicos. Isso ocasiona uma enorme facilidade na utilização do protocolo, mas como é comum quando se tem tanta facilidade isso ocasiona também brechas de segurança que podem ser exploradas para roubar dados e fazer uso indevido dos sistemas construídos utilizando o mqtt com base.

* O plugin Dynamic Security oferece mais segurança na medida que fornece uma maneira mais de permitir e negar acesso aos aos tópicos. Para fazer isso o plugin possui 3 estruturas: cliente, grupo e papel.


