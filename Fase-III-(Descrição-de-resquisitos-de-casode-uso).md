Nome: Realizar Pedido

Atores Principais: Cliente, Franquia, Atendente, Gerente

Objetivo: Retratar as ações do atendimento do pedido, desde a escolha dos itens até a entrega, incluindo a localização da franquia mais próxima do cliente. Além disso, abrange as operações da fábrica de pizzas.

Pré-condições:
- O Sistema está instalado e configurado em cada franquia da Pizzaria.
- O cliente está com o aplicativo instalado em seu celular.
Fluxo Principal:
1. O cliente abre o aplicativo.
2. O sistema apresenta na tela a opção de fazer um pedido para o cliente.
3. O cliente clica na opção fazer pedido e monta seu pedido, escolhendo os itens desejados.
4. O sistema pede o endereço do local de entrega do pedido.
5. O cliente fornece os dados do endereço de entrega.
6. O sistema pede para o cliente confirmar os dados do pedido.
7. O cliente confirma o pedido.
8. O sistema procura a franquia mais próxima com base na localização fornecida pelo cliente.
9. O sistema envia o pedido para a franquia selecionada.
10. A franquia recebe o pedido e inicia o processo de preparo.
11. A franquia envia o pedido preparado ao cliente.

Fluxo de Exceção:
  -Todas as franquias fechadas:
    - Cliente: abre o aplicativo.
    - Sistema: Exibe um aviso informando que o serviço está indisponivel no momento. 

**Notas Adicionais:**
- O sistema deve ser capaz de gerenciar o horário de funcionamento de cada franquia.
- Caso o cliente escolha uma franquia que não esteja disponível no momento, o sistema deve sugerir automaticamente a franquia mais próxima aberta.
- O atendente e o gerente têm acesso ao sistema para monitorar e gerenciar os pedidos em tempo real.
- A comunicação entre o cliente e a franquia, bem como a atualização do status do pedido, deve ser registrada no sistema para referência futura.
