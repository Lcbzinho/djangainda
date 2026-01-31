# djangainda

Este repositório foi inicializado com um projeto Django mínimo e o Django REST Framework já configurado com paginação global.

## Paginação DRF
A configuração está em `config/settings.py`:

- `DEFAULT_PAGINATION_CLASS`: `rest_framework.pagination.PageNumberPagination`
- `PAGE_SIZE`: `10`

Isso aplica paginação por número de página para todas as views DRF baseadas em listas.

## Rodando localmente
1. Crie o ambiente e instale dependências:

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

2. Aplique migrações e suba o servidor:

```bash
python manage.py migrate
python manage.py runserver
```

Você pode ajustar o `PAGE_SIZE` conforme necessidade no arquivo `config/settings.py`.
