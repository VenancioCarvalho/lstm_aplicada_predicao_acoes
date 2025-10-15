# 📈 Predição de Ações com LSTM

Este projeto utiliza **Redes Neurais Recorrentes (RNN)** do tipo **LSTM (Long Short-Term Memory)** para prever o comportamento de ações no mercado financeiro.  
As LSTMs são especialmente eficazes para dados sequenciais, como séries temporais de preços, pois conseguem **memorizar padrões passados** e aprender dependências de longo prazo.

---

## 🧠 Conceito

- **LSTM:** Um tipo de RNN que evita o problema de desaparecimento ou explosão do gradiente, usando **portas de entrada, esquecimento e saída** para controlar o fluxo de informação.  
- **Séries temporais de ações:** Sequências de preços históricos usados como entrada para a rede, permitindo previsões de valores futuros.

---

## ⚙️ Aplicação

1. Coleta de dados históricos de preços de ações.  
2. Pré-processamento (normalização e criação de sequências).  
3. Treinamento da LSTM para prever o próximo valor ou tendência.  
4. Avaliação da acurácia do modelo em dados de teste.

---

## 📚 Referências

- [Entendendo Redes Neurais Recorrentes (RNN) e LSTM](https://sol.sbc.org.br/index.php/bwaif/article/download/20485/20313/)
- [Análise de Séries Temporais com LSTM](https://sol.sbc.org.br/index.php/eri-rj/article/view/18776)
- [Vídeo explicativo sobre LSTM e previsão de séries temporais](https://www.youtube.com/watch?v=94hG00EJFNo&t=5996s)
