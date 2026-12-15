<h1 align="center">Adoção de IA</h1>
<p align="center"><i>Uma plataforma que mede o quanto uma empresa está pronta para adotar inteligência artificial e diz o que fazer primeiro</i></p>

<p align="center">
  <img src="docs/banner.png" alt="Página inicial do Adoção de IA, com a Ada, a IA do sistema, e um exemplo de resultado com o índice geral e a nota de cada dimensão" width="100%">
</p>

<p align="center">
  <a href="https://analisedeia.duckdns.org/"><b>🔗 Acessar o Adoção de IA</b></a>
</p>

---

## 📌 Sobre o projeto

O **Adoção de IA** é o **Trabalho de Conclusão de Curso** do nosso grupo em **Engenharia de Software** na **Universidade São Judas Tadeu** (2026), orientado pelo professor **Nelson Aguiar**.

Muitas empresas querem usar inteligência artificial, mas não sabem se têm o que é preciso para isso: dados organizados, gente preparada, infraestrutura e uma estratégia clara. A proposta do TCC foi criar um **modelo de prontidão organizacional para IA** baseado em pesquisa científica e transformar esse modelo em um sistema que qualquer empresa possa usar.

A empresa responde a um questionário e recebe uma nota de 0 a 100 em cada uma das **cinco dimensões** do modelo:

- **Tecnologia**
- **Organização**
- **Dados**
- **Conhecimento**
- **Estratégia**

As dimensões reúnem **19 fatores de prontidão**, que saíram de uma revisão da literatura com **35 estudos** e foram validados por especialistas. O modelo é **aberto e gratuito**, e qualquer organização pode fazer o diagnóstico na plataforma.

O sistema tem:

- **Cadastro da empresa** e entrada com e-mail e senha ou com a **conta Google**
- **Questionário** que salva as respostas sozinho, para continuar depois de onde parou
- **Resultado** com o índice geral, a nota de cada dimensão e um explorador para ver cada fator em detalhe
- **Análise com IA**: a **Ada**, a IA do sistema, lê as respostas abertas levando em conta o contexto da empresa e monta um **plano de ação** com o que fazer primeiro
- **Relatório em PDF** com a avaliação completa
- **Acompanhamento**, que compara uma avaliação com as anteriores e mostra o que melhorou ou piorou
- **Painel administrativo** para gerenciar as versões do questionário e o catálogo de recomendações
- **Tema claro e escuro**

> ℹ️ **A IA roda localmente:** a análise usa um modelo de linguagem aberto (Gemma 3) rodando com o [Ollama](https://ollama.com/), no próprio servidor. As respostas das empresas não são enviadas para serviços de IA de terceiros.

## 🔬 A pesquisa por trás do sistema

O modelo de prontidão não foi inventado do zero. O grupo fez uma **revisão estruturada da literatura** e chegou aos fatores que mais pesam na adoção de IA pelas empresas. Depois, os itens do questionário passaram por uma **validação de conteúdo com especialistas**, que avaliaram se cada pergunta era relevante e clara.

Essa pesquisa virou um **artigo publicado na revista ARACÊ**: [*Modelo de prontidão organizacional para IA*](https://revistaarace.com.br/arace/pt_BR/article/view/9874).

## 🛠️ Tecnologias

- **Front-end:** React, TypeScript, Tailwind CSS, Vite e Recharts (gráficos)
- **Back-end:** Python, Django e Django REST Framework
- **Processamento em segundo plano:** Celery e Redis
- **Banco de dados:** PostgreSQL, com Row-Level Security para separar os dados de cada empresa
- **IA:** Ollama com o modelo Gemma 3
- **Relatórios em PDF:** WeasyPrint
- **Testes:** Vitest no front-end, testes do Django no back-end e Locust para teste de carga
- **Integração contínua:** GitHub Actions
- **Infraestrutura local:** Docker Compose

## ▶️ Como executar

### Online

É só acessar o [site do projeto](https://analisedeia.duckdns.org/), criar uma conta e responder o questionário.

### No computador

Você vai precisar do [Docker](https://www.docker.com/), do [Node.js](https://nodejs.org/) e do [Python 3.12](https://www.python.org/).

**1. Banco de dados e Redis.** Copie o arquivo `.env-example` para `.env`, preencha as variáveis e suba os serviços:

```bash
docker-compose up -d
```

**2. Back-end.** Na pasta `backend`:

```bash
python -m venv .venv
source .venv/bin/activate        # no Windows: .\.venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py criar_dados_exemplo --senha <escolha-uma-senha>
python manage.py runserver
```

**3. Front-end.** Na pasta `frontend`:

```bash
npm install
npm run dev
```

Depois, é só acessar `http://localhost:5173`.

> Para a análise com IA funcionar, também é preciso rodar o worker do Celery e ter o Ollama instalado. Sem eles, as notas e o plano de ação básico aparecem normalmente, mas a análise da Ada fica de fora. O passo a passo completo, incluindo a entrada com Google, está no [CONTRIBUTING.md](CONTRIBUTING.md).

### Testes

```bash
cd backend && python manage.py test     # precisa do PostgreSQL rodando
cd frontend && npm test
```

## 👤 Minha participação

Ajudei no desenvolvimento do **front-end** e na **documentação** do projeto, e fiz sozinho o **formulário de validação** que os especialistas responderam para avaliar o questionário.

## 🔗 Links do projeto

- **[Site do projeto](https://analisedeia.duckdns.org/):** o sistema publicado e funcionando, onde dá para criar uma conta e fazer a avaliação da sua empresa.
- **[Artigo na revista ARACÊ](https://revistaarace.com.br/arace/pt_BR/article/view/9874):** o artigo científico *Modelo de prontidão organizacional para IA*, publicado em 2026, que descreve a revisão da literatura, as dimensões e os fatores do modelo e a validação com especialistas.
- **[Post no LinkedIn](https://www.linkedin.com/posts/felipe-carvalho-amaral-572377328_engenhariadesoftware-inteligenciaartificial-ugcPost-7536576621194088449-QFGN/):** a publicação do Felipe, colega do grupo, contando como unimos a pesquisa acadêmica com o desenvolvimento do sistema, com prints da plataforma e os links para o site e para o artigo.
- **[Formulário de validação de conteúdo](https://docs.google.com/forms/d/e/1FAIpQLScR65Bg5sYOrZ1NC5KfAg5rFe2ehWYq8KSoFbjzqVyAdxSMrw/viewform):** o formulário que eu criei para os especialistas avaliarem o questionário. Cada afirmação foi avaliada pela relevância, numa escala de 1 a 4, e classificada como essencial, útil ou desnecessária. Foi com essas respostas que o grupo revisou os itens do modelo.

## 👥 Equipe

| Integrante | GitHub |
|---|---|
| Arthur Gomes Paião | ━━━━━ |
| Felipe Carvalho Amaral | ━━━━━ |
| Geovane dos Santos Martins | [@GeovanedosSantos](https://github.com/GeovanedosSantos) |
| Gustavo Alexandre Ruckert | ━━━━━ |
| José Luis da Costa Junior | [@ReddyMaine](https://github.com/ReddyMaine) |
| Leonardo Hossokawa de Oliveira | ━━━━━ |
| Luccas Alberto Geraldes Andrade | [@luccas03x](https://github.com/luccas03x) |
| Nathan Silva Barreto | ━━━━━ |

**Orientador:** Prof. Nelson Aguiar

O repositório original do grupo está em [GeovanedosSantos/analise-adocao-de-ia](https://github.com/GeovanedosSantos/analise-adocao-de-ia).
