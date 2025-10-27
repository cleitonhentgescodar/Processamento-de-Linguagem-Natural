# 🧠 Processamento de Linguagem Natural e Classificação de Textos

Este projeto aplica técnicas de **Processamento de Linguagem Natural (NLP)** e **Aprendizado de Máquina supervisionado** para a **classificação automática de notícias em português**.

O estudo utiliza o conjunto de dados **News Dataset Balanceado**, composto por **2.500 registros de notícias** categorizadas em temas como *Política, Esportes, Economia* e *Tecnologia*.  
A partir desse dataset, foram desenvolvidos e avaliados modelos capazes de reconhecer automaticamente o tema de novas notícias com base em seu conteúdo textual.

---

## 🎯 Objetivos

- Realizar **análise exploratória de texto** e compreender o vocabulário das notícias.
- Implementar **técnicas de pré-processamento linguístico** (tokenização, remoção de stopwords, lematização).
- Converter textos em representações numéricas com **TF-IDF** e **Bag of Words**.
- Treinar e comparar modelos supervisionados de **classificação de texto** (Naive Bayes, Regressão Logística e SVM).
- Avaliar o desempenho com métricas de **Acurácia**, **Precisão**, **Recall** e **F1-score**.

---

## ⚙️ Metodologia

1. **Pré-processamento de texto**
   - Limpeza, normalização, remoção de stopwords e pontuação.
   - Conversão de todo o texto para letras minúsculas.
2. **Representação vetorial**
   - Transformação dos textos em matrizes numéricas via **TF-IDF (Term Frequency–Inverse Document Frequency)**.
3. **Modelagem supervisionada**
   - Treinamento de classificadores com validação cruzada e ajuste de hiperparâmetros.
4. **Avaliação**
   - Cálculo de métricas de desempenho e visualização da **matriz de confusão**.

---

## 📊 Resultados

Os modelos apresentaram **alta capacidade de generalização** entre as categorias.  
O **Naive Bayes** obteve o melhor equilíbrio entre **precisão** e **recall**, enquanto a **Regressão Logística** mostrou desempenho consistente em todas as classes.
A análise das **palavras mais frequentes por categoria** destacou padrões linguísticos característicos, confirmando a eficiência da vetorização via **TF-IDF**.

---

## 🧰 Tecnologias Utilizadas

- **Linguagem:** Python  
- **Bibliotecas:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  
- **Técnicas de NLP:** TF-IDF, Bag of Words  
- **Modelos:** Naive Bayes, Logistic Regression, SVM  

---

## 💡 Conclusão

O projeto demonstra o potencial do **Processamento de Linguagem Natural aplicado ao português** para tarefas de categorização textual.  
As abordagens clássicas de vetorização e classificação mostraram-se eficazes e interpretáveis, sendo uma base sólida para aplicações reais em:

- Curadoria e recomendação de conteúdo  
- Moderação de comentários  
- Classificação de notícias e artigos  

Como trabalhos futuros, recomenda-se investigar **modelos neurais pré-treinados** (como *BERT* e *DistilBERT*) e **técnicas de aumento de dados** para aprimorar a robustez do modelo.
