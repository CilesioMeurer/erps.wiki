# Gerar Mensalidade

## DESCRIÇÃO

Gerar boleto da mensalidade.

## ATORES

1. Secretaria.
2. Aluno.

## PRÉ-CONDIÇÕES

1. [Aluno matriculado](Cadastrar-Aluno)

## FLUXO PRINCIPAL

1. Usuário acessa o emissor de boletos.
2. Sistema exibe os boletos a serem gerados e os que foram pagos anteriormente.
3. Usuário seleciona a opção "GERAR BOLETO".
4. Sistema exibe a tela o boleto emitido, com os seguintes campos: NOME, TURNO, CURSO, VALOR, CONDIÇÕES DE TAXAS E JUROS (Caso de vencimento do boleto).
5. Usuário preenche todos os campos e clica em "EMITIR".
6. O usuário clica em "EMITIR".
7. Sistema exibe mensagem de sucesso "Mensalidade gerada com SUCESSO".

## FLUXOS ALTERNATIVOS

## ESTRUTURAS DE DADOS
### (GERAR MENSALIDADE)

1. Nome do Pagador.
2. Valor a pagar.
3. Método de pagamento.

## REGRAS DE NEGÓCIO

**(R1)** Gerar Segunda

* Gera a segunda via de boleto.

**(R2)** Boleto Vencido

* Gera um novo boleto com os juros adicionados ao valor total do mês.