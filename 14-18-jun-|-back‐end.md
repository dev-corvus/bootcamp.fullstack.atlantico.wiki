# 14/06 introdução ao desenvolvimento back-end
# 18/06 primsa orm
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
