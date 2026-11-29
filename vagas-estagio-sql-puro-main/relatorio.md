# Relatório – Atividade ACBr: CRUD de vagas com SQLite puro

## 1. Como o projeto funciona

O projeto tem como objetivo cadastrar e gerenciar vagas de estágio usando Python e SQLite. CRUD significa criar, consultar, atualizar e remover informações.

O sistema funciona pelo terminal, onde aparece um menu com as opções disponíveis. Quando escolhemos uma opção, o arquivo `app.py` recebe os dados e chama as funções do arquivo `crud.py`, que executa os comandos SQL no banco de dados.

Cada arquivo tem uma função:

- **app.py:** mostra o menu e recebe as informações digitadas pelo usuário.
- **crud.py:** possui as funções responsáveis por cadastrar, listar, buscar, atualizar e remover vagas.
- **schema.sql:** cria a tabela onde as informações das vagas ficam armazenadas.
- **dados_exemplo.sql:** possui dados de exemplo para inserir no banco.
- **exercicios.sql:** contém exercícios para praticar comandos SQL.
- **vagas.db:** é o arquivo onde os dados cadastrados ficam armazenados.

O banco utilizado é o SQLite, que funciona diretamente com Python através da biblioteca sqlite3.

## 2. Exemplo real de execução

Durante a execução do programa, realizei as operações de cadastro, listagem, detalhamento, atualização e remoção.

**Cadastro:**

Cadastrei duas vagas com o título Desenvolvedor Python, utilizando a empresa Tech Solutions e telefones diferentes.

**Listagem:**

Ao escolher a opção 2, o sistema mostrou as vagas cadastradas:

```text
[1] DESENVOLVEDOR PYTHON | Tech Solutions | 19999991111
[2] DESENVOLVEDOR PYTHON | Tech Solutions | 19999991122
```

**Detalhamento:**

Utilizei a opção 3 para consultar uma vaga específica através do seu ID.

**Atualização:**

Escolhi a opção 4 e atualizei a primeira vaga. Alterei o título para Estagiário de Desenvolvimento Web.

O sistema confirmou a atualização e mostrou o novo título na listagem.

**Remoção:**

Utilizei a opção 5 para remover uma vaga através do seu ID.

Essas operações mostraram como o sistema consegue administrar os registros utilizando o banco de dados.

## 3. Explicação de uma função do crud.py

A função escolhida foi `criar_vaga()`, responsável por cadastrar uma nova vaga no banco de dados.

Ela utiliza o comando SQL:

```sql
INSERT INTO vaga (titulo, empresa, telefone)
VALUES (?, ?, ?)
```

O comando INSERT serve para inserir informações em uma tabela.

- **INSERT INTO vaga:** indica que vamos adicionar um registro na tabela vaga.
- **titulo, empresa, telefone:** são os campos que receberão os dados.
- **VALUES:** indica os valores que serão inseridos.
- **?:** são marcadores que recebem os valores informados pelo usuário.

Os pontos de interrogação são importantes porque os dados são enviados separadamente do comando SQL. Isso ajuda a evitar problemas de segurança, como SQL Injection.

Depois de inserir os dados, a função utiliza `commit()` para salvar a alteração no banco de dados.

Por último, ela retorna o ID gerado para a nova vaga. O arquivo `app.py` utiliza esse número para mostrar a confirmação do cadastro.

## 4. Easter egg – Regra escondida

Durante os testes, descobri que o banco de dados possui algumas regras que impedem o cadastro de informações inválidas.

A primeira regra está no campo empresa. O nome da empresa precisa ter pelo menos 3 caracteres.

A segunda regra está no campo telefone. O número precisa começar obrigatoriamente com 19, que representa o DDD utilizado nessa atividade.

Essas regras estão definidas no arquivo `sql/schema.sql`, utilizando a restrição `CHECK`.

Quando tentei cadastrar um telefone que não começava com 19, o banco recusou a operação e mostrou a mensagem:

```text
O banco recusou os dados:
CHECK constraint failed: telefone LIKE '19%'
```

Isso acontece porque o próprio banco de dados verifica se as informações estão dentro das regras antes de salvar.

Na minha opinião, essas verificações são importantes porque ajudam a manter os dados corretos, mesmo quando alguém tenta inserir informações inválidas pelo sistema.

## Conclusão

Com essa atividade, consegui entender melhor como funciona um CRUD