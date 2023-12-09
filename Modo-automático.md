Para utilizar o modo de validação automático do plugin é necessário um passo a mais: configurar e hospedar um arquivo .php que irá receber a confirmação do MercadoPago quando o pix for confirmado.

**Requisitos:**
- Banco de dados que aceita conexão externa
- Hospedagem que aceite PHP

**Passo a passo:**
- Baixe o arquivo [notification.php](https://github.com/warleysr/autopix/blob/master/web/notification.php)
- Configure as informações de conexão para as mesmas configuradas no **config.yml** do plugin
- Configure também o Access Token do MP
- Salve e suba este arquivo para alguma URL da sua hospedagem, ex: https://seusite.com/autopix/notification.php
- Volte na config do plugin e ative o modo automático e na URL de notificação informe esta URL
 