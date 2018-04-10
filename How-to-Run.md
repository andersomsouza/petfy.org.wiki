### O que precisa?
***

* PHP 7 - [download](http://php.net/downloads.php);
* Composer - [download](https://getcomposer.org/download/);
* MySql - [download](https://dev.mysql.com/downloads/mysql/);
* Node - [download](https://nodejs.org/en/download/);
* Yarn - [download](https://yarnpkg.com/pt-BR/docs/install);

### Instruções:
***

Clone o repositório pela linha de comando:

`git clone https://github.com/andersomsouza/petfy.org.git`

Comece a via Sacra:

`composer install`
`yarn install`
`npm install`

Topzera! Dependências instaladas...

Configuração do Mysql:

`mysql -u (root ou user que vc configurou) -p`

Digite a senha.

`create database (nome da sua escolha)`

Com a base de dados criada pode sair do mysql, abra o arquivo .env.example que fica dentro da raiz do projeto copie o conteúdo pra um arquivo apenas .env (não apague o .example pra não dificultar pros amiguinhos o .env está no ignore por questões de segurança).

altere estes campos do .env:

```
DB_DATABASE= (nome da database criada)
DB_USERNAME= (usuário do mysql)
DB_PASSWORD= (senha) //por isso não subimos o .env no git!!
```
Depois disso abra um console na raiz do projeto e gere a chave do Laravel com o comando: 

`php artisan key:generate` 

Migre as tabelas para base de dados: 

```
php artisan db:seed
php artisan migrate
```

Use o comando para subir o web server:

`php artisan serve`

E para compilar o front-end em outro console:

`npm run watch`

SEJA FELIZ!!





