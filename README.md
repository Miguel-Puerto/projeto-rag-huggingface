# Chatbot RAG com Hugging Face

## 1. Sobre o projeto

Este projeto consiste no desenvolvimento de um chatbot utilizando a técnica RAG (Retrieval-Augmented Generation), com Python e bibliotecas da plataforma Hugging Face.

A aplicação permite que o usuário faça perguntas e receba respostas com base em documentos previamente cadastrados. O sistema utiliza embeddings para localizar informações relevantes e um modelo de inteligência artificial para gerar as respostas.

## 2. Problema identificado

Modelos de inteligência artificial podem apresentar alucinações, ou seja, gerar informações incorretas ou sem fundamento, apresentando-as como verdadeiras.

Para reduzir esse problema, foi desenvolvida uma aplicação que consulta uma base de conhecimento antes de gerar suas respostas.

## 3. Solução desenvolvida

A solução utiliza a arquitetura RAG, que funciona em três etapas:

1. **Recuperação:** o sistema identifica os documentos mais relacionados à pergunta do usuário.
2. **Contextualização:** as informações recuperadas são utilizadas como contexto.
3. **Geração:** o modelo de linguagem utiliza esse contexto para elaborar uma resposta.

## 4. Tecnologias utilizadas

- Python
- Hugging Face Transformers
- Sentence Transformers
- Google Colab
- Modelo de embeddings: all-MiniLM-L6-v2
- Modelo de geração: FLAN-T5-base

## 5. Como executar

1. Acesse o Google Colab: https://colab.research.google.com/
2. Faça o upload do arquivo `chatbot_rag_huggingface.ipynb`.
3. Execute as células do notebook na ordem apresentada.
4. Aguarde o carregamento dos modelos e das bibliotecas.
5. Digite uma pergunta para interagir com o chatbot.

## 6. Estrutura do repositório

```text
projeto-rag-huggingface/
│
├── chatbot_rag_huggingface.ipynb
├── apresentacao_rag.pdf
└── README.md
```

## 7. Referências

- Hugging Face. Documentação Transformers. https://huggingface.co/docs/transformers/
- Sentence Transformers. Documentação oficial. https://www.sbert.net/
- LEWIS, Patrick et al. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. 2020. https://arxiv.org/abs/2005.11401
- BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD).

## 8. Integrantes

**Integrante:** [Insira seu nome completo]

---

Projeto acadêmico desenvolvido para a atividade de Inteligência Artificial do curso de Ciências da Computação.