# Chatbot RAG com Hugging Face

## 1. Sobre o projeto

Este projeto apresenta o desenvolvimento de um chatbot utilizando a técnica RAG (*Retrieval-Augmented Generation*), com Python e bibliotecas do ecossistema Hugging Face.

A aplicação permite que o usuário faça perguntas e receba respostas com base em documentos previamente cadastrados. Para isso, utiliza embeddings para identificar informações relevantes e um modelo de linguagem para gerar respostas a partir do conteúdo recuperado.

## 2. Problema identificado

Os modelos de Inteligência Artificial podem apresentar alucinações, situações em que geram informações incorretas, falsas ou sem fundamento, apresentando-as como verdadeiras.

Esse problema pode comprometer a confiabilidade das respostas fornecidas pelos sistemas de IA.

## 3. Solução desenvolvida

Para lidar com esse problema, foi desenvolvido um chatbot baseado na arquitetura RAG, que combina recuperação de informações e geração de texto.

O funcionamento ocorre em três etapas:

1. **Recuperação:** o sistema identifica os documentos mais relevantes para a pergunta do usuário por meio da similaridade entre embeddings.
2. **Contextualização:** os documentos recuperados são utilizados como contexto para orientar a resposta.
3. **Geração:** o modelo de linguagem utiliza a pergunta e o contexto para produzir uma resposta.

Essa abordagem ajuda a fundamentar as respostas nas informações disponíveis na base de conhecimento, embora não elimine completamente a possibilidade de alucinações.

## 4. Tecnologias utilizadas

- **Python:** linguagem utilizada no desenvolvimento da aplicação.
- **Hugging Face Transformers:** biblioteca utilizada para carregar e executar o modelo de linguagem.
- **Sentence Transformers:** biblioteca utilizada para gerar embeddings e comparar a similaridade entre textos.
- **Google Colab:** ambiente utilizado para desenvolver e executar o notebook.
- **Modelo de embeddings:** `sentence-transformers/all-MiniLM-L6-v2`.
- **Modelo de geração:** `google/flan-t5-base`.

## 5. Como executar o projeto

1. Acesse o [Google Colab](https://colab.research.google.com/).
2. Faça o upload do arquivo `chatbot_rag_huggingface.ipynb`.
3. Execute as células do notebook na ordem apresentada.
4. Aguarde a instalação das bibliotecas e o carregamento dos modelos.
5. Após a inicialização, digite uma pergunta no chatbot.
6. Analise a resposta gerada e as fontes recuperadas pelo sistema.

**Observação:** na primeira execução, o carregamento dos modelos pode levar alguns minutos, dependendo da conexão e dos recursos disponíveis.

## 6. Estrutura do repositório

```text
projeto-rag-huggingface/
│
├── chatbot_rag_huggingface.ipynb
├── apresentacao_rag.pdf
└── README.md
```

## 7. Resultados e limitações

O protótipo foi executado no Google Colab e demonstrou o funcionamento das etapas de recuperação de documentos e geração de respostas.

Durante os testes, foram identificadas limitações relacionadas à qualidade gramatical e à precisão de algumas respostas geradas pelo modelo.

Os resultados demonstram a importância da qualidade dos documentos, da recuperação das informações e da escolha do modelo de linguagem para o desempenho de uma aplicação RAG.

## 8. Referências

- HUGGING FACE. *Transformers Documentation*. Disponível em: https://huggingface.co/docs/transformers/.
- SENTENCE TRANSFORMERS. *Documentation*. Disponível em: https://www.sbert.net/.
- LEWIS, Patrick et al. *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. 2020. Disponível em: https://arxiv.org/abs/2005.11401.
- BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD).

## 9. Integrante

**Miguel Andreo Porto**

---

Projeto acadêmico desenvolvido para a atividade de Inteligência Artificial do curso de Ciências da Computação.
