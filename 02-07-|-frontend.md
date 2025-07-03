# 02/07/2025
## react js
- biblioteca javascript de código aberto para criar interfaces
- desenvolvido pelo facebook
- fb, uber, netflix, twitter, airbnb utilizam

### conceitos
- componentes: reutilizar parte da interface
- estado (state) e propriedades (props): tudo é baseado nisso, propriedade é como um atributo e passar entre varios componentes, gerenciar estado do componente
- virtual DOM: vantagens do react - especie de arvore com a hierarquia, guarda historico e renderiza apenas o necessario
- JSX: extensão de sintaxe javascript, facilita a criação de componentes para criar dentro do html

### componentes de classe
formas tradicionais de definir componentes em react, com classes javascript caso uma empresa ainda possuir este tipo de estrutura
- componentDidMount: montado na tela
- componentDidUpdate: ciclo de atualizações conforme o uso
- componentWillUnmount: desmontado, sem renderizar
ex:
![image](https://github.com/user-attachments/assets/42cb3cf0-1a45-4050-9a6d-7459ef90b3e4)

### hooks
em vez de componente de class é uma função, ajuda com efeitos colaterias
- montagem: código dentro de useEffect() é executado como o componentDidMount()
- atualização
- desmontagem
ex:
![image](https://github.com/user-attachments/assets/33fc57c2-53b8-4b4f-b8d8-0c2ef9c33d85)
- simplicidade
- compartilhamento de logica: criar proprios hooks
- flexibilidade
principais
- useState
- useEffect
- useContext
- useReducer
- useCallback e useMemo
![image](https://github.com/user-attachments/assets/a442d782-cc17-446a-b1b1-ea56944dcf74)

tag englobando tudo, pode ser uma tag vazia, div ou fragment
![image](https://github.com/user-attachments/assets/ede17d67-0edb-4f6a-84c2-c9ec3a056d03)
