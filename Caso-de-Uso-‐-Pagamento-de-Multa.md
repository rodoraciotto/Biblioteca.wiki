Aluno: Murilo Carvalho Povoa
RA: 22.221.034-6
***
| CSU 002 | Pagamento de Multa |
| :---: | :---: |
| Atores | Aluno/Bibliotecário/Adquirente |
| Sumário | Caso o aluno tenha extrapolado o prazo de devolução, ele deverá pagar uma multa na devolução do livro. |
| Pré-Condições | O Aluno deve ter devolvido um livro fora do prazo e ter uma multa pendente |
| Pós-Condições | A multa é paga e registrada no sistema |

## Fluxo Principal
<PRE>
1. Após a devolução do livro fora do prazo, a Bibliotecária registra a multa no sistema.
2. A Bibliotecária informa ao Aluno sobre a multa a ser paga.
3. O Aluno decide efetuar o pagamento da multa na biblioteca.
4. O Aluno realiza o pagamento da multa na biblioteca.
5. A Bibliotecária registra o pagamento da multa no sistema.
6. Fim do caso de uso.
</PRE>

## Fluxo Alternativo 
<PRE>
3b. Se o Aluno decide que irá efetuar o pagamento da multa online:
1. O Aluno solicita informações sobre como efetuar o pagamento online.
2. A Bibliotecária fornece ao Aluno as instruções necessárias para efetuar o pagamento online.
3. O Aluno realiza o pagamento da multa online.
4. O Aluno informa à Bibliotecária que o pagamento foi realizado.
5. A Bibliotecária confirma o recebimento do pagamento no sistema.
6. Fim do caso de uso.
</PRE>

## Fluxo Alternativo 2
<PRE>
3c. Caso o aluno decida não pagar a multa.
4. A Bibliotecária informa ao Aluno sobre as consequências de não pagar a multa, incluindo a impossibilidade de realizar novos empréstimos na biblioteca até que a multa seja quitada.
5. O Aluno confirma a compreensão das consequências.
6. A Bibliotecária registra a não quitação da multa no sistema.
7. O sistema bloqueia o cadastro do Aluno para novos empréstimos até que a multa seja paga.
8. Fim do caso de uso.
</PRE>