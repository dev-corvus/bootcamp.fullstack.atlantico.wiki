[Atividade 01 - Banco de Dados.pdf](https://github.com/user-attachments/files/20730538/1dccffbf81a4e7e6a53c56b7b355d05a.pdf)

***

# 1 - Desenvolva o Diagrama Entidade Relacionamento para as seguintes situações:
## 1.1 Um aluno realiza vários trabalhos. Um trabalho é realizado por um ou mais alunos.
![image](https://github.com/user-attachments/assets/e74cdba6-1ed2-44ac-842a-af05f8f539ae)

## 1.2 Um livro pode ser emprestado para vários membros, e um membro pode ter vários livros emprestados.
![image](https://github.com/user-attachments/assets/46950a40-6b6b-431d-9990-daa46acb739f)

## 1.3 Um médico atende a vários pacientes, enquanto cada paciente é atendido por um único médico.
![image](https://github.com/user-attachments/assets/65b86fac-c25c-4b35-9325-fb155f35bc05)

***

# 2 - Um berçário deseja informatizar suas operações. Quando um bebê nasce, algumas informações são armazenadas sobre ele, tais como: nome, data do nascimento, peso do nascimento, altura, a mãe deste bebê e o médico que fez seu parto. Para as mães, o berçário também deseja manter um controle, guardando informações como: nome, endereço, telefone e data de nascimento. Para os médicos, é importante saber: CRM, nome, telefone celular e especialidade.

## 2.1 Liste as entidades que você identificar no texto acima.
- bebê
- mãe
- médico

## 2.2 Liste os relacionamentos entre as entidades
- bebê nasceu de qual mãe
- qual médico realizou o parto de qual bebê

## 2.3 Crie o modelo Entidade Relacionamento.
![image](https://github.com/user-attachments/assets/0332bd3a-ae3c-49de-bc8a-cf27335d77bf)


***
# 3 - Elabore uma descrição em texto, em que você explica com todos os detalhes que conseguir observar no diagrama presente na imagem abaixo. Descreva as entidades, os relacionamentos, os atributos e todas as restrições que estão representados neste diagrama.
![image](https://github.com/user-attachments/assets/e196dada-dcfc-406d-8fe5-031f6631453e)

A entidade clientes composta pelo id do cliente, nome, CPF e telefone pode realizar uma ou mais matrículas na entidade planos de atributos: id do plano, nome, valor mensal e duração. Pode ser que o cliente nunca faça a matrícula, porém se fizer cada matrícula pertence a somente um cliente. Da mesma forma funciona com o plano, pode ser que o cliente nunca escolha o plano, mas se escolher cada plano deve pertencer a apenas um indivíduo. O plano pode possuir uma ou mais atividades com o nome e o id da atividade. Pode ser que o plano não possui uma atividade, mas se a atividade existir ela deve pertencer a um plano. Cada atividade ocorre uma vez em um ou mais de um horário e dia da semana.

# 4 - Crie uma base de dados chamada Biblioteca com as tabelas a seguir:
- Livros (ISBN, título, autor, ano_publicacao)
- Membros (ID_MEMBRO, nome, endereço, cidade)
- Empréstimos (ID_EMPRÉSTIMO, ISBN, ID_MEMBRO, data_empréstimo,
data_devolucao)

## Insira os seguintes registros:
LIVROS:
- (978-3-16-148410-0, "O Senhor dos Anéis", "J.R.R. Tolkien", 1954)
- (978-0-262-54143-2, "A Arte da Guerra", "Sun Tzu", 500 a.C.)
- (978-0-06-112008-4, "O Sol é Para Todos", "Harper Lee", 1960)

MEMBROS:
- (1, "ANA SILVA", "RUA DOS SONHOS", "SÃO PAULO")
- (2, "CARLOS PEREIRA", "AVENIDA LIBERDADE", "RIO DE JANEIRO")
- (3, "MARIA OLIVEIRA", "RUA DA PAZ", "NATAL")

EMPRÉSTIMOS:
- (1, 978-3-16-148410-0, 1, '2023-01-10', '2023-01-17')
- (2, 978-0-262-54143-2, 2, '2023-01-12', '2023-01-19')
- (3, 978-0-06-112008-4, 3, '2023-01-15', NULL)

## Crie queries SQL que respondam os cenários abaixo:
- a) Encontre o título dos livros que foram emprestados a membros de São Paulo.
`SELECT Livros.titulo`
`FROM Emprestimos`
`JOIN Membros ON Emprestimos.ID_MEMBRO = Membros.ID_MEMBRO`
`JOIN Livros ON Emprestimos.ISBN = Livros.ISBN`
`WHERE Membros.cidade = 'SÃO PAULO';`

- b) Encontre o número de empréstimos realizados por cada membro.
`SELECT COUNT(ID_EMPRÉSTIMO), nome`
`FROM Emprestimos`
`JOIN Membros ON Emprestimos.ID_MEMBRO = Membros.ID_MEMBRO`
`GROUP BY ID_MEMBRO;`

- c) Liste os membros que não devolveram livros até a data atual.
`SELECT nome`
`FROM Emprestimos`
`JOIN Membros ON Emprestimos.ID_MEMBRO = Membros.ID_MEMBRO`
`WHERE data_devolucao IS NULL;`

- d) Encontre quantos livros foram publicados antes do ano 2000.
`SELECT COUNT(livros), titulo`
`FROM Livros`
`WHERE ano_publicacao < 2000`

- e) Liste todos os livros que ainda não foram emprestados.
`SELECT L.titulo`
`FROM Livros L`
`LEFT JOIN Emprestimos E ON L.ISBN = E.ISBN`
`WHERE E.ISBN IS NULL;`

- f) Encontre o título do livro mais emprestado, ou seja, o que possui o maior número de empréstimos.
`SELECT ISBN, COUNT(*) AS total_emprestimos`
`FROM Emprestimos`
`GROUP BY ISBN;`