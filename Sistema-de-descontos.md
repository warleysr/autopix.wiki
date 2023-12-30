### Como configurar
É possível configurar cupons de desconto para os itens. No arquivo config.yml existe a seção 'cupons' que deve ser configurada:
```
cupons:
    desconto15:
        porcentagem: 15
        validade: 31/12/2023
        itens:
        - vip1
```

No exemplo acima foi cadastrado o cupom `desconto15` que representa um desconto de 15% em relação ao preço original do produto.

Na lista itens deve ser colocado todos os identificados dos produtos que este desconto se aplica. É possível também definir a validade do cupom no formato `dd/MM/yyyy`. 

### Como usar um cupom
Na tela de compra de um item há uma opção para informar um cupom, ao clicar o jogador deve informar o cupom pelo chat:
![image](https://github.com/warleysr/autopix/assets/6331012/e49af57c-53f7-4c8c-8180-dafdd7d0b146)

Todas as mensagens enviadas então serão consideradas como tentativas de usar um cupom e o jogador nao será capaz de enviar mensagens enquanto nao finalizar a compra ou até digitar `cancelar` no chat (então, não é possível ter um cupom chamado `cancelar`).

Se o cupom for válido o jogador receberá uma mensagem informando o desconto recebido e o novo valor que irá pagar e o menu de confirmação será aberto.
![image](https://github.com/warleysr/autopix/assets/6331012/db7ec2b7-bfeb-4223-8acb-7352ede2b74b)

