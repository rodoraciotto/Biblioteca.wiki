Aluno: Pedro Lucas Adorno
RA: 22.221.017-1
***
| CSU 00? | Cadastrar Livro |
| :---: | :---: |
| Atores | Bibliotecário |
| Sumário | Cadastra um novo livro no sistema da Biblioteca. |
| Pré-Condições | O bibliotecário tem acesso ao sistema de gerenciamento de biblioteca. |
| Pós-Condições | O livro é registrado no sistema e está disponível para consulta e empréstimo. |

## Fluxo Principal
<PRE>
1. O bibliotecário inicia o sistema de gerenciamento de biblioteca.
2. O bibliotecário seleciona a opção de "Cadastro de Livro".
3. O sistema exibe um formulário para inserção das informações do livro, como título, autor, editora, ISBN, categoria, resumo, capa.
4. O bibliotecário preenche os detalhes do livro no formulário.
5. O sistema valida os dados inseridos.
6. O sistema confirma o cadastro do livro.
7. O caso de uso é encerrado.
</PRE>

## Fluxo Alternativo 
<PRE>
Passo 5: Se houver informações obrigatórias faltantes ou dados inválidos

5.1 - O sistema exibirá uma mensagem de erro
5.2 - O sistema solicitará ao bibliotecário que corrija os dados.
5.3 - Retorna ao passo 5.

Passo 5: Se já existir o mesmo livro cadastrado. (As informações preenchidas são similares a um livro já cadastrado)

5.1 - O sistema exibirá uma mensagem de aviso, informando a existência de um cadastro já existente.
5.2 - O sistema exibirá a opção de aumentar a quantidade de livros já existente no sistema.
5.3 - O bibliotecário confirma o aumento.
5.4 - O caso de uso é encerrado
</PRE>

