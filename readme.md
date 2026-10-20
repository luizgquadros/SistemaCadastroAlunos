# Sistema de Cadastro de Alunos

Aplicação desktop em **Java** com interface gráfica **Swing** e banco de dados **MySQL**, que permite cadastrar, listar, atualizar e excluir alunos — um **CRUD completo** organizado em camadas.

> Projeto desenvolvido na disciplina de **Desenvolvimento de Sistemas**, no **2º ano do Ensino Médio Técnico** da **Etec Uirapuru**.

---

## Principais destaques

- **CRUD completo** — cadastro, listagem, atualização e exclusão de alunos direto pela interface.
- **Interface gráfica com Java Swing** — janela com **abas** (Cadastro e Lista de Alunos), barra de **menus** (Arquivo › Sair, Ajuda › Sobre) e caixas de diálogo de confirmação.
- **Variedade de componentes Swing** — `JTextField`, `JComboBox`, `JRadioButton` com `ButtonGroup`, `JCheckBox`, `JTable` e `JOptionPane`.
- **Persistência em MySQL via JDBC** — todos os dados ficam salvos no banco.
- **Arquitetura em camadas (MVC + DAO)** — modelo, acesso a dados, conexão e interface separados em pacotes próprios.
- **`PreparedStatement`** nas operações de inserção, atualização e exclusão, evitando SQL Injection.
- **Gerenciado com Maven** — a dependência do driver MySQL é baixada automaticamente.

---

## Tecnologias

| Tecnologia | Uso |
|---|---|
| **Java 17** | Linguagem principal |
| **Java Swing** | Interface gráfica |
| **MySQL** | Banco de dados |
| **JDBC** (`mysql-connector-j 8.3.0`) | Conexão Java MySQL |
| **Maven** | Build e dependências |
| **IntelliJ IDEA** | IDE utilizada |

---

## Estrutura do projeto

```
SistemaCadastroAlunos/
├── pom.xml
├── readme.md
└── src/main/java/org/sistema/cadastro/
    ├── model/
    │   └── Aluno.java            # Entidade com os dados do aluno
    ├── dao/
    │   └── AlunoDao.java         # Operações de banco (salvar, listar, atualizar, excluir)
    ├── database/
    │   ├── Conexao.java          # Abre a conexão com o MySQL
    │   └── banco.sql             # Script de criação do banco e da tabela
    └── view/
        └── JanelaPrincipal.java  # Interface gráfica (Swing) e método main
```

### Como as camadas conversam

```
JanelaPrincipal (view)  ->  AlunoDao (dao)  ->  Conexao (database)  ->  MySQL
         ^                       |
         +---- objetos Aluno (model) ----+
```

A interface nunca escreve SQL: ela monta um objeto `Aluno` e entrega para o `AlunoDao`, que é o único responsável por falar com o banco.

---

## Funcionalidades

### Aba **Cadastro**
Formulário com os campos:
- **Nome** e **E-mail**
- **Curso** (lista: Java, Python, C#, JavaScript)
- **Gênero** (Masculino / Feminino)
- **Preferências**: receber e-mails e ativar notificações
- **Endereço**: rua e cidade

Botões **Cadastrar** (salva no banco e atualiza a tabela) e **Limpar** (zera o formulário).

### Aba **Lista de Alunos**
- Tabela com **ID, Nome, E-mail, Curso e Cidade** dos alunos cadastrados.
- **Atualizar**: selecione uma linha e edite nome e e-mail.
- **Excluir**: selecione uma linha e remova o aluno.

---

## Banco de dados

Tabela `aluno`:

| Coluna | Tipo |
|---|---|
| `id` | INT, AUTO_INCREMENT, PK |
| `nome` | VARCHAR(100), NOT NULL |
| `email` | VARCHAR(100), NOT NULL |
| `curso` | VARCHAR(50) |
| `genero` | VARCHAR(20) |
| `receberEmail` | BOOLEAN |
| `receberNotificacao` | BOOLEAN |
| `rua` | VARCHAR(100) |
| `cidade` | VARCHAR(50) |

---

## Como executar

### Pré-requisitos
- JDK 17 ou superior
- MySQL rodando em `localhost:3306`
- Maven (ou uma IDE com suporte a Maven, como o IntelliJ)

### Passo a passo

1. **Clone o repositório**
   ```bash
   git clone https://github.com/luizgquadros/SistemaCadastroAlunos.git
   cd SistemaCadastroAlunos
   ```

2. **Crie o banco** executando o script `src/main/java/org/sistema/cadastro/database/banco.sql` no MySQL (Workbench, terminal ou VS Code).

   > O script cria o banco com o nome `cadastroo`, mas a classe `Conexao.java` se conecta a `cadastro`. Deixe os dois nomes iguais antes de rodar.

3. **Confira as credenciais** em `Conexao.java` (por padrão, usuário `root` e senha vazia):
   ```java
   String url = "jdbc:mysql://localhost:3306/cadastro";
   String user = "root";
   String password = "";
   ```

4. **Execute** a classe `JanelaPrincipal` pela IDE, ou pelo terminal:
   ```bash
   mvn compile exec:java -Dexec.mainClass="org.sistema.cadastro.view.JanelaPrincipal"
   ```

---

## O que foi aprendido

- Criação de interfaces gráficas com **Java Swing** e tratamento de eventos com **lambdas**.
- Conexão de uma aplicação Java a um banco **MySQL** usando **JDBC**.
- Organização do código com o padrão **DAO** e separação em camadas.
- Uso de **Maven** para gerenciar dependências.

---

## Autor

**Luiz Quadros** — [@luizgquadros](https://github.com/luizgquadros)