# Mini Sistema

## 1. Projeto

Este projeto é um mini sistema, onde foi desenvolvido para nos famializarmos mais com o nosso futuro projeto final, o objtivo principal dele foi realizar o gerenciamento de alunos utilizando HTML, PHP e PostgreSQL.

No nosso mini sistema é proporcionado diversas etapas essenciais para um site basico, como, cadastrar, consultar, listar, atualizar e excluir alunos. Também possui um sistema de login para controlar o acesso às páginas de gerenciamento.

O projeto foi criado de uma forma organizada, fazendo assim uma forma mais clara de observar todos os arquivos, separamos as pastas em diferentes modalidades, como, app, database, includes, login, style e index. Fazendo com que a manutenção ou até para seus clientes observarem o seu modo de organização no código.


## 2. Tecnologias utilizadas

* HTML5
* PHP
* PostgreSQL
* PDO para conexão com o banco de dados
* CSS
* Sessões do PHP para controle de acesso

## 3. Estrutura do projeto

Inicialmete criamos uma pasta onde nomeamos de mini_sistema, após isso criamos diversas pastas dentro da nossa pasta original, app, database, includes, login, style: 

```text
mini_sistema/
│
├── app/
│   ├── create.php
│   ├── delete.php
│   ├── dir.php
│   ├── select.php
│   ├── select_w.php
│   └── update.php
│
├── database/
│   └── connect.php
│
├── includes/
│   ├── footer.php
│   ├── functions.php
│   └── header.php
│
├── login/
│   ├── cadastrar.php
│   ├── login.php
│   ├── logout.php
│   └── verifica_user.php
│
├── style/
│   └── style.css
│
├── index.php
└── documentacao.md
```

## 4. Gerenciamento de alunos

O sistema utiliza as operações de **CRUD**, que representam as principais operações realizadas em um banco de dados:

* **Create:** cadastrar
* **Read:** consultar e listar
* **Update:** atualizar
* **Delete:** excluir

### 5 Cadastrar aluno

**Arquivo:** `app/create.php`

Permite cadastrar novos alunos no banco de dados.

O formulário recebe as seguintes informações:

* Nome
* Turma
* Data de nascimento
* Status do aluno (ativo ou não ativo)

Após o envio do formulário, a função `cadastrar()` é chamada e os dados são inseridos na tabela `alunos`.

### 6 Listar alunos

**Arquivo:** `app/select.php`

Exibe todos os alunos cadastrados no banco de dados.

A função `listar()` realiza uma consulta utilizando:

```sql
SELECT * FROM alunos
```

Os resultados são enviados e são apresentados na página com informações como:

* ID
* Nome
* Nascimento
* Turma
* Status

### 7 Consultar aluno

**Arquivo:** `app/select_w.php`

Permite consultar um aluno específico utilizando apenas o seu ID cadastrado

O usuário informa o identificador do aluno e a função `consultar()` realiza uma busca no banco de dados.

A consulta mostra:

* Nome
* Turma
* Data de nascimento
* Status

### 8 Atualizar aluno

**Arquivo:** `app/update.php`

Permite alterar os dados de um aluno já cadastrado.
O usuário informa o ID do aluno e os novos dados que serão alterados:

* Nome
* Turma
* Data de nascimento
* Status

A função `atualizar()` utiliza um comando `UPDATE` para modificar o registro correspondente no banco de dados.

### 9. Excluir aluno

**Arquivo:** `app/delete.php`

Permite remover um aluno do banco de dados utilizando apenas seu ID.

A função `deletar()` utiliza um comando `DELETE` para remover o registro correspondente.

## 10. Login

Além do gerenciamento de alunos, o projeto possui um sistema de autenticação para controlar o acesso às páginas.

### 11 Cadastro de usuário

**Arquivo:** `login/cadastrar.php`

Permite cadastrar um novo usuário para acessar o sistema.

São solicitados:

* E-mail
* Senha

Os dados são armazenados na tabela `usuarios` por meio da função `cadastrar_user()`.

### 12 Login

**Arquivo:** `login/login.php`

Permite que o usuário entre no sistema utilizando o e-mail e a senha cadastrados.

Após a consulta ao banco de dados, as informações são verificadas. Quando os dados estão corretos, o sistema cria uma sessão para o usuário e o redireciona para a página inicial.

### 13 Verificação de sessão

**Arquivo:** `login/verifica_user.php`

Esse arquivo controla o acesso às páginas que precisam de autenticação.

O sistema verifica se existe um ID de usuário armazenado na sessão.

Caso o usuário não esteja logado, ele é redirecionado para a página de login.

Essa verificação é utilizada nas páginas de gerenciamento de alunos.

### 14 Logout

**Arquivo:** `login/logout.php`

Encerra a sessão do usuário.

O sistema limpa os dados armazenados na sessão, destrói a sessão atual e redireciona o usuário para a página inicial.

## 15. Conexão com o banco de dados

**Arquivo:** `database/connect.php`

A conexão com o PostgreSQL é realizada utilizando **PDO**.

O arquivo possui as informações necessárias para realizar a conexão:

* Servidor
* Nome do banco
* Usuário
* Senha

A conexão é utilizada pelas funções responsáveis pelas operações no banco de dados.

## 16. Funções do sistema

**Arquivo:** `includes/functions.php`

As principais funções do projeto estão concentradas nesse arquivo.

### Funções relacionadas aos alunos

* `cadastrar()` — cadastra um aluno.
* `deletar()` — exclui um aluno pelo ID.
* `listar()` — lista todos os alunos.
* `consultar()` — consulta um aluno específico.
* `atualizar()` — altera os dados de um aluno.

### Funções relacionadas ao login

* `cadastrar_user()` — cadastra um novo usuário.
* `consulta_user()` — consulta um usuário pelo e-mail.

A utilização de funções evita repetir os comandos de banco de dados em diferentes páginas e deixa o código mais organizado.

## 17. Cabeçalho e rodapé

O projeto possui arquivos separados para partes que são utilizadas em diferentes páginas.

**Arquivo:** `includes/header.php`

Contém o cabeçalho e o menu de navegação do sistema, com links para as principais páginas.

**Arquivo:** `includes/footer.php`

Contém o rodapé utilizado nas páginas do sistema.

Essa organização evita a necessidade de repetir o mesmo código em todas as páginas.

## 18. Fluxo básico do sistema

O funcionamento do sistema pode ser resumido da seguinte forma:

1. O usuário acessa o sistema.
2. Caso seja necessário, realiza o cadastro utilizando e-mail e senha.
3. O usuário realiza o login.
4. O sistema cria uma sessão.
5. As páginas protegidas verificam se existe uma sessão ativa.
6. O usuário pode realizar as operações de gerenciamento dos alunos.
7. Ao finalizar, pode utilizar a opção de logout.
8. A sessão é encerrada e o usuário retorna à página inicial.

## 19. Banco de dados

O sistema trabalha com duas tabelas principais:

### Tabela `alunos`

Armazena os dados dos alunos cadastrados.

Campos utilizados pelo sistema:

* `id`
* `nome`
* `nasc`
* `turma`
* `ativo`

### Tabela `usuarios`

Armazena os dados utilizados para autenticação.

Campos utilizados pelo sistema:

* `id`
* `email`
* `senha`

## 20. Objetivo do projeto

O objetivo do mini sistema é aplicar na prática todos nossos estudos de **HTML, PHP, banco de dados PostgreSQL, CRUD, funções e sessões**, criando uma aplicação simples para gerenciamento de alunos com controle de acesso por login.
