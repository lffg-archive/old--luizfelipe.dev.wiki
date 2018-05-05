O documento a seguir conterá o básico de SQL.

Índice:

1. [Criar base de dados](https://github.com/lffg/lffg.github.io/wiki/SQL#%EF%B8%8F-criar-base-de-dados--create-database);
2. [Criar tabela](https://github.com/lffg/lffg.github.io/wiki/SQL#%EF%B8%8F-criar-tabela--create-table).

---

# ✔️ Criar base de dados • `CREATE DATABASE`

Para criar uma **base de dados**, usa-se o comando `CREATE DATABASE`, por exemplo:

```sql
CREATE DATABASE db_name
```

Você também pode adicionar parâmetros de opções relativas ao _character encoding_:

```sql
CREATE DATABASE db_name
DEFAULT CHARSET utf8
DEFAULT COLLATE utf8_general_ci;
```

---

# ✔️ Criar tabela • `CREATE TABLE`

Para criar uma **tabela**, usa-se o comando `CREATE TABLE`, por exemplo:

```sql
CREATE TABLE users;
```

Para adicionar os campos, e opções, o comando acima pode ser aumentado:

```sql
CREATE TABLE users (
id int NOT NULL AUTO_INCREMENT,
username varchar(30) NOT NULL UNIQUE,
name varchar(45),
gender enum('M', 'F'),
PRIMARY KEY (id)
) DEFAULT CHARSET = utf8;
```

- Para saber mais sobre os tipos, [leia aqui](https://www.w3schools.com/sql/sql_datatypes.asp).
- Para saber mais sobre _constraints_, [leia aqui](https://www.w3schools.com/sql/sql_constraints.asp).