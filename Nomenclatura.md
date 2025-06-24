# 🧱 Conceitos Fundamentais
- Classe: Estrutura que define atributos (variáveis) e comportamentos (métodos) de um objeto.
Ex: class Pessoa { ... }

Objeto: Instância de uma classe, criada com new.
Ex: Pessoa p = new Pessoa();

Atributo: Característica da classe.
Ex: String nome;

Método: Comportamento da classe.
Ex: void falar() { ... }

Construtor: Inicializa o objeto. Tem o mesmo nome da classe.
Ex: public Pessoa(String nome) { ... }

Encapsulamento: Oculta os dados internos com private e acessa via métodos públicos (get e set).

Herança: Uma classe herda de outra.
Ex: class Aluno extends Pessoa { ... }

Polimorfismo: Um método pode ter diferentes comportamentos dependendo do contexto.

Abstração: Mostra apenas o necessário e oculta a complexidade.

Modificadores de Acesso:

public: acesso livre.

private: apenas na própria classe.

protected: acesso no mesmo pacote ou por herança.

this: Referência ao próprio objeto da classe.

Sobrecarga (Overload): Mesma função com parâmetros diferentes.

Sobrescrita (Override): Reescrita de um método herdado.


***

🧭 Padrão de Projeto MVC (Model-View-Controller)
Model: Representa os dados e a lógica.
Ex: classes como Aluno, Livro, Conta.

View: Interface com o usuário.
Ex: menus, telas de entrada (Swing, JavaFX ou console).

Controller: Intermedia as ações entre View e Model.
Ex: classe que recebe ações da interface e executa lógica.

✅ O padrão MVC facilita manutenção, organização e escalabilidade do sistema.


***

🎲​ Manipulação de Arquivos em Java



***

💾​ Estrutura de Projeto Java (com Visual Studio Code)