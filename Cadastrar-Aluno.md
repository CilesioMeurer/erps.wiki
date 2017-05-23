# Cadastrar Aluno

## DESCRIÇÃO

1. Efetuar o cadastro do aluno no sistema.

## ATORES

1. Funcionário da Secretaria

## PRÉ-CONDIÇÕES

1. Ter um responsável

## FLUXO PRINCIPAL

1. O Usuário acessa o cadastro de alunos.
2. Sistema exibe os alunos já cadastrados.
3. Usuário seleciona a opção "INCLUIR"
4. Sistema exibe a tela de cadastro de alunos com os campos: NOME, TURNO, CURSO, ANO, DISCIPLINA.
5. O usuário preenche todos os campos.
6. O usuário clica em "SALVAR".
7. O sistema valida as informações de acordo com as regras: RN1, RN2.
8. Sistema exibe mensagem de sucesso "Aluno cadastrado feito com sucesso".

## FLUXOS ALTERNATIVOS

**O nome do aluno pode ser publicado**

1. Sistema valida regra de negocio RN1.

## ESTRUTURAS DE DADOS

### (ALUNO)

1. Nome
2. Curso
3. Disciplina
4. Ano Letivo
5. Endereço
6. RG
7. CPF
8. Telefone

## REGRAS DE NEGÓCIO

**(R1)** Validar o nome da aluno

1. O sistema deve permitir o cadastro de alunos com um nome já existente se eles tiverem uma matrícula diferente.