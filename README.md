Kendo-Plataforma Interativa de Educação Física

Aplicação web desenvolvido para um trabalho escolar de Educação Física sobre kendo, transformada num sistema web completo com autenticação, base de dados relacional e API REST para aplicar conceitos reais de desenvolvimento Back-end.

Funcionalidades e Arquitetura

API & Servidor: Construído com FastAPI e Uvicorn 
Autenticação e Segurança:Sistema de registro/login  utilizando tokens JWT (`PyJWT`) e encriptação de palavras-passe com Bcrypt
Persistência de Dados:Mapeamento objeto-relacional (ORM) com SQLAlchemy, suportando SQLite em ambiente local (`kendo.db`) e PostgreSQL (`psycopg2`) em produção.
Renderização Dinâmica:Páginas servidas através de Jinja2 Templates combinados com ficheiros estáticos (`static/`).

Tecnologias Utilizadas

Linguagem:Python3,JS,HTML,CSS
Back-end: FastAPI, Uvicorn, SQLAlchemy, Jinja2
Segurança:PyJWT, Bcrypt
Base de Dados:SQLite / PostgreSQL
Deploy: Render
link: site-ed-fisica-kendo.onrender.com 
o link esta disponível até dia 24/12/2026

Estrutura do Repositório

`main.py`: Ponto de entrada da aplicação, rotas da API e regras de negócio.
`kendo.db` / `misoes.json`: Base de dados local e estrutura das missões/conteúdos do sistema.
`templates/` & `static/`: Interface visual HTML/CSS/JS.
`requirements.txt`: Lista de dependências do projeto.

Como executar localmente
Clonar o repositório:
   bash
   git clone [https://github.com/gustavomachadoal5-sketch/site_ed.fisica_kendo.git](https://github.com/gustavomachadoal5-sketch/site_ed.fisica_kendo.git)
   cd site_ed.fisica_kendo
Criar e ativar o ambiente virtual:
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

Dependências em:
pip install -r requirements.txt

Iniciar servidor com:
uvicorn main:app --reload
