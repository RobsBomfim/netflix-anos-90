<h1 align="center">🎬 Netflix: Explorando os Filmes dos Anos 1990</h1>

<p align="center">
  <img src="images/redpopcorn.jpg" width="400" alt="Netflix e pipoca">
</p>

<p align="center">
  <em>Uma análise exploratória de dados sobre o universo cinematográfico dos anos 90 na Netflix</em>
</p>

---

## 📖 Sobre o projeto

O que começou em 1997 como um serviço de aluguel de DVDs se tornou uma das maiores empresas de entretenimento e mídia do mundo: a **Netflix**. Este projeto usa um dataset com informações sobre filmes e séries do catálogo da Netflix para responder algumas perguntas específicas sobre os filmes lançados na década de 1990.

## ❓ Perguntas respondidas

1. Qual a duração de filme mais frequente entre os lançados nos anos 1990?
2. Quantos filmes de ação curtos (duração ≤ 90 min) foram lançados nessa década?

## 🛠️ Tecnologias utilizadas

- Python 3
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## 📂 Estrutura do repositório

```
Netflix_Projeto/
├── main.ipynb          # Notebook com a análise
├── netflix_data.csv    # Dataset utilizado
├── images/
│   └── redpopcorn.jpg  # Imagem usada no notebook
├── requirements.txt     # Dependências do projeto
└── README.md
```

## ▶️ Como executar

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/Netflix_Projeto.git
cd Netflix_Projeto

# Crie um ambiente virtual (opcional, mas recomendado)
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Instale as dependências
pip install -r requirements.txt

# Abra o notebook
jupyter notebook main.ipynb
```

## 📊 Dataset

O arquivo `netflix_data.csv` contém informações como título, diretor, elenco, país, ano de lançamento, duração e gênero de filmes e séries disponíveis na Netflix.

## 👤 Autor

Feito com 🍿 como projeto de estudo em análise de dados.
