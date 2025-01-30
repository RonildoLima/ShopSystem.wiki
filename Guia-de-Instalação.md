Este guia descreve como configurar e executar o Shop System.


# 1. Pré-requisitos

Antes de iniciar, certifique-se de ter os seguintes softwares instalados:

* Java (versão 11 ou superior)
* Spring Boot
* MySQL (servidor e cliente)
* Git
* RabbitMQ (para mensagens assíncronas)


# 2. Clonando o Repositório

Para obter o código-fonte do projeto, execute o seguinte comando no terminal:

`git clone https://github.com/RonildoLima/ShopSystem.git`


# 3. Criação do Banco de Dados

Acesse seu servidor MySQL e crie um banco de dados para o projeto, pode usar o seguinte comando SQL:

`CREATE DATABASE shop_system;`


# 4. Configuração do application.properties

Edite o arquivo application.properties com as credenciais do seu banco, pode seguir o exemplo abaixo:

```
spring.datasource.url=jdbc:mysql://localhost:3306/shop_system
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
```

# 5.