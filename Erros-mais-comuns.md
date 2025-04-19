## Erro ao inicializar ou plugin vermelho na lista
Na inicialização do plugin ele tentará conectar ao banco de dados, se não conseguir ele será DESATIVADO, ficando vermelho na lista de plugins. Isso não é um BUG, você deve verificar os dados de conexão e garantir que seu banco aceita conexões remotas se ele não estiver na mesma hospedagem do Spigot.

![433575137-f6b98574-30bc-4221-9150-fe2653834131](https://github.com/user-attachments/assets/63d19a4b-a49b-4c64-8526-a2d3a76e3483)
![433575541-dec334d2-384d-47cb-a624-bb32740fbe4f](https://github.com/user-attachments/assets/a500fe62-ac6c-4a82-a1fa-caf6778a1ec0)

## Comando `/pix validar` não faz nada
A config do plugin vem por padrão com o modo automático e o comando `/pix validar` não mostrará nenhuma mensagem ou erro neste modo. Para usar o modo manual altere na sua config o modo automático para **false** e reinicie o servidor:
```yaml
# Modo de ativacao automatico
automatico:
  ativado: false
  intervalo: 10
  notificacoes: 'http://meusite.com/autopix/notification.php'
```

## Erro no console ao validar PIX
Dá pra saber o erro ao validar pelo status que aparece. Por exemplo, se for configurado o **token errado** irá causar o erro [401](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Reference/Status/401) do HTTP que significa **Não autorizado**. 

![Image](https://github.com/user-attachments/assets/73e911ec-dd60-4e90-b743-71a2024223d6)

Então, este erro vai estar relacionado ao token do MP e **não é um BUG**. Lembrando que você tem que colocar o **Access token de produção** que tem o seguinte formato: `APP_USR-43814064****1318-011514-edac*********bb57a7***d35114a4ea-54*****64`.

![Image](https://github.com/user-attachments/assets/40c9ac94-828d-4564-8535-9d27e75c7b4d)

**OBS.:** Se for um erro diferente do 401 ou algum outro erro não relacionado a isso abra um BUG para que possa ser avaliado.