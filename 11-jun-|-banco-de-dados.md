# 11/06 modelagem de banco de dados
## dado x informação x conhecimento
![image](https://github.com/user-attachments/assets/5de42324-0e35-4cf1-a814-ba17f61e481b)

***
## sgbd - sistema de gerenciamento de banco de dados (dbms)
![image](https://github.com/user-attachments/assets/0b671979-f6d8-43b9-bc0a-674e9789b492)

***
### sgbd relacional x nosql
![image.png](attachment:65b5d9a3-13ae-41e9-a8df-e21d70a716de:image.png)
- dba - admnistrador de banco de dados

## modelagem de dados relacional
### entity is a real-world object or concept about which data is stored: a customer, product, or order.
- **Entidades fortes**: que existem independentemente;
- **Entidades fracas**: que dependem de outras para existir e não têm atributos próprios de identificação;
- **Entidades associativas**: usadas para conectar entidades a relacionamentos.

### attributes are characteristics of an entity that describe it: customer's name, email, or address
- **Atributo Simples**: São indivisíveis, como o CPF, que não pode ser dividido em partes menores.
- **Atributo Composto**: Podem ser subdivididos em partes menores, como o endereço, que inclui cidade, estado, rua e CEP.
- **Atributo Multivalorado**: Podem ter um ou vários valores associados, como o telefone de um cliente, que pode ter um ou mais números.
- **Atributo Derivado**: Dependem de outro atributo ou entidade para existir, como a idade, que é derivada da data de nascimento.
- **Atributo Chave**: Utilizado para identificar exclusivamente uma entidade, como o CPF, que é único para cada pessoa.

### relationships are associations between two or more entities: customer placing an order or an order containing products
- **Relacionamento de UM PARA UM (1:1)**: Onde uma entidade está diretamente associada a apenas uma ocorrência de outra entidade.
- **Relacionamento de UM PARA MUITOS (1:N)**: Aqui, uma entidade está associada a várias ocorrências de outra entidade, enquanto esta última pode estar associada a apenas uma ocorrência da primeira.
- **Relacionamento de MUITOS PARA MUITOS (N:N)**: Ambas as entidades podem se associar a várias ocorrências uma da outra.

### modelos
- **Modelo Conceitual**: É uma representação abstrata dos requisitos de negócios e das relações entre os dados. É independente de qualquer tecnologia de banco de dados específica e foca nos requisitos do usuário.
- **Modelo Lógico**: Representa como os dados serão armazenados em um banco de dados específico. Ele inclui tabelas, colunas, chaves primárias e estrangeiras, e outros elementos específicos do SGBD escolhido.
- **Modelo Físico**: Refere-se à implementação real do modelo lógico em um SGBD específico. Inclui detalhes como tipos de dados, índices e restrições de integridade.

### dinamica - problematica vendas em uma loja de varejo
![image.png](attachment:e0e6305b-af96-477d-b4e0-f4a08c025176:image.png)
![ChatGPT Image Jun 12, 2025, 02_13_50 PM.png](attachment:b16391d7-5ec5-4dfd-91f6-e9a56c51c707:ChatGPT_Image_Jun_12_2025_02_13_50_PM.png)

### tipos de dados
![image.png](attachment:0d426795-e197-4e38-917a-8f7cb4ba925d:image.png)

***

### ddl x dml
![image.png](attachment:d34fc54b-c3f3-4359-9310-e4c241220dad:image.png)