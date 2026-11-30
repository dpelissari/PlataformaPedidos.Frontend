# PlataformaPedidos.Frontend

Front-end em Angular 22 da [PlataformaPedidos](https://github.com/dpelissari/PlataformaPedidos.Backend). Consome a API em `http://localhost:5081`.

> Consulte o [repositório do back-end](https://github.com/dpelissari/PlataformaPedidos.Backend) para instruções de como subir toda a aplicação de uma vez.

## Telas e fluxos

* **Lista de pedidos:** exibe os pedidos com status em português. Enquanto houver algum pedido aguardando pagamento, a tela consulta a API a cada 2 segundos para atualizar o status.
* **Detalhe do pedido:** mostra os dados do pedido, mantém a consulta a cada 2 segundos enquanto o pagamento não é concluído e disponibiliza os comandos permitidos pelo status atual.
* **Novo pedido:** busca o endereço ao preencher um CEP com 8 dígitos, permite adicionar e remover itens dinamicamente e calcula o total em tempo real.
* **Pagamento com cartão:** o número do cartão vai direto para o Mercado Pago; a tela recebe o token e envia para a API. As credenciais de teste ficam configuradas no back-end em `mercadopago.local.json`. Depois da cobrança, o back-end envia um e-mail para o endereço informado com o cartão. A caixa local é o Mailpit, descrito no README do back-end.

As ações de **pedir pagamento** e **cancelar** são exibidas conforme o estado do pedido. Ao cancelar, o usuário informa o motivo.

## Como rodar isoladamente

Com a API já em execução em `http://localhost:5081`:

```powershell
npm install
npm start
```

A aplicação roda em `http://localhost:4200`. A API já está configurada com CORS para essa origem.