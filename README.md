# 💰 FinBot – Seu Assistente Financeiro Inteligente

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-green)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.95%2B-green)
![OpenAI](https://img.shields.io/badge/OpenAI-API-red)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15%2B-blue)
![React](https://img.shields.io/badge/React-18%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

Bem-vindo ao **FinBot**! Este projeto é um assistente conversacional com IA generativa focado em **educação financeira** e **suporte personalizado**. Desenvolvido como parte de um desafio prático, ele combina o poder da API da OpenAI com uma base de conhecimento estruturada e simulações financeiras para oferecer uma experiência rica, segura e didática.

---

## 📖 Sobre o Projeto

O FinBot nasceu da necessidade de democratizar o acesso a informações financeiras de qualidade, de forma interativa e personalizada. Ele não apenas responde perguntas, mas também **simula cenários** (juros compostos, rentabilidade, parcelamentos) e **adapta suas respostas** ao perfil e objetivos do usuário, graças à persistência de contexto.

### Objetivos principais:
- Responder dúvidas sobre produtos financeiros (CDB, LCI, ações, Tesouro Direto, etc.) com linguagem clara.
- Realizar simulações financeiras demonstrativas (ex.: "Quanto renderia R$ 1.000 em 12 meses a 0,5% ao mês?").
- Explicar termos técnicos de forma acessível.
- Manter histórico da conversa para oferecer respostas personalizadas.
- Reforçar boas práticas de segurança (não solicitar dados sensíveis).

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
|----------------|-----------|
| **FAQ Inteligente** | Respostas contextuais usando busca semântica (embeddings) + GPT para refinar. |
| **Simulações Financeiras** | Cálculos de juros compostos, rentabilidade, valor futuro, parcelamentos (funções Python dedicadas). |
| **Explicações Didáticas** | Glossário integrado e descrições de produtos com exemplos do dia a dia. |
| **Persistência de Contexto** | O bot lembra informações da conversa (ex.: perfil de risco, objetivos) para personalizar interações futuras. |
| **Alertas de Segurança** | Mensagens automáticas lembrando que o assistente não pede senhas ou dados bancários. |

---

## 🛠️ Tecnologias Utilizadas

### Backend
- **Python 3.10+**
- **FastAPI** – Framework web assíncrono para criação da API.
- **SQLAlchemy** – ORM para interação com o banco de dados.
- **pgvector** – Extensão do PostgreSQL para busca por similaridade de embeddings.
- **OpenAI API** – Modelos GPT (gpt-3.5-turbo/gpt-4) para geração de respostas.
- **Pydantic** – Validação de dados e schemas.
- **Uvicorn** – Servidor ASGI.

### Frontend
- **React 18+** – Biblioteca para construção da interface.
- **Axios** – Consumo da API REST.
- **CSS Modules / Styled Components** – Estilização.
- **Socket.IO (opcional)** – Para chat em tempo real.

### Banco de Dados
- **PostgreSQL 15+** – Banco relacional.
- **pgvector** – Armazenamento e consulta de embeddings.

### Infraestrutura e Ferramentas
- **Docker** – Containerização (opcional).
- **Git** – Controle de versão.
- **pytest** – Testes automatizados.
- **Pre-commit hooks** – Qualidade de código.

---

## 📁 Estrutura do Repositório

finbot/
├── backend/ # Código do servidor Python
│ ├── app/ # Módulos principais
│ │ ├── api/ # Rotas e endpoints
│ │ ├── core/ # Configurações e segurança
│ │ ├── models/ # Modelos SQLAlchemy e schemas Pydantic
│ │ ├── services/ # Lógica de negócio (OpenAI, cálculos, base de conhecimento)
│ │ └── utils/ # Funções auxiliares
│ ├── scripts/ # Scripts utilitários (seed, geração de embeddings)
│ ├── tests/ # Testes automatizados
│ └── requirements.txt # Dependências Python
├── frontend/ # Código do cliente React
│ ├── public/ # Arquivos estáticos
│ ├── src/ # Componentes, serviços e estilos
│ └── package.json # Dependências Node
├── database/ # Scripts SQL e migrações
│ ├── migrations/ # Arquivos .sql versionados
│ └── README.md # Instruções do banco
├── docs/ # Documentação detalhada das etapas do desafio
│ ├── etapa1_documentacao.md
│ ├── etapa2_base_conhecimento.md
│ ├── etapa3_prompts.md
│ ├── etapa4_aplicacao.md
│ ├── etapa5_metricas.md
│ └── etapa6_pitch.md
├── notebooks/ # Jupyter notebooks para experimentação
├── .env.example # Exemplo de variáveis de ambiente
├── .gitignore # Arquivos ignorados pelo Git
├── LICENSE # Licença MIT
└── README.md # Você está aqui!




## 🚀 Como executar o projeto localmente

### Pré-requisitos

- Python 3.10 ou superior
- Node.js 18+ e npm
- PostgreSQL 15+ com a extensão `pgvector` instalada ([instruções](https://github.com/pgvector/pgvector))
- Conta na [OpenAI](https://platform.openai.com/) com chave de API

### Passo a passo

1. **Clone o repositório**
   ```bash
   git clone https://github.com/seu-usuario/finbot-assistente-financeiro.git
   cd finbot-assistente-financeiro


  ## Configure o banco de dados
psql -U seu_usuario -d finbot_db -f database/migrations/001_create_tables.sql
psql -U seu_usuario -d finbot_db -f database/migrations/002_enable_pgvector.sql

🤝 Contribuição
Contribuições são bem-vindas! Se você quiser melhorar o FinBot, siga os passos:

Faça um fork do projeto

Crie uma branch para sua feature (git checkout -b feature/nova-funcionalidade)

Commit suas mudanças (git commit -m 'Adiciona nova funcionalidade')

Faça push para a branch (git push origin feature/nova-funcionalidade)

Abra um Pull Request

Por favor, certifique-se de que os testes passam e de que a documentação foi atualizada.

📄 Licença
Este projeto está licenciado sob a licença MIT – veja o arquivo LICENSE para mais detalhes.

✨ Autores
Igor Fransa – @fransaigor

🙏 Agradecimentos
OpenAI pela API incrível

FastAPI pela facilidade no desenvolvimento

React pela flexibilidade no frontend

pgvector pela busca semântica no PostgreSQL

Nota: Este assistente é apenas para fins educacionais e de demonstração. Não fornece aconselhamento financeiro profissional. Consulte sempre um especialista antes de tomar decisões de investimento.
