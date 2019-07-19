# Comunicação

Gomez é um bot que realiza ponte entre as interfaces client do Telegram, a API do telegram e uma API pessoal  para armazenamento de dados.

Todas as requisições partem das interfaces do Telegram, como o Telegram Web ou o aplicativo mobile. Através da API do telegram o Bot tem acesso aos dados das transações de mensagens enviadas, podendo desta forma realizar a manipulação dos mesmos. Quando necessário o bot solicita requisições à API Lisa para armazenamento ou leitura de informações gravadas.

O diagrama a seguir ilustra a interação e comunicação entre aplicações:

![](https://i.imgur.com/Zt1QiaU.png)


# Aprendizado

O bot utiliza frameworks de aprendizado para relacionar mensagens à possíveis respostas. Todas as mensagens enviadas no chat estão alimentando um banco de dados de mensagens na [Lisa](https://github.com/brunolcarli/Lisa/tree/threepio_chatbot).

Para que o bot não responda a cada mensagem no chat (o que causaria spam) um algoritmo, a princípio medíocre, valida aleatoriamente uma máquina de "jackpot". Se todas as variáveis sorteadas forem verdadeiras ele lança uma resposta no chat, baseado em todas as mensagens que ele ja recebeu até o presente momento.
