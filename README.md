# lista_de_contatos
# Gerenciador de Contatos

Um sistema simples de gerenciamento de contatos desenvolvido em C, que permite cadastrar, consultar, editar, listar e excluir contatos por meio de uma interface de terminal.

O projeto foi desenvolvido como um exercício de programação, com o objetivo de praticar conceitos fundamentais da linguagem C, manipulação de dados e operações com arquivos.

## Funcionalidades

- **Cadastrar contatos:** adicionar novos contatos com nome, telefone e e-mail.
- **Listar contatos:** visualizar todos os contatos cadastrados.
- **Consultar contatos:** buscar contatos pelo nome.
- **Editar contatos:** atualizar as informações de um contato existente.
- **Excluir contatos:** remover contatos da lista.
- **Armazenamento de dados:** salvar os contatos em um arquivo local, mantendo as informações disponíveis entre as execuções do programa.

## Tecnologias utilizadas

- Linguagem C
- Bibliotecas padrão da linguagem C (`stdio.h`, `stdlib.h`, `string.h` e `stdbool.h`)
- Manipulação de arquivos para persistência de dados

## Como funciona

O programa apresenta um menu interativo que permite ao usuário escolher a operação desejada.

Cada contato possui três campos:

- Nome
- Telefone
- E-mail

O sistema permite armazenar até 250 contatos e utiliza um arquivo local chamado `contacts.ccf` para salvar as informações cadastradas.

## Como executar o projeto

### Pré-requisitos

É necessário ter um compilador de C instalado, como o GCC.

### Executando o programa

1. Clone o repositório:

   ```bash
   git clone https://github.com/aryy007/lista_de_contatos.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd lista_de_contatos
   ```

3. Compile o código-fonte:

   ```bash
   gcc contacts_control.cpp -o contact_manager
   ```

4. Execute o programa:

   ```bash
   ./contact_manager
   ```

   No Windows, execute:

   ```bash
   contact_manager.exe
   ```

## Conceitos praticados

Durante o desenvolvimento deste projeto, foram praticados:

- Estruturas (`struct`) e arrays.
- Funções e programação modular.
- Manipulação de arquivos e persistência de dados.
- Manipulação e comparação de strings.
- Estruturas condicionais e de repetição.
- Operações CRUD (Criar, Consultar, Atualizar e Excluir).

## Melhorias futuras

- Aprimorar a validação de entradas e o tratamento de erros.
- Permitir buscas mais flexíveis por nome.
- Melhorar a interface do usuário.
- Implementar ordenação de contatos e identificação de duplicatas.

---

Desenvolvido por **Ayra Rodrigues Camelo** como parte dos meus estudos em Engenharia de Software.
