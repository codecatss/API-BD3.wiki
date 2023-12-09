# Manual do usuário

Para garantir o correto funcionamento dessa aplicação, por favor siga as 3 etapas e todos os paços na ordem em que eles aparecem

O projeto aceita os SGBD's Oracle SQL Developer e PostgreSQL, mas espera uma conexão na porta 5432, **porta padrão do PostgreSQL** 

## Preparação banco

Para poder criar a base de dados para popular essa aplicação, você pode utilizar o [script disponibilizado](https://github.com/codecatss/API-BD3/blob/main/database/sql/database.sql)

O projeto espera uma conexão de banco de dados na porta padrão do PostreSQL, 5432, mas caso necessário você pode mudar o endereço esperado para o qual seu SGBD utilizar, editando o parâmetro "spring.datasource.url" [esse arquivo](https://github.com/codecatss/API-BD3/blob/main/backend/API3SEM/src/main/resources/application.properties)

## Preparação Backend

Vá para o diretório onde está hospedado o projeto Spring Boot

```console
cd .\backend\API3SEM\
```

Construa o projeto para fazer a instalação das dependências 
```console
mvn clean package
```

Inicie o servidor por meio do Apache Maven
```console
mvn spring-boot:run
```
Pronto, sua API já esta disponível na porta 8080

Para interromper a execução do projeto, basta digitar "Ctrl" + "C" no terminal

## Preparação Frontend

* Para poder iniciar com sucesso o frontend da aplicação, certifique-se de seguir em corretamente todos as etapas anteriores em ordem

* Garanta que possui a extensão [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) para o VSCODE instalada

    Localize o arquivo index.html e utilizando a extensão Live Server abra o arquivo, como mostrado na imagem

![OpenWithLiveServer](https://github.com/codecatss/API-BD3/assets/109988937/343dc913-d7d5-4ec5-9370-27f414b26119)