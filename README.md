# Gestão de Frota de Veículos

Aplicação desktop para uma empresa controlar a própria frota: quem saiu com qual veículo, para onde foi,
com quantos quilômetros voltou e quanto foi gasto em peças e manutenção.

Projeto acadêmico desenvolvido em 2023 por **Luiz Carlos** e **Talles R.**

![Java](https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Java_Swing-5382A1?logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-555555)
![iText](https://img.shields.io/badge/iText_(PDF)-555555)
![FlatLaf](https://img.shields.io/badge/FlatLaf-555555)

📄 **[Apresentação do projeto (PDF)](docs/apresentacao.pdf)**: o problema, as funcionalidades, as telas e a arquitetura em 8 slides.

![Cadastro de veículos com a lista da frota](docs/imagens/03-veiculos.png)

---

## O que o sistema faz

| Área | O que tem |
|---|---|
| **Acesso** | Login por CPF e senha, com criação de conta |
| **Cadastros** | Veículos (placa, marca, modelo, ano e status), funcionários com validação de CPF e empresas fornecedoras com CNPJ e UF |
| **Movimentações** | Registro de entrada e saída de cada veículo, com funcionário responsável, destino, data, hora e quilometragem |
| **Controle de gastos** | Requisições de compra com itens, quantidade, valor unitário, fornecedor, veículo e funcionário |
| **Relatórios** | PDF com as compras de um veículo, buscado pela placa, e o valor total gasto |

## Telas

<table>
  <tr>
    <td width="32%"><img src="docs/imagens/01-login.png" alt="Tela de login"><br><b>Login</b> por CPF e senha.</td>
    <td><img src="docs/imagens/06-movimentacoes.png" alt="Entrada e saída de veículos"><br><b>Entrada e saída</b>: quem levou o veículo, para onde e com quantos km.</td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="docs/imagens/04-funcionarios.png" alt="Cadastro de funcionários"><br><b>Funcionários</b> com CPF validado e setor.</td>
    <td width="50%"><img src="docs/imagens/05-empresas.png" alt="Cadastro de empresas fornecedoras"><br><b>Empresas fornecedoras</b> com CNPJ, contato e UF.</td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/imagens/07-requisicoes.png" alt="Requisições de compra"><br><b>Compras</b>: cada gasto ligado ao veículo, ao fornecedor e ao funcionário.</td>
  </tr>
</table>

> Os dados das telas são fictícios.

## Arquitetura

```
src/
├── model/        # entidades: Veiculo, Funcionario, Empresas, Movimentacao, Requisicao, Usuario
├── view/         # telas Swing (NetBeans GUI Builder), janelas internas numa área de trabalho
├── controller/   # regras, acesso ao banco (JDBC com PreparedStatement) e relatório em PDF
└── util/         # conexão com o MySQL, validação de CPF, pesquisa
```

- **Banco MySQL** com 7 tabelas e chaves estrangeiras ligando movimentações a veículos e funcionários.
- **Todas as consultas usam `PreparedStatement`**, o que evita SQL injection.
- **Relatório em PDF** gerado com iText e aberto direto no visualizador do sistema.
- **Tema escuro** com FlatLaf e campos com máscara para CPF, CNPJ e data.

## Como rodar

Requisitos: JDK 17 (ou mais novo) e MySQL 8.

1. Crie o banco e importe a estrutura com dados de exemplo:

   ```bash
   mysql -u root -p -e "CREATE DATABASE gestao_de_carros"
   mysql -u root -p gestao_de_carros < Banco_de_dados22062023.sql
   ```

2. Ajuste usuário, senha e endereço do banco em `src/util/Conexao.java` (o padrão é `root`/`root` em `localhost`).
3. Abra o projeto no **NetBeans** e rode a classe `view.LoginView`. As bibliotecas estão em `lib/` e na pasta `Arquivos  . Jar/`.

## O que eu faria diferente hoje

- **Dados:** datas e valores com tipos próprios no banco (hoje muitos campos são texto) e senhas guardadas com hash.
- **Código:** uma camada de repositório separada do controller e testes unitários nas regras de negócio.
- **Produto:** uma versão web, para o motorista registrar a saída pelo celular.

Essas lições viraram prática no [Docclin](https://docclin.com.br/), plataforma web com Spring Boot, Spring Security e Angular.

---

Feito por [Luiz Carlos](https://luizcarlos-cv.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/luixcarlos00)
