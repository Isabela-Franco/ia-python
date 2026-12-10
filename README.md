# IA em Python — Chatbot com Sentence Transformers

Chatbot de terminal que entende mensagens em português usando embeddings e similaridade de cosseno. Ele classifica o que você escreve, responde de acordo com a categoria e guarda informações em uma memória persistente.

## Funcionalidades

- Classificação de mensagens usando embeddings (`SentenceTransformer`, modelo `all-MiniLM-L6-v2`).
- Respostas por categoria: saudação, despedida, agradecimento, estado e animal.
- Identificação de assunto e contexto da conversa (gatos, cachorros, coelhos, pizza, Minecraft).
- Memória persistente em `memoria.json`: aprende o seu nome, a sua comida favorita e o seu jogo favorito e responde depois (por exemplo, "qual é o meu nome?").
- Consulta e exclusão da memória ("o que você lembra de mim", "apagar memória").
- Encerra digitando `sair`.

## Tecnologias

- Python
- `sentence-transformers` — modelo `all-MiniLM-L6-v2`
- `scikit-learn` — similaridade de cosseno

## Estrutura

```text
ia.py            # Chatbot (ponto de entrada)
memoria.json     # Memória persistente do chatbot
requirements.txt # Dependências
```

## Como rodar

```bash
pip install -r requirements.txt
python ia.py
```

Na primeira execução, o modelo `all-MiniLM-L6-v2` é baixado (é preciso ter internet).

## Exemplo de uso

```text
Você: Oi
IA: Olá! Tudo bem?

Você: meu nome é Isabela
IA: (guarda o nome na memória)

Você: qual é o meu nome?
IA: (responde com o nome guardado)

Você: sair
```
