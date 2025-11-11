# 💙 ApoioJá

> 🕊️ Um espaço seguro, anônimo e acolhedor para registrar denúncias e pedir ajuda.  
> Projeto acadêmico desenvolvido com **Flask + SQLite + HTML/CSS/JS**.

---

## 📘 Sobre o Projeto

O **ApoioJá** é uma aplicação web criada com foco em **acolhimento, privacidade e usabilidade**.  
Seu objetivo é oferecer um ambiente digital simples, onde pessoas possam **fazer denúncias de forma anônima**, sem armazenar informações pessoais ou expor seus dados.

A aplicação segue uma arquitetura **monolítica modular**, ideal para projetos de integração acadêmica e extensão.

---

## 🧱 Arquitetura do Sistema

```
Frontend (HTML + CSS + JS)
        ↓
Flask (Rotas e Controladores)
        ↓
Camada de Modelos (SQLAlchemy)
        ↓
Banco de Dados SQLite (apoioja.db)
```

📂 Estrutura de diretórios:
```
apoioja/
│
├── app/
│   ├── __init__.py
│   ├── routes.py
│   ├── models.py
│   ├── static/
│   │   ├── style.css
│   │   └── (imagens e ícones)
│   └── templates/
│       ├── index.html
│       └── denuncia.html
│
├── run.py
├── requirements.txt
└── apoioja.db
```

---

## ⚙️ Tecnologias Utilizadas

| Camada | Tecnologia |
|:--|:--|
| Backend | Flask, Flask-SQLAlchemy, Flask-CORS |
| Banco de Dados | SQLite |
| Frontend | HTML5, CSS3, JavaScript |
| Estilo | Design minimalista com tons suaves de azul |
| Segurança | Modo Silêncio (panic button) e armazenamento anônimo |

---

## 🚀 Como Executar o Projeto Localmente

### 🔧 1. Clonar o repositório
```bash
git clone https://github.com/SEU-USUARIO/apoioja.git
cd apoioja
```

### 🧩 2. Criar e ativar o ambiente virtual
**No PowerShell (Windows):**
```bash
python -m venv venv
venv\Scripts\activate
```

**No Git Bash / Linux / Mac:**
```bash
python -m venv venv
source venv/Scripts/activate
```

### 📦 3. Instalar dependências
```bash
pip install -r requirements.txt
```

### ▶️ 4. Rodar o servidor Flask
```bash
python run.py
```

### 🌐 5. Acessar no navegador
```
http://localhost:5000
```

---

## 🧮 Estrutura do Banco de Dados

O banco **apoioja.db** é criado automaticamente na primeira execução.

| Campo | Tipo | Descrição |
|:--|:--|:--|
| id | Integer (PK) | Identificador da denúncia |
| category | String(100) | Tipo da denúncia |
| description | Text | Descrição do ocorrido |
| location | String(100) | Local relacionado |
| created_at | DateTime | Data e hora do registro |

---

## 🕵️‍♀️ Modo Silêncio

O **Modo Silêncio** é um recurso de **proteção imediata** do usuário.  
Ao ser acionado, ele:

- Limpa dados locais (`localStorage`, `sessionStorage`);
- Interrompe qualquer interação com o servidor;
- Redireciona o usuário instantaneamente para uma página neutra (como o Google).

🔹 Código JavaScript:
```js
function panicButton() {
  try {
    localStorage.clear();
    sessionStorage.clear();
  } catch (e) {}
  window.location.href = 'https://www.google.com';
}
```

---

## 🧠 Recursos do Sistema

✅ Envio de denúncias anônimas  
✅ Armazenamento automático no banco SQLite  
✅ Interface minimalista e responsiva  
✅ Botão de Modo Silêncio  
✅ Banco de dados integrado (`apoioja.db`)  
✅ Código limpo e modular  

---

## 📸 Capturas de Tela (opcional)
Adicione prints das páginas aqui para deixar o README mais visual:

```
📸 ./screenshots/home.png
📸 ./screenshots/denuncia.png
```

---

## 👨‍💻 Autor

**Ian Meirelles**  
📚 Projeto acadêmico — Fase 1  
💬 Desenvolvido com propósito de empatia, ética e responsabilidade digital.

---

## 🪪 Licença

Este projeto é de uso acadêmico e livre para fins educacionais.  
Você pode reutilizar o código conforme necessário, mantendo os devidos créditos.

---
