# :computer: Plataforma Web: Competição Goytaborgs

## Compilando

### Dependências

- Ruby: ``3.4.4``

- Rails: ``7.1.5.1``

(Caso esteja no Linux, utilizar o RVM é recomendado)

- Mariadb/mysql: ``mariadb from 11.8.2-MariaDB, client 15.2 for Linux (x86_64) using readline 5.1``

### Após instalação dessas dependências

- ``bin/bundle install``: instalações da dependências da aplicação da parte do Ruby.

- ``npm install``: instalação das dependências do javascript.

- Crie um usuário no mysql chamado admin com senha 123.

```sql
CREATE USER 'admin'@'localhost' IDENTIFIED BY '123';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

- ``bin/rails db:create``: Para criar a nossas tabelas
- ``bin/rails db:reset``: Para criar o schema e popular as tabela

---

## 📦 Tecnologias Utilizadas

| Tecnologia        | Descrição |
|-------------------|-----------|
| **Ruby on Rails 7.1.3** | Framework principal da aplicação, utilizado para construir APIs e interfaces web com arquitetura MVC. |
| **MySQL**    | Sistema de gerenciamento de banco de dados relacional utilizado pela aplicação. |
| **TailwindCSS**   | Framework CSS usado para estilização responsiva e componentes visuais. |
| **Devise**        | Solução completa de autenticação para Rails, responsável por login, cadastro e recuperação de senha. |
| **RSpec**         | Framework de testes utilizado para escrever testes unitários e de integração. |
| **Factory Bots**         | Gem para facilitar a criação de models durante os testes da aplicação |
| **Shoulda Matchers**         | Gem que permite deixar os testes do RSpec mais legíveis |
| **Cancancan**         | Gem usada no sistema de permissões da aplicação|
| **Rails_admin** | Gem usada para criação e funcionamento do painel administrativo com os dados da aplicação |
| **Ransack** | Gem usada para implementação de pesquisas e filtragens avançadas |
| **Will_paginate** | Gem usada para a implementação de paginação |
| **Wicked_pdf** | Gem que auxilia na geração de PDFs para fins de relatório dos dados do sistema. |
| **D3.JS** | Dependência javascript utilizada para desenvolver a visualização gráfica do chaveamento. |
| **material-icons** | CDN usado para facilitar o processo de integração dos ícones da google no portal |

## :gear: Funcionalidades do Sistema

1. **Autenticação de usuários**
- Cadastro e login para usuários no sistema
- Gerenciamento de usuários com diferentes papéis (comum e administrador).

2. **Cadastro e Gerenciamento**
- Cadastro de equipes com os respectivos dados.
- Cadastro de membros da equipe.
- Cadastro de robôs, com associação à equipe.
- Edição e exclusão de equipes, membros e robôs.

3. **Chaveamento da Competição**
- Geração automática dos confrontos entre robôs.
- Sorteio aleatório para definição dos pares de combate.
- Visualização gráfica dos confrontos.

4. **Agenda da Competição**
- Exibição de cronograma com fases do evento.
- Visualização por calendário.

5. **Relatórios e Estatísticas**
- Possibilidade de exportar dados e informações, como:
   - Cadastros de Robos, Equipes, Categorias e Competições
   - Competição (batalhas, equipes inscritas e robôs participantes).

6. **Painel Administrativo**
- Acesso e gerenciamento de todos os dados da aplicação.

---

## Rodando o server localmente para desenvolvimento

``bin/dev``

# Deploy

```bash
docker-compose build --no-cache
docker-compose up
```
