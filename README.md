# Relatório de Análise – Previsão de Churn em Telecom

---

## 1. Introdução
O fenômeno de **churn** (evasão de clientes) refere-se ao desligamento voluntário de consumidores que deixam de utilizar os serviços de uma empresa, optando por fornecedores concorrentes. Em setores altamente competitivos, como o de telecomunicações, esse fenômeno representa um dos principais desafios estratégicos, dado que os custos associados à aquisição de novos clientes são substancialmente mais elevados do que os custos necessários para a retenção de clientes já existentes.  

A previsão de churn permite às empresas antecipar quais clientes apresentam maior risco de saída, possibilitando a implementação de políticas de fidelização direcionadas, redução de custos e otimização das estratégias de marketing e relacionamento.  

O presente relatório tem como objetivos:  
1. Identificar os fatores determinantes para o churn em uma base de clientes de telecomunicações.  
2. Realizar análise exploratória para compreender padrões de comportamento associados à evasão.  
3. Aplicar modelos de aprendizado de máquina capazes de prever a probabilidade de churn.  
4. Fornecer recomendações práticas e estratégicas para a gestão de clientes e mitigação da evasão.  

---

## 2. Metodologia e Preparação dos Dados

### 2.1 Base de Dados
A base analisada contém informações contratuais, financeiras e de uso dos serviços de clientes de uma operadora de telecomunicações. Inclui variáveis contínuas (ex.: valor mensal da fatura, tempo de permanência) e categóricas (ex.: tipo de contrato, método de pagamento, tipo de serviço de internet).

### 2.2 Tratamento Inicial
- **Valores faltantes**: A variável `TotalCharges` apresentou aproximadamente 0,15% de valores ausentes (11 registros). Optou-se pela imputação, preservando a integridade do conjunto de dados.  
- **Codificação de variáveis categóricas**: As variáveis qualitativas, como `Contract`, `PaymentMethod` e `InternetService`, foram transformadas em representações binárias (*dummies*) para possibilitar sua utilização nos algoritmos de aprendizado.  
- **Escalonamento**: Variáveis numéricas foram normalizadas para o caso da Regressão Logística, uma vez que o algoritmo é sensível à magnitude dos atributos.  
- **Divisão treino-teste**: Foi estabelecida uma separação de 70% dos dados para treinamento e 30% para teste, assegurando avaliação adequada e imparcial do desempenho dos modelos.  

---

## 3. Análise Exploratória de Dados

### 3.1 Distribuição do Churn
A taxa de churn encontrada foi de aproximadamente **26,5%**. Trata-se de um valor moderado, indicando desequilíbrio, mas ainda adequado para modelagem preditiva.  

### 3.2 Fatores Relacionados
A análise exploratória revelou os seguintes padrões:  
- Clientes com **contratos mensais** apresentaram taxas de evasão mais elevadas.  
- **Contratos anuais ou bianuais** reduziram significativamente o risco de churn.  
- O **tempo de permanência (Tenure)** apresentou correlação negativa com churn: quanto maior o tempo de relacionamento, menor a probabilidade de evasão.  
- Clientes com **mensalidades mais elevadas** demonstraram maior propensão a deixar a empresa.  
- Clientes com serviço de **Internet por Fibra Óptica** exibiram risco acima da média, sugerindo potencial insatisfação com a qualidade percebida.  

### 3.3 Visualizações e Estatísticas
Foram gerados gráficos como matrizes de confusão, curvas ROC e diagramas de importância de variáveis, que facilitaram a interpretação dos padrões de comportamento e a avaliação da relevância de cada atributo no fenômeno de churn.

---

## 4. Modelagem Preditiva

### 4.1 Regressão Logística
- **Métrica de desempenho**: AUC = 0,8366.  
- **Tempo de treinamento**: aproximadamente 0,07s.  
- **Pontos fortes**: elevado *recall* para churn, identificando com precisão clientes propensos à evasão.  

Principais variáveis relevantes:  
- `Tenure` (tempo de permanência)  
- `TotalCharges` (gasto acumulado)  
- `Contract` (tipo de contrato)  
- `MonthlyCharges` (valor mensal da fatura)  

### 4.2 Random Forest
- **Métrica de desempenho**: AUC = 0,8333.  
- **Tempo de treinamento**: aproximadamente 0,86s.  
- **Pontos fortes**: maior equilíbrio entre precisão e *recall* quando comparado à Regressão Logística.  

Principais variáveis relevantes:  
- `Tenure`  
- `TotalCharges`  
- `MonthlyCharges`  
- `Contract_Two year`  
- `InternetService_Fiber optic`  

---

## 5. Resultados e Discussão
Os dois modelos apresentaram desempenhos muito próximos (AUC entre 0,83 e 0,84), o que reforça a consistência dos achados. Apesar da ligeira superioridade da Regressão Logística em termos de AUC, o Random Forest demonstrou melhor equilíbrio entre métricas de precisão e *recall*, tornando-se uma opção robusta em cenários práticos.  

A variável **Tenure** confirmou-se como o fator mais importante na previsão de churn. Clientes com menor tempo de permanência mostraram-se mais propensos à saída, evidenciando a necessidade de estratégias específicas para este público.  

O tipo de contrato também foi determinante: planos de longa duração apresentaram efeito protetivo contra churn, reforçando o valor de políticas de incentivo à contratação de pacotes anuais ou bianuais.  

Adicionalmente, observou-se que clientes com mensalidades mais elevadas demonstraram maior risco de evasão, possivelmente devido à percepção de custo-benefício desfavorável. Por outro lado, gastos acumulados mais altos (TotalCharges) foram associados a clientes fiéis, que permaneceram mais tempo na base.  

A associação do churn com a utilização de **fibra óptica** é um achado relevante, podendo estar relacionada a problemas de qualidade técnica ou de atendimento. Este fator deve ser investigado por meio de pesquisas de satisfação específicas.  

---

## 6. Conclusões
1. O **tempo de permanência (Tenure)** é o preditor mais relevante para explicar a evasão de clientes.  
2. Contratos de **maior duração** (1 ou 2 anos) reduzem significativamente a probabilidade de churn.  
3. **Mensalidades elevadas** aumentam o risco de saída, enquanto gastos acumulados elevados indicam maior fidelização.  
4. O serviço de **fibra óptica** apresentou-se como um fator de risco, sugerindo a necessidade de revisão de processos de qualidade.  
5. Ambos os modelos avaliados mostraram desempenho consistente, sendo adequados para implementação em cenários de negócio.  

---

## 7. Recomendações
- **Programas de fidelização para novos clientes**: criação de estratégias de engajamento nos primeiros 3 a 6 meses, período em que o risco de churn é mais elevado.  
- **Incentivo a contratos de longo prazo**: oferecer planos anuais ou bianuais com benefícios adicionais, como bônus de internet, serviços de streaming gratuitos ou descontos progressivos.  
- **Política de preços diferenciada**: monitorar clientes com mensalidades superiores à média e propor alternativas personalizadas para reduzir a percepção de custo elevado.  
- **Monitoramento da experiência com fibra óptica**: aplicar pesquisas de satisfação direcionadas e implementar melhorias no suporte técnico e na qualidade da rede.  
- **Campanhas preditivas direcionadas**: utilização de *scores* de churn para identificar clientes em risco e oferecer abordagens personalizadas, incluindo contato proativo, descontos e melhorias de plano.  

---

## 8. Considerações Finais
A análise demonstrou que é possível prever de maneira eficaz a evasão de clientes no setor de telecomunicações, utilizando técnicas de aprendizado de máquina. A integração dos resultados à estratégia empresarial pode proporcionar ganhos significativos em retenção de clientes e redução de custos.  

O trabalho evidencia que, embora os modelos apresentem desempenho similar, a aplicação conjunta da Regressão Logística e do Random Forest pode oferecer benefícios complementares, permitindo tanto a interpretação dos fatores determinantes (modelo linear) quanto a obtenção de previsões mais equilibradas (modelo de árvore).  

Dessa forma, a implementação de políticas de fidelização sustentadas por análises preditivas configura-se como um diferencial competitivo relevante para empresas de telecomunicações que buscam reduzir churn e ampliar a satisfação de seus clientes.  


