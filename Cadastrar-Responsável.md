# Cadastrar Responsável

## DESCRIÇÃO

Efetuar cadastro do responsável do aluno no sistema.

## ATORES

1. Secretaria

## PRÉ-CONDIÇÕES

1. Ter mais de 18 anos.

## FLUXO PRINCIPAL

1. Usuário acessa o cadastro de responsáveis.
2. Sistema exibe os responsáveis já cadastrados.
3. Usuário seleciona a opção "INCLUIR".
4. Sistema exibe a tela de cadastro de responsáveis com os campos: NOME, RG, CPF, IDADE, ALUNO RESPONSÁVEL.
5. O usuário preenche todos os campos.
6. O usuário clica em "SALVAR".
7. O sistema valida as informações de acordo com as regras: RN1.
8. Sistema exibe mensagem de sucesso "Responsável cadastrado feito com sucesso".

## FLUXOS ALTERNATIVOS

**Nome de responsável duplicado**

1. Sistema valida regra de negocio RN1.

## ESTRUTURAS DE DADOS

### (ALUNO)

1. NOME.
2. RG.
3. CPF.
4. IDADE.
5. ALUNO RESPONSÁVEL.

## REGRAS DE NEGÓCIO

**(R1)** Validar o nome do responsável

* O sistema deve permitir o cadastro de responsáveis com um nome já existente pois eles podem ser responsáveis por mais de um aluno.