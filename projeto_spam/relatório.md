# Detecção de spam em mensagens: classificação com regressão logística

**Disciplina:** PAM0466 – Sistemas Inteligentes · **UFERSA – Campus Pau dos Ferros**
**Equipe:** Ana Kelly Nobre Costa, Pedro Artur Pessoa Alves e Tales Igor Almeida Silva

## Resumo

Este trabalho classifica mensagens SMS em spam ou ham usando regressão logística. Foram utilizadas 5.171 mensagens do SMS Spam Collection (UCI) após a remoção de duplicatas. O modelo obteve acurácia de 0,9826, precisão de 0,9774, revocação de 0,8827 e AUC de 0,9876 no conjunto de teste.

## 1. Introdução

Mensagens de spam incomodam o usuário e podem ser golpes. Um filtro automático estima a probabilidade de uma mensagem ser spam e decide se ela deve ser bloqueada. Em um filtro de spam, o falso positivo (mensagem desejada enviada para o lixo) é o erro mais caro.

## 2. Objetivo

Treinar e avaliar um modelo de regressão logística para classificar SMS em *ham* (classe 0) ou *spam* (classe 1), avaliando o desempenho com matriz de confusão, acurácia, precisão, revocação, F1, curva ROC e AUC.

## 3. Dataset

- **Nome:** SMS Spam Collection (UCI Machine Learning Repository)
- **Fonte:** https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- **Citação:** Almeida, T. & Hidalgo, J. (2011). SMS Spam Collection [Dataset]. https://doi.org/10.24432/C5CC84
- **Licença:** CC BY 4.0.
- **Arquivo:** `SMSSpamCollection`, uma mensagem por linha (rótulo, tabulação, texto).

| Etapa | Mensagens | Ham | Spam |
| --- | --- | --- | --- |
| Dataset original | 5.574 | 4.827 (86,6%) | 747 (13,4%) |
| Após remover 403 duplicatas | 5.171 | 4.518 | 653 |
| Treino (70%) | 3.619 | 3.162 | 457 (12,63%) |
| Teste (30%) | 1.552 | 1.356 | 196 (12,63%) |

O tamanho médio das mensagens é diferente entre as classes: 70,9 caracteres no ham e 137,7 no spam.

![Tamanho da mensagem por classe](imagens/01_tamanho_por_classe.png)

## 4. Metodologia

1. **Valores ausentes:** não há valores ausentes nem mensagens vazias.
2. **Dados redundantes:** 403 mensagens duplicadas foram removidas antes da divisão, para a mesma mensagem não aparecer no treino e no teste.
3. **Binarização do alvo:** spam = 1 e ham = 0.
4. **Divisão:** 70% treino e 30% teste, com `stratify` e `random_state=42`.
5. **Texto em números:** 35 características por mensagem (4 numéricas e 31 binárias): número de caracteres, de dígitos, de maiúsculas e de exclamações, símbolo de moeda e presença de 30 palavras-chave, escolhidas só com o treino.
6. **Padronização:** z-score com `StandardScaler`, ajustado no treino e aplicado ao teste.
7. **Separabilidade linear:** verificação de que as classes são quase linearmente separáveis (seção 5.1).
8. **Modelo:** gradiente descendente com uma característica (ilustração) e `LogisticRegression` da `sklearn` com todas as características.
9. **Limiar de decisão:** análise do limiar de 0,1 a 0,9, escolhido por validação cruzada no treino (seção 5.3).
10. **Regularização:** L1 e L2 com diferentes valores de C, escolhidos por validação cruzada de 5 folds com o F1.
11. **Desbalanceamento:** SMOTE aplicado somente ao treino, comparado ao modelo anterior.

## 5. Resultados

### 5.1 Separabilidade linear

As classes **não são perfeitamente separáveis** por uma fronteira linear: mesmo com regularização desprezível, o modelo erra 55 das 3.619 mensagens de treino (1,52%), sendo 15 hams e 40 spams. A separação é **quase linear**, com 98,48% de acertos no treino, o que justifica a regressão logística.

![Duas características do texto](imagens/02_dispersao_caracteres_digitos.png)

![Distribuição de z por classe](imagens/03_separabilidade_z.png)

### 5.2 Avaliação no conjunto de teste

O modelo convergiu em 18 iterações.

| Métrica | Valor |
| --- | --- |
| Acurácia | 0,9826 |
| Precisão | 0,9774 |
| Revocação | 0,8827 |
| F1 | 0,9276 |
| AUC | 0,9876 |

Matriz de confusão (positivo = spam):

| | Previsto ham | Previsto spam |
| --- | --- | --- |
| **Real ham** | 1352 (VN) | 4 (FP) |
| **Real spam** | 23 (FN) | 173 (VP) |

![Matriz de confusão](imagens/04_matriz_confusao.png)

![Curva ROC](imagens/05_curva_roc.png)

### 5.3 Limiar de decisão

O limiar de 0,5 maximiza o F1 na validação cruzada (feita no treino). A tabela mostra o efeito de cada limiar no teste:

| Limiar | VP | FP | FN | Precisão | Revocação | F1 |
| --- | --- | --- | --- | --- | --- | --- |
| 0,1 | 178 | 25 | 18 | 0,8768 | 0,9082 | 0,8922 |
| 0,2 | 176 | 15 | 20 | 0,9215 | 0,8980 | 0,9096 |
| 0,3 | 176 | 10 | 20 | 0,9462 | 0,8980 | 0,9215 |
| 0,4 | 175 | 6 | 21 | 0,9669 | 0,8929 | 0,9284 |
| **0,5** | **173** | **4** | **23** | **0,9774** | **0,8827** | **0,9276** |
| 0,6 | 166 | 1 | 30 | 0,9940 | 0,8469 | 0,9146 |
| 0,7 | 163 | 1 | 33 | 0,9939 | 0,8316 | 0,9056 |
| 0,8 | 161 | 1 | 35 | 0,9938 | 0,8214 | 0,8994 |
| 0,9 | 157 | 1 | 39 | 0,9937 | 0,8010 | 0,8870 |

Mudar o limiar troca um tipo de erro pelo outro: subir de 0,5 para 0,6 reduz os falsos positivos de 4 para 1, mas perde 7 spams detectados (VP de 173 para 166).

![Precisão e revocação em função do limiar](imagens/06_limiar_precisao_revocacao.png)

### 5.4 Regularização e validação cruzada

F1 médio na validação cruzada de 5 folds:

| Penalidade | C = 0,01 | C = 0,1 | C = 1 | C = 10 |
| --- | --- | --- | --- | --- |
| L1 | 0,8528 | 0,9151 | 0,9242 | 0,9224 |
| L2 | 0,8863 | 0,9165 | **0,9276** | 0,9246 |

A melhor configuração foi L2 com C = 1, e o resultado no teste é idêntico ao da seção 5.2.

### 5.5 SMOTE

![Matriz de confusão com SMOTE](imagens/07_matriz_confusao_smote.png)

| | Sem balanceamento | Com SMOTE |
| --- | --- | --- |
| Acurácia | 0,9826 | 0,9755 |
| Precisão | 0,9774 | 0,8950 |
| Revocação | 0,8827 | 0,9133 |
| F1 | 0,9276 | 0,9040 |
| AUC | 0,9876 | 0,9868 |
| FP (ham bloqueado) | 4 | 21 |
| FN (spam que passou) | 23 | 17 |

O SMOTE reduz os falsos negativos, mas aumenta os falsos positivos. Num filtro de spam o falso positivo é o erro mais caro, então o modelo sem balanceamento continua sendo a melhor opção.

## 6. Discussão

O modelo bloqueou 4 mensagens desejadas e deixou passar 23 spams, o que indica alta precisão e revocação menor. Limitações: dataset pequeno e antigo (2011), em inglês e de origem regional; as características não consideram a ordem das palavras.

## 7. Conclusão

Com características simples extraídas do texto, a regressão logística separou bem spam de ham e produziu um modelo interpretável. Como melhorias, seria possível usar mais dados e características mais ricas do texto.

## 8. Conteúdo desta pasta

| Arquivo | Descrição |
| --- | --- |
| `projeto_spam.ipynb` | Notebook com o código, gráficos e resultados |
| `SMSSpamCollection` | Dataset original (UCI) |
| `requirements.txt` | Bibliotecas necessárias |
| `imagens/` | Gráficos usados neste README |

## 9. Referências

- Almeida, T. & Hidalgo, J. (2011). *SMS Spam Collection* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CC84
- Pedregosa et al. *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2011.
