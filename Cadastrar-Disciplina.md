# Cadastrar Disciplina

## Descrição

Efetuar o cadastro da disciplina no sistema.

## Atores

1. Secretária.

## Pré-Condição

1. Ter um professor qualificado disponível para a disciplina.

## Fluxo Principal

1. Usuário acessa Cadastrar Disciplina.
2. O sistema mostra as disciplinas que ele já esta cadastrado e logo abaixo exibe as disciplinas disponíveis para o cadastro.
3. O usuário seleciona a disciplina que tem interesse em cursar.
4. O usuário clica em "INCLUIR".
5. O sistema exibe uma tela de cadastro na disciplina, com os campos: PROFESSOR RESPONSÁVEL, NOME DA DISCIPLINA, CARGA HORARIA.
6. O usuário preenche todos os campos.
7. O usuário clica em "Salvar".
8. Sistema valida as informações de acordo com as regras: RN1, RN2.
9. Sistema exibe mensagem de sucesso "Disciplina Cadastrada feita com sucesso".

## Fluxos alternativos

**Nome Disciplina**

1. Sistema valida a regra de negocio RN1 e RN2.

## ESTRUTURAS DE DADOS

### (ALUNO)

1. PROFESSOR RESPONSÁVEL.
2. NOME DISCIPLINA.
3. CARGA HORARIA.

## REGRAS DE NEGÓCIO

**(R1)** Validar o nome do responsável

* O sistema não deve permitir o cadastro de disciplinas com um nome já existente mesmo tendo responsáveis diferentes.

**(R2)** Professores

* Professores diferentes podem dar aula da mesma disciplina.
