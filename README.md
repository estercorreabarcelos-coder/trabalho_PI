📚 Organizaê — Sistema de Organização de Estudos

📌 Sobre o projeto

O Organizaê é um sistema desenvolvido em C# com o objetivo de auxiliar estudantes na organização de sua rotina acadêmica.

A aplicação permite cadastrar disciplinas e tarefas, acompanhar prazos de entrega e gerenciar atividades escolares de maneira simples e prática.

O projeto foi desenvolvido como parte do Projeto Integrador, utilizando programação orientada a objetos e integração com banco de dados MySQL.

🎯 Objetivo

Facilitar a organização dos estudos, permitindo que os alunos tenham maior controle sobre suas disciplinas, tarefas e prazos.

⚙️ Funcionalidades

* Cadastro de alunos.
* Login de usuários.
* Cadastro de disciplinas.
* Listagem de disciplinas.
* Atualização e exclusão de disciplinas.
* Cadastro de tarefas.
* Listagem de tarefas.
* Atualização e exclusão de tarefas.
* Conclusão de tarefas.
* Visualização do painel de tarefas.
* Listagem de tarefas por situação.
* Exclusão da própria conta.

🛠️ Tecnologias utilizadas

* C# — Linguagem de programação.
* .NET — Plataforma de desenvolvimento.
* MySQL — Sistema de gerenciamento de banco de dados.
* MySQL Workbench — Ferramenta para gerenciamento do banco de dados.
* Visual Studio Code — Ambiente de desenvolvimento.
* Git e GitHub — Controle de versão e armazenamento do projeto.

🗄️ Banco de dados

O projeto utiliza o banco de dados MySQL, chamado organizador.

As principais tabelas utilizadas são:

* alunos: armazena os dados dos usuários.
* disciplinas: armazena as disciplinas cadastradas pelos alunos.
* tarefas: armazena as atividades, descrições, prazos e situações.

O banco de dados utiliza relacionamentos entre as tabelas para associar disciplinas e tarefas aos respectivos alunos.

📂 Organização do projeto

O projeto está organizado em classes separadas, seguindo uma estrutura que facilita a manutenção e a organização do código.

* Models: contém as classes que representam os objetos do sistema.
* Services: contém as regras e operações relacionadas aos alunos, disciplinas e tarefas.
* Database: contém a classe responsável pela conexão com o banco de dados.
* Program.cs: contém o menu principal e o fluxo de execução da aplicação.

▶️ Como executar o projeto

1. Pré-requisitos

Antes de executar o projeto, é necessário ter instalado:

* .NET SDK.
* MySQL Server.
* MySQL Workbench.
* Visual Studio Code.

2. Acessar a pasta do projeto

cd trabalho_PI

3. Restaurar as dependências

dotnet restore

4. Instalar as dependências do MySQL

Para permitir a comunicação entre o C# e o banco de dados MySQL, foram utilizadas as seguintes bibliotecas:

* MySql.Data
* MySqlConnector

Instalação pelo terminal:

dotnet add package MySql.Data

dotnet add package MySqlConnector

5. Restaurar as dependências

dotnet restore

6. Compilar o projeto

dotnet build

7. Executar a aplicação

dotnet run

Desenvolvimento

Projeto Integrador desenvolvido em equipe, com o objetivo de aplicar conhecimentos de programação, orientação a objetos, banco de dados e desenvolvimento de sistemas.

Considerações finais

O Organizaê foi desenvolvido para oferecer uma solução prática para a organização acadêmica dos estudantes. Durante o desenvolvimento, foram aplicados conhecimentos de C#, programação orientada a objetos, integração com MySQL e organização de projetos de software.