## Cliente
O cliente é a representação das entidades que farão uso do protocolo. Esses podem ser executados de um programa rodando em python, de um firmware sendo executado em um microcontrolador de uma linha de código sendo executada em um terminal.

imagem mostrando um comando do terminal para publicar uma mensagem.

Na estrutura do cliente existem:

* **nome**: Um nome de cliente
* **senha**: senha para o cliente publicar ou se inscrever em um tópico
* **id**: id de cliente** (opcional)
* **gurpos**: grupos aos quais o cliente faz parte
* **papeis**: papeis aos quais o cliente está vinculado
* **nome amigável**
* **descrição do usuário**
* **habilitado**: os clientes podem ser desabilitados

O comando para criar um novo cliente no terminal do linux é o:

`mosquitto_ctrl -u admin-user dynsec createClient teste`

## Grupo

As propriedades do grupo são:

*  **nome**: Nome do grupo
*  **papeis**: Quais papeis estão associados a esse grupo
*  **nome amigável**: opcional
*  **descrição**: opcional

## Papeis

* **Nome**: Nome do papel
* **ACL**: Lista de controle de acesso
* **nome amigável**:
* **descrição**: