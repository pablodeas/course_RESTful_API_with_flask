# Planetary API

Uma API simples para gerenciar informações sobre planetas, desenvolvida com Flask.

## Funcionalidades

- **Autenticação JWT**: Login/registro de usuários com tokens de acesso
- **CRUD de Planetas**: Criar, listar, atualizar e remover planetas
- **Recuperação de Senha**: Envio de senha por email via Mailtrap
- **Banco de Dados**: SQLite com SQLAlchemy

## Tecnologias

- Flask
- SQLAlchemy
- JWT Extended
- Flask-Mail
- Marshmallow

## Configuração

1. Instale as dependências:
```bash
pip install flask flask-sqlalchemy flask-marshmallow marshmallow-sqlalchemy flask-jwt-extended flask-mail python-dotenv
```

2. Configure as variáveis de ambiente no arquivo `.env`:
```
MAIL_USERNAME=seu_usuario_mailtrap
MAIL_PASSWORD=sua_senha_mailtrap
```

3. Crie e popule o banco de dados:
```bash
flask db_create
flask db_seed
```

## Endpoints Principais

### Autenticação
- `POST /register` - Registrar novo usuário
- `POST /login` - Fazer login
- `GET /retrieve_password/<email>` - Recuperar senha

### Planetas
- `GET /planets` - Listar todos os planetas
- `GET /planet_details/<id>` - Detalhes de um planeta
- `POST /add_planet` - Adicionar planeta (requer JWT)
- `PUT /update_planet` - Atualizar planeta (requer JWT)
- `DELETE /remove_planet/<id>` - Remover planeta (requer JWT)

## Executar

```bash
python app.py
```

A API estará disponível em `http://localhost:5000`

## Dados de Teste

O comando `flask db_seed` cria:
- Usuário: `test@test.com` / `12345`
- Planetas: Mercúrio, Vênus e Terra