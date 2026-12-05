# Assistente de Estudos LeetCode com LangChain

Projeto final da disciplina **Processamento de Linguagem Natural (2026-Q3, UFABC)**.

O notebook usa um corpus de **20 problemas do LeetCode**, obtido via API, para aplicar três técnicas de PLN com **LangChain** e um **LLM**:

- **Classificação de Textos** — prevê tags e dificuldade a partir do enunciado.
- **Similaridade de Textos** — recomenda problemas parecidos usando embeddings.
- **Perguntas e Respostas (RAG)** — responde perguntas sobre o corpus com citação das fontes.

## Estrutura

```text
.
├── projeto_pln_leetcode.ipynb
├── problems.json
├── requirements.txt
└── README.md
```

## Como executar

### Google Colab

1. Envie `projeto_pln_leetcode.ipynb` e `problems.json` para `/content/`.
2. Abra o notebook.
3. Configure `OPENAI_API_KEY` no ambiente, nos Secrets do Colab ou digite quando solicitado.
4. Execute **Runtime → Run all**.

### Local

```bash
pip install -r requirements.txt
jupyter notebook
```

Defina `OPENAI_API_KEY` antes de executar.

## O que o notebook faz

1. Carrega e valida o corpus.
2. Limpa o HTML dos enunciados, preservando expoentes (`10^4`) e identificadores (`nums`).
3. Classifica cada problema com saída estruturada (Pydantic) e compara com as tags oficiais usando **Jaccard** e acurácia de dificuldade.
4. Indexa os problemas com embeddings e implementa a função `recommend`.
5. Responde perguntas via RAG, citando os títulos usados como contexto e recusando quando não há informação suficiente.

## Exemplos de perguntas

- "Quais problemas usam Hash Table?"
- "Algum problema pede complexidade melhor que O(n^2)?"
- "Existe algum problema sobre árvores?"

## Limitações

- Corpus pequeno (20 problemas); os resultados são ilustrativos.
- As tags oficiais são multi-rótulo e nem sempre inequívocas.
- O modelo pode reconhecer problemas famosos; por isso o título é omitido da classificação.
- RAG reduz, mas não elimina, alucinações.

## Requisitos

- Python 3.10+
- LangChain 1.x
- Chave da OpenAI

## Observações

- O notebook não inclui saídas pré-executadas; os resultados são gerados na execução.
- O corpus fica em `problems.json`; o notebook não embute os enunciados.
- Nunca faça commit da chave `OPENAI_API_KEY`.

## Contexto acadêmico

Trabalho desenvolvido para a disciplina **Processamento de Linguagem Natural [2026-Q3]**, UFABC.
