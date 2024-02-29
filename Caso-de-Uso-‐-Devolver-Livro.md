Aluno: Murilo Carvalho Povoa
RA: 22.221.034-6
***
| CSU 001 | Devolver Livro |
| :---: | :---: |
| Atores | Aluno/Bibliotecário |
| Sumário | Após o período do aluguel ter encerrado, o aluno que realizou o empréstivo deverá ir até a biblioteca e fazer a devolução do livro |
| Pré-Condições | O Aluno deve ter alugado um livro |
| Pós-Condições | O Empréstimo é finalizado |

## Fluxo Principal
<PRE>
1. O Aluno se direciona até a biblioteca para devolver o livro
2. A Bibliotecária recebe o livro devolvido e verifica no sistema se a devolução está dentro do prazo.
3. Se a devolução estiver dentro do prazo:
 3.1 A Bibliotecária registra a devolução no sistema.
 3.2 O sistema atualiza o status do livro para disponível.
 3.3 O sistema encerra o empréstimo.
 3.4 A Bibliotecária confirma a finalização do empréstimo.
4. Fim do caso de uso
</PRE>

## Fluxo Alternativo 1
<PRE>
2a. Se a devolução estiver fora do prazo:
1. A Bibliotecária registra a devolução no sistema.
2. A Bibliotecária calcula e registra a multa, se aplicável.
3. O sistema atualiza o status do livro para disponível.
4. O sistema encerra o empréstimo.
5. A Bibliotecária informa ao aluno sobre a multa e confirma a finalização do empréstimo.
</PRE>

## Fluxo Alternativo 2
<PRE>
1. A Bibliotecária informa ao Aluno sobre as consequências de não pagar a multa, incluindo a impossibilidade de realizar novos empréstimos na biblioteca até que a multa seja quitada.
2. O Aluno confirma a compreensão das consequências.
3. A Bibliotecária registra a não quitação da multa no sistema.
4. O sistema bloqueia o cadastro do Aluno para novos empréstimos até que a multa seja paga.
5. Fim do caso de uso.
</PRE>