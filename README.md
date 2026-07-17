# Álbum da Copa do Mundo Tech - Alura

Álbum digital interativo inspirado na Copa do Mundo, com figurinhas de 30 personalidades e conceitos do mundo da tecnologia. Simula a experiência de colecionar e visualizar um álbum de figurinhas de forma digital, com efeito realista de virar página.

## Funcionalidades

- **Álbum interativo** com efeito de virar página (St.PageFlip) via mouse, toque ou teclado
- **30 figurinhas** carregadas dinamicamente via API FastAPI
- **Navegação** por botões Anterior/Próximo e teclas ← →
- **Efeito sonoro** de virar página sintetizado via Web Audio API (ativável/desativável)
- **Design responsivo** adaptável para desktop e mobile
- **API REST** com CORS configurado para servir as figurinhas e suas imagens

## Estrutura do Projeto

```
├── index.html        # Estrutura do álbum com 8 páginas (capa, 6 de conteúdo, contracapa)
├── style.css         # Estilos, animações glitch, layout responsivo
├── app.js            # Lógica do álbum: PageFlip, drag, som, navegação e integração com API
├── main.py           # Backend FastAPI: endpoints /figurinhas e /figurinhas/{id}/imagem
└── figurinhas/       # 30 imagens das personalidades tech
```

## Páginas do Álbum

| Página | Tema                        | Figurinhas |
|--------|-----------------------------|------------|
| Capa   | —                           | —          |
| 1      | Pioneiros da IA             | #01 – #05  |
| 2      | Arquitetos do Python        | #06 – #10  |
| 3      | Arquitetos de Banco de Dados| #11 – #15  |
| 4      | Sistemas Operacionais       | #16 – #20  |
| 5      | Devs do Brasil Vol. 1       | #21 – #25  |
| 6      | Devs do Brasil Vol. 2       | #26 – #30  |
| Contra | —                           | —          |

## Pré-requisitos

- Python 3.10+
- pip

## Como Inicializar o Projeto

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

### 2. Instale as dependências Python

```bash
pip install fastapi uvicorn
```

### 3. Inicie o backend (API)

```bash
uvicorn main:app --reload
```

A API ficará disponível em `http://localhost:8000`.

### 4. Inicie o servidor do frontend

Em outro terminal, na mesma pasta:

```bash
python -m http.server 3000
```

O álbum ficará disponível em `http://localhost:3000`.

### 5. Acesse no browser

```
http://localhost:3000
```

> O frontend detecta automaticamente o ambiente. Localmente usa `http://localhost:8000`. Em ambientes como GitHub Codespaces, adapta a URL da API automaticamente.

## Endpoints da API

| Método | Rota                        | Descrição                          |
|--------|-----------------------------|------------------------------------|
| GET    | `/figurinhas`               | Retorna a lista completa das 30 figurinhas |
| GET    | `/figurinhas/{id}/imagem`   | Retorna a imagem da figurinha pelo ID |

### Exemplo de resposta — `GET /figurinhas`

```json
[
  { "id": 1, "nome": "Alan Turing", "categoria": "IA", "imagem_url": "/figurinhas/1/imagem" },
  { "id": 2, "nome": "John McCarthy", "categoria": "IA", "imagem_url": "/figurinhas/2/imagem" }
]
```

## Tecnologias Utilizadas

- **Frontend:** HTML5, CSS3, JavaScript (ES6+), Web Audio API
- **Biblioteca de página:** [St.PageFlip](https://github.com/Nodlik/StPageFlip) v2.0.7
- **Backend:** Python, FastAPI, Uvicorn
- **Fontes:** Google Fonts (Inter, Outfit)

---

Projeto desenvolvido durante a **Imersão Julho 2026 — Alura**.
