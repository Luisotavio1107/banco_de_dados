# O básico de BD
## Comandos que eu não vou esquecer:

1. Acessar o pstgres por CLI:
1.2. Usando o usuário do linux (PAM)
- sudo -u postgres psql 
1.3. Utilizando usuário do postgres:
```bash
- psql -U *usuario* -h localhost -d *banco_app*
```
2. Criando um banco de dados:
```sql
- CREATE DATABASE *nome_do_banco*
```
3. Gerenciando usuários:


3.1.Criando um usuário no postgres:
CREATE USER *nome_user* WITH PASSOWORD 'senha';
3.2 Alterar senha usuário:

