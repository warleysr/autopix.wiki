No modo manual o jogador deve validar a transação através do comando `/pix validar <CodigoPiX>`

O código do PIX pode ser obtido pelo app do banco ao realizar uma transação. Ele possui **32** caracteres e começa com a letra **E**.
![pag-endToEndId-8db1ef64aef8b40f460e35f35478ce14](https://github.com/warleysr/autopix/assets/6331012/61f15ac4-3b36-4888-a19c-5f140b198ad7)

Uma vantagem do modo manual é não haver a cobrança de taxas, pois o PIX é feito diretamente para a conta do MercadoPago através da chave. Portanto, a chave configurada deve ser uma associada na conta do MP. Seguindo alguns critérios:

- Chave CPF ou CNPJ nao devem ter pontos nem traços
- Chave celular deve começar +55 e incluir o DDD. Ex: `+5511987654321`

O nome configurado não importa, ao escanear o código o nome associado a chave que irá aparecer.

