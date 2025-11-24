Este projeto é um exercício simples de faculdade desenvolvido para treinar o conteúdo de Java utilizando o padrão MVC (Model-View-Controller). O objetivo foi criar um sistema desktop funcional que permita cadastrar, listar e pesquisar produtos sustentáveis, consolidando conceitos fundamentais de organização de código, separação de responsabilidades e interação com interface gráfica Swing.

Model:
Contém a classe Produto, que representa os produtos com atributos id, nome, categoria e preço, e a classe ProdutoModel, responsável por armazenar os produtos em uma lista e fornecer métodos para adicionar, listar e buscar produtos por nome.

View:
Implementada com Java Swing (ProdutoView), apresenta campos para inserir nome, categoria (ComboBox) e preço, botões para cadastrar e pesquisar, e uma área de texto para listar os produtos cadastrados. A interface é simples e direta, adequada para fins didáticos.

Controller:
A classe ProdutoController gerencia os eventos da interface, valida os dados inseridos pelo usuário, envia os produtos ao Model e atualiza a lista exibida na View. Dessa forma, mantém a separação de responsabilidades característica do padrão MVC.

Main:
A classe Main apenas inicializa o Model, a View e o Controller, fazendo a aplicação funcionar de forma integrada.

Este exercício permite ao estudante praticar o padrão MVC, a manipulação de listas e objetos em Java, além de trabalhar com eventos e componentes Swing, fornecendo uma base sólida para projetos mais complexos em programação orientada a objetos.

<img width="608" height="636" alt="Captura de tela 2025-11-24 125209" src="https://github.com/user-attachments/assets/30fcfd5d-d217-48b4-897d-47e8926b85db" />

<img width="606" height="648" alt="image" src="https://github.com/user-attachments/assets/2134a3fe-8257-448b-a166-84a73158ebc4" />



