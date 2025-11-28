# ProjetoBigData
Projeto extensionista desenvolvido durante uma disciplina da graduação, utilizando técnicas de Machine Learning para prever a probabilidade de um cliente retornar a comprar com base em seu histórico.

Sobre o Projeto

O sistema classifica cada cliente em uma das seguintes faixas:

Baixa

Média

Alta

A previsão é feita a partir de três indicadores principais:

Quantidade total de vendas

Valor da última compra

Dias desde a última compra

Essas variáveis são normalizadas e combinadas para gerar um score personalizado que serve como base para o modelo.

Tecnologias Utilizadas

Python

Pandas — limpeza e manipulação dos dados

NumPy — cálculos auxiliares

Matplotlib — visualização da árvore de decisão

Scikit-Learn

Support Vector Machine (SVM)

Decision Tree Classifier

StandardScaler

Métricas de avaliação

Funcionalidades

Classificação usando SVM
Classificação usando Árvore de Decisão
Geração da árvore treinada com Matplotlib
Exibição das acurácias
Entrada manual de novos dados para previsão
Dataset em CSV pronto para treinamento
