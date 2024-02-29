Aluno: Pedro Lucas Adorno
RA: 22.221.017-1
***
| CSU 00? | Renovar Empréstimo |
| :---: | :---: |
| Atores | Aluno |
| Sumário | Renovação do empréstimo efetuado pelo Aluno anteriormente. |
| Pré-Condições | O aluno deve ter um livro emprestado, o livro não pode estar reservado por outro aluno, o aluno não deve ter excedido o limite de renovações.|
| Pós-Condições | O livro é renovado por um período adicional. |

## Fluxo Principal
<PRE>
1. O aluno acessa o sistema de gerenciamento de biblioteca da faculdade.
2. O aluno navega até a opção de "Renovar Empréstimo".
3. O sistema solicita as credenciais do aluno (por exemplo, matrícula e senha).
4. O aluno insere suas credenciais.
5. O sistema exibe os livros atualmente emprestados pelo aluno.
6. O aluno seleciona o livro que deseja renovar.
7. O sistema verifica se o livro pode ser renovado (se não estiver reservado por outro aluno, se o aluno não excedeu o limite de renovações, etc.).
8. Se o livro puder ser renovado, o sistema estende o prazo de devolução do livro.
9. O sistema exibe a nova data de devolução ao aluno.
10. O caso de uso é encerrado.
</PRE>

## Fluxo Alternativo 
<PRE>
Passo 8: Se o livro não puder ser renovado (porque está reservado por outro aluno, por exemplo).

- 8.1 - sistema exibirá uma mensagem indicando que a renovação não é possível.
- 8.2 - O caso de uso é encerrado.
</PRE>

