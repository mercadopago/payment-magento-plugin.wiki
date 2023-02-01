## Cron
<details>
<summary>
<i>Eu preciso excecutar o cron?</i>
</summary>

Não, mas o cron irá realizar ações importantes, como:
Conciliar status cuja a entrega via http não ocorreu com sucesso.
Cancelar pedidos via Checkout Pro que tenha expirado.

</details>

<details>
<summary>
<i>Como configurar o Cron?</i>
</summary>

Na pasta root do projeto rode:
```ssh
bin/magento cron:install
```
**Ou criar um cron exclusivo** para o Mercado Pago
```ssh
crontab -e
*/15 * * * * /usr/bin/php /var/www/html/bin/magento cron:run --group mercadopago_paymentmagento
```

</details>

## Status

<details>
<summary>
<i>Quais os status de Pedido?</i>
</summary>

Por favor, consulte [esse artigo](https://github.com/mercadopago/payment-magento-plugin/wiki/03-Gest%C3%A3o-de-Status-%5Bpt%5D-%F0%9F%87%A7%F0%9F%87%B7).

</details>


<details>
<summary>
<i>Eu posso personalizar o status?</i>
</summary>

Sim, você pode personalizar o status definido como padrão para o state que deseja.

</details>


<details>
<summary>
<i>Como personalizar o status?</i>
</summary>

Acesse a sessão de situação de pedidos:

![image](https://user-images.githubusercontent.com/1786389/206523654-0af53125-7713-4bf4-b200-f22073b583c5.png)

Clique em Criar um Novo:

![image](https://user-images.githubusercontent.com/1786389/206523753-3aaf3773-92bf-4cef-ac22-f214a8850f1d.png)

Defina os novos valores e clique em salvar:

![image](https://user-images.githubusercontent.com/1786389/206523973-38e66109-d085-4df6-992f-715e10b90859.png)

Clique em atribuir status:

![image](https://user-images.githubusercontent.com/1786389/206524422-76b51c96-5701-4cba-aa1d-96216cc8645e.png)

Relacione esse novo status e defina como padrão:

![image](https://user-images.githubusercontent.com/1786389/206524249-122955a6-eac5-4136-9aba-3da3b873e140.png)

</details>