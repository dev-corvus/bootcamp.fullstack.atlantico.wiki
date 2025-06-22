# 14/06 introdução ao desenvolvimento back-end
# 18/06 prisma orm
## orm object-relational mapping
mapeamento de cada registro como um objeto o que facilita a tratar os dados, pois os devs trabalham com objetos e métodos em vez de querries sql e tabelas diretamente
- simplifica o acesso ao banco de dados
- manutenção de queries maiores é mais simples
- reduz codigo repetitivo com apenas um objeto
- fácil de migrar entre bancos de dados já que as consultas são geradas automaticamente para cada sgbd, metodos funcionam

### exemplos
![image](https://github.com/user-attachments/assets/75793f6b-04dc-4c91-97f7-cdb17dbaed20)

***

## prisma
orl para node
- prisma client traz o mapeamente para objetos
- prisma migrate gera arquivos sql, histórico de modificações convertido em sql - bom para trabalhar em equipes
- prisma studio gera acesso ao banco no navegador, funciona como ide rápida

![image](<https://github.com/user-attachments/assets/d2c04ab3-1bc5-45fc-8382-3d30b7aaa3e5>)
fonte: [anderson chaves](https://www.linkedin.com/posts/developer-anderson-chaves_prisma-nodejs-desenvolvimentoweb-activity-7341949667221430273-Y-pI?utm_source=share&utm_medium=member_desktop&rcm=ACoAAEEevNQBbSo_0qR94cDXs6nn3sFmYrx7G70)

## code
- trazer o banco existente para o schema -> db pool
ou
- mapear os objetos, entidades no schema e depois criar o banco -> comando migration que gera o sql

async
await

