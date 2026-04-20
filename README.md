# CRUD Django - Gerenciador de Tarefas

> ⚠️ Este projeto foi desenvolvido exclusivamente para fins de estudo e prática,
> como parte do meu aprendizado em Python e Django. Não representa um projeto profissional.
>
> ## 🎯 Objetivo

Projeto desenvolvido para praticar os conceitos básicos do Django, 
como models, views, templates, urls e operações CRUD.

## 📋 Funcionalidades

- Adicionar tarefas
- Editar tarefas
- Remover tarefas
- Listagem de todas as tarefas

## 🛠️ Tecnologias Utilizadas

- Python
- Django
- SQLite
- HTML

## 📦 Como rodar o projeto

1. Clone o repositório:
```bash
git clone https://github.com/julmaldonado93/crud-django-tarefas.git
```

2. Crie e ative o ambiente virtual:
```bash
python -m venv .venv
.venv\Scripts\activate
```

3. Instale as dependências:
```bash
pip install django
```

4. Rode as migrações:
```bash
python manage.py migrate
```

5. Inicie o servidor:
```bash
python manage.py runserver
```

6. Acesse no navegador:
```
http://127.0.0.1:8000/tarefas/
```

## 📌 Modelo de Dados

| Campo | Tipo | Descrição |
|-------|------|-----------|
| nome | CharField | Nome da tarefa |
| descricao | TextField | Detalhes da tarefa (opcional) |
| completo | BooleanField | Status da tarefa (True/False) |
| data_criacao | DateTimeField | Gerada automaticamente |

