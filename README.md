# Projeto-de-controle-financeiro
Projeto criado na intenção das pessoas terem um controle sobre seus gastos e no que gastaram.





# Objetivo do Projeto

Desenvolver uma aplicação que permita ao usuário controlar suas movimentações financeiras, acompanhar receitas e despesas e futuramente visualizar relatórios para auxiliar na organização financeira.






# Funcionalidades

Implementadas

Cadastro de transações financeiras.

Registro de receitas e despesas.

Identificação por descrição, valor e categoria.

Consulta das transações cadastradas.



# Estrutura do Projeto
├── main.py


├── database.py


├── models.py


├── financeiro.db


├── frontend/
  ──index.html
  ── style.css
  ── script.js


└── README.md


# Como Executar

1. Pré-requisitos

Python 3.13 ou superior.

Visual Studio Code (opcional).

2. Instalar as dependências

pip install fastapi uvicorn pydantic

3. Executar o projeto

Na pasta principal do projeto, execute:

py -3.13 -m  / uvicorn main:app --reload

4. Acessar a aplicação

Servidor local:

http://127.0.0.1:8000

Documentação interativa da API:

http://127.0.0.1:8000/docs
