A configuração do nosso meio de pagamento em sua loja deverá ser feita em:

Lojas > Configurações > Configuração:

![Captura de tela de 2022-12-08 11-24-04](https://user-images.githubusercontent.com/1786389/206471343-b322fcd4-ff3e-4709-9ae3-ff17a758c35d.png)


Logo após acesse:
Vendas > Forma de pagamento

![image](https://user-images.githubusercontent.com/1786389/206471194-6b66aaf6-5822-4246-bf25-81f70bfd53ad.png)


# Informações Básicas

Nessa sessão você encontrará as principais informações que sua loja irá transmitir para o Mercado Pago.

![image](https://user-images.githubusercontent.com/1786389/206476314-c11d0d4d-812c-45e3-962c-ca30d28f3018.png)

## Integração com Mercado Pago
Aqui você defini com qual ambiente e com qual conta a sua loja irá realizar pagamentos no Mercado Pago.

![Captura de tela de 2022-12-08 11-26-53](https://user-images.githubusercontent.com/1786389/206472343-4b5ee344-099c-47d5-8776-bfbdec57e096.png)

Informe

|Campo|Visão|Descrição|
|--- |--- |--- |
|Modo de Operação do Checkout|Website|Define o ambiente de transação. Formato: Produção/Sandbox|
|Public Key|Website|Chave Pública da sua conta Mercado Pago.|
|Access Token|Website|Chave Privada da sua conta Mercado Pago.|

Para obter essa informação acesse o link

[![Conta Mercado Pago](https://img.shields.io/badge/-Conta%20Mercado%20Pago-%23009ee3)](https://www.mercadopago.com/mlb/account/credentials)

## Nome da loja, Categoria e Id do Integrador
Aqui você informa ao Mercado Pago informações importantes sobre a sua loja
![image](https://user-images.githubusercontent.com/1786389/206477027-c980e6b6-6285-4d9b-b4ce-629ecc9ee04b.png)

Informe

|Campo|Visão|Descrição|
|--- |--- |--- |
|Nome da loja|Website|Essa informação está presente na fatura do seu Consumidor. Use um nome com o qual ele pode identificar facilmente a sua loja|
|Categoria|Website|Isso define o grupo principal de produtos da sua Loja.|
|Integrador Id|Website|Caso tenha algum id de integrador você deve informar, caso não deixe em vazio.|

## API Integração
Nessa sessão você poderá escolher o comportamento para receber notificação de pedidos reembolsados
![image](https://user-images.githubusercontent.com/1786389/215784579-e19fcf8d-b74f-4f7e-a679-43ea67b89f9d.png)
Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Receber notificação de reembolso|Website|Escolha entre sim ou não. Quando Sim sua loja receberá a notificação de reembolso processando um "Memorando de Crédito".|

## Suporte ao Desenvolvedor

Nessa sessão o desenvolvedor da loja poderá definir o comportamento de registro dos logs das transações.

![image](https://user-images.githubusercontent.com/1786389/215785222-b1dc2d87-ff43-45b6-aa1c-9515b968afd0.png)

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Depurar|Website|Escolha entre sim ou não. Atenção: não é recomendado usar o modo debug com a loja em modo de produção.|
|Reescrever a URL de notificação|Website - Se ambiente é de Homologação|Nesse campo você pode colocar uma url alternativa para receber a notificação de reembolso, essa função é para desenvolvedores|

# Checkout Pro
Definições para o uso do Checkout Pro

![image](https://user-images.githubusercontent.com/1786389/215786031-181c270e-b783-4b7f-b64b-8e7604792bf3.png)

## Configuração Geral

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitado|Website|Escolha entre sim ou não. Define se o método de pagamento estará disponível para uso.|
|Título|Website|Define se o nome do meio de pagamento no checkout.|
|Prazo limite para pagamento|Website|Informe números inteiros (exemplo: informe 1 **ou** 5, para que o cliente tenha 1 dia ou 5 dias úteis, respectivamente, para concluir esse pagamento). Essa opção define o prazo **máximo** que o cliente tem para concluir esse pagamento.|
|Usar modo binário|Website|Quando ativo o pagamento por cartão só será aceito mediante a imediata aprovação.|
|Visualização da conclusão de pagamento|Website|Escolha entre Modal ou Redirecionamento. Em Modal, o cliente irá concluir via modal na tela de checkout. Já em Redirecionamento, o cliente será redirecionado para o site do Mercado Pago|
|Limite de Parcelas|Website|Defina o número máximo de parcelas aceitas.|
|Método excluído|Website|Você tem a opção de desativar algumas formas de pagamento, para isso selecione os métodos de pagamento que você **NÃO** deseja aceitar.|

### Customizações e Estilos
Essa sessão só está disponível quando o método de "Visualização da conclusão de pagamento" está como Modal. Nesse caso você define o estilo de alguns dos itens que serão exibidos no Modal.

![image](https://user-images.githubusercontent.com/1786389/206482378-f66a8238-ac62-4f55-8f03-dce0a059bd5e.png)

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Cor do Header|Website|Um valor Hexadecimal (exemplo #009ee3). Define a cor do header no modal.|
|Cores dos Elementos|Website|Um valor Hexadecimal (exemplo #009ee3). Define a cor de diversos elementos (como por exemplo o botão) no modal.|

### Tags de Conversão
Nessa sessão você pode configurar suas tags de conversão para serem implementadas no ambiente de pagamento do Mercado Pago.

![image](https://user-images.githubusercontent.com/1786389/215786903-79a2fd31-e601-447b-a34e-2cdd7255ea24.png)

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Ativar pixel do Facebook|Website|Sim ou Não|
|Facebook|Website|Você deve inserir o Id da sua Tag de Conversão|
|Ativar pixel do Google|Website|Sim ou Não|
|Google Ads - Id|Website|Você deve inserir o Id da sua Tag de Conversão|
|Google Ads - Label|Website|Você deve inserir o Label da sua Tag de Conversão|

### Definição comuns da plataforma
Aqui você pode definir algumas características gerais da plataforma para o uso desse meio de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206483340-8035dd69-220b-4f67-9c7b-50b41392a31c.png)

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Total mínimo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou maior** ao que você informar aqui.|
|Total máximo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou menor** ao que você informar aqui.|
|Pagamento a partir de Países Específicos|Website|Selecione os Países que podem usar esse meio de pagamento. Apenas consumidores cujo o endereço de pagamento seja de um dos países que selecionou podem ver essa forma de pagamento.|
|Ordenação|Website|Define uma ordem crescente de exibição dessa forma de pagamento checkout, quanto menor o número que inserir menor é a posição dessa forma de pagamento dentre todas as outras, por exemplo se for 1, qualquer outra forma de pagamento com ordem maior será exibida depois dela|

# Checkout Transparente
Aqui você configura todos os métodos de pagamento transparentes.
![image](https://user-images.githubusercontent.com/1786389/206485000-d2436169-9317-4b65-8e26-3a0dff6e41cd.png)

## Cartão de Crédito
Configura o comportamento para vendas com Cartão de Crédito ou Débito em sua loja

![image](https://user-images.githubusercontent.com/1786389/215787914-be8bf9ed-18e9-4a1b-a44b-2038df24a9b2.png)

#### Configuração Geral

Informe

|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitado|Website|Escolha entre sim ou não. Define se o método de pagamento estará disponível para uso.|
|Título|Website|Define se o nome do meio de pagamento no checkout.|
|Habilitar Cofre|Website|Quando Habilitado o consumidor pode salvar ou usar o cartão para um uso futuro.|
|Ação de Pagamento|Website|Essa configuração irá definir o comportamento de como o Mercado Pago irá processar o pedido, sendo: "Autorização e captura imediata" um fluxo em que não requer nenhuma ação futura, nesse cenário o cliente paga e o Mercado Pago já retira o valor do saldo do cartão. Já para a opção "Autorização e captura futura" o Mercado Pago irá apenas sensibilizar o valor no saldo do cliente e somente após a sua ação manual é que o valor será capturado de fato.|
|Usar modo binário|Website|Define se irá aceitar apenas pagamentos onde o status final é recebido imediatamente.|

#### Captura de dados do cliente no formulário de pagamento
Ative esta função para capturar documentos de clientes com um campo adicional no formulário de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206488128-ccbe5091-b356-449e-bea3-8001e7d14e6a.png)

Informe

|Campo|Visão|Descrição|
|--- |--- |--- |
|Capturar documento identificação|Website|Escolha entre Habilitado ou Desabilitado.|

> :warning: **Atenção**: Nosso módulo tenta capturar a informação do campo vat_id de sua loja, caso não encontre iremos sobrescrever a sua configuração pois esse é um valor obrigatório para o pagamento.

#### Definição comuns da plataforma
Aqui você pode definir algumas características gerais da plataforma para o uso desse meio de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206483340-8035dd69-220b-4f67-9c7b-50b41392a31c.png)

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Total mínimo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou maior** ao que você informar aqui.|
|Total máximo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou menor** ao que você informar aqui.|
|Pagamento a partir de Países Específicos|Website|Selecione os Países que podem usar esse meio de pagamento. Apenas consumidores cujo o endereço de pagamento seja de um dos países que selecionou podem ver essa forma de pagamento.|
|Ordenação|Website|Define uma ordem crescente de exibição dessa forma de pagamento checkout, quanto menor o número que inserir menor é a posição dessa forma de pagamento dentre todas as outras, por exemplo se for 1, qualquer outra forma de pagamento com ordem maior será exibida depois dela|

#### Parcelamento e Juros
Você deverá configurar suas regas de juros diretamente no site do Mercado Pago. Use o Botão para isso
![image](https://user-images.githubusercontent.com/1786389/206489815-0b74d0f9-3fe0-4b3a-8319-6831aebb7c77.png)

## Pix
Configura o comportamento para vendas com Pix em sua loja.

![image](https://user-images.githubusercontent.com/1786389/206492354-8e0c152f-2262-406e-8fb8-eefc0ea11b59.png)

### Configuração Geral

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitado|Website|Escolha entre sim ou não. Define se o método de pagamento estará disponível para uso.|
|Título|Website|Define se o nome do meio de pagamento no checkout.|
|Prazo limite para pagamento|Website|Escolha o tempo que o cliente tem para concluir o pagamento|

### Captura de dados do cliente no formulário de pagamento
Ative esta função para capturar documentos de clientes com um campo adicional no formulário de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206488128-ccbe5091-b356-449e-bea3-8001e7d14e6a.png)

Informe

|Campo|Visão|Descrição|
|--- |--- |--- |
|Capturar documento identificação|Website|Escolha entre Habilitado ou Desabilitado.|

> :warning: **Atenção**: Nosso módulo tenta capturar a informação do campo vat_id de sua loja, caso não encontre iremos sobrescrever a sua configuração pois esse é um valor obrigatório para o pagamento.

#### Definição comuns da plataforma
Aqui você pode definir algumas características gerais da plataforma para o uso desse meio de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206494903-fb1ad3ee-1455-4b5e-ab80-2d87675b5699.png)

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Total mínimo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou maior** ao que você informar aqui.|
|Total máximo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou menor** ao que você informar aqui.|
|Pagamento a partir de Países Específicos|Website|Selecione os Países que podem usar esse meio de pagamento. Apenas consumidores cujo o endereço de pagamento seja de um dos países que selecionou podem ver essa forma de pagamento.|
|Ordenação|Website|Define uma ordem crescente de exibição dessa forma de pagamento checkout, quanto menor o número que inserir menor é a posição dessa forma de pagamento dentre todas as outras, por exemplo se for 1, qualquer outra forma de pagamento com ordem maior será exibida depois dela|

## Boleto
Configura o comportamento para vendas com Boleto em sua loja.

![image](https://user-images.githubusercontent.com/1786389/206495456-24896ba3-ab7d-457b-ba4d-c776a9596cd9.png)

### Configuração Geral

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitado|Website|Escolha entre sim ou não. Define se o método de pagamento estará disponível para uso.|
|Título|Website|Define se o nome do meio de pagamento no checkout.|
|Prazo limite para pagamento|Website|Escolha o tempo que o cliente tem para concluir o pagamento|

#### Captura de dados do cliente no formulário de pagamento
Ative esta função para capturar documentos de clientes com um campo adicional no formulário de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206488128-ccbe5091-b356-449e-bea3-8001e7d14e6a.png)

Informe

|Campo|Visão|Descrição|
|--- |--- |--- |
|Capturar documento identificação|Website|Escolha entre Habilitado ou Desabilitado.|

> :warning: **Atenção**: Nosso módulo tenta capturar a informação do campo vat_id de sua loja, caso não encontre iremos sobrescrever a sua configuração pois esse é um valor obrigatório para o pagamento.

#### Definição comuns da plataforma
Aqui você pode definir algumas características gerais da plataforma para o uso desse meio de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206494903-fb1ad3ee-1455-4b5e-ab80-2d87675b5699.png)

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Total mínimo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou maior** ao que você informar aqui.|
|Total máximo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou menor** ao que você informar aqui.|
|Pagamento a partir de Países Específicos|Website|Selecione os Países que podem usar esse meio de pagamento. Apenas consumidores cujo o endereço de pagamento seja de um dos países que selecionou podem ver essa forma de pagamento.|
|Ordenação|Website|Define uma ordem crescente de exibição dessa forma de pagamento checkout, quanto menor o número que inserir menor é a posição dessa forma de pagamento dentre todas as outras, por exemplo se for 1, qualquer outra forma de pagamento com ordem maior será exibida depois dela|

## Casas Lotéricas
Configura o comportamento para vendas com Casas Lotéricas em sua loja.

![image](https://user-images.githubusercontent.com/1786389/206495907-b7d5859e-b335-4b18-b0de-b878461e0748.png)


### Configuração Geral

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitado|Website|Escolha entre sim ou não. Define se o método de pagamento estará disponível para uso.|
|Título|Website|Define se o nome do meio de pagamento no checkout.|
|Prazo limite para pagamento|Website|Escolha o tempo que o cliente tem para concluir o pagamento|

#### Captura de dados do cliente no formulário de pagamento
Ative esta função para capturar documentos de clientes com um campo adicional no formulário de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206488128-ccbe5091-b356-449e-bea3-8001e7d14e6a.png)

Informe

|Campo|Visão|Descrição|
|--- |--- |--- |
|Capturar documento identificação|Website|Escolha entre Habilitado ou Desabilitado.|

> :warning: **Atenção**: Nosso módulo tenta capturar a informação do campo vat_id de sua loja, caso não encontre iremos sobrescrever a sua configuração pois esse é um valor obrigatório para o pagamento.

#### Definição comuns da plataforma
Aqui você pode definir algumas características gerais da plataforma para o uso desse meio de pagamento.

![image](https://user-images.githubusercontent.com/1786389/206494903-fb1ad3ee-1455-4b5e-ab80-2d87675b5699.png)

Informe
|Campo|Visão|Descrição|
|--- |--- |--- |
|Total mínimo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou maior** ao que você informar aqui.|
|Total máximo do pedidos|Website|Informe números inteiros. O método de pagamento só será exibido ao consumidor se o valor do pedido for **igual ou menor** ao que você informar aqui.|
|Pagamento a partir de Países Específicos|Website|Selecione os Países que podem usar esse meio de pagamento. Apenas consumidores cujo o endereço de pagamento seja de um dos países que selecionou podem ver essa forma de pagamento.|
|Ordenação|Website|Define uma ordem crescente de exibição dessa forma de pagamento checkout, quanto menor o número que inserir menor é a posição dessa forma de pagamento dentre todas as outras, por exemplo se for 1, qualquer outra forma de pagamento com ordem maior será exibida depois dela|

## Informações da loja no Mercado Pago
Essa sessão trás apenas uma visualização de suas informações da sua conta Mercado Pago, atualmente configurada.

![image](https://user-images.githubusercontent.com/1786389/206497003-8a12cc82-dffe-4f3f-894d-ad2be071a336.png)

> :warning: **Atenção**: Essa visualização está disponível quando configurar o seu módulo.