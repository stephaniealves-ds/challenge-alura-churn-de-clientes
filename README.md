# Análise de Evasão de Clientes (Churn) - Telecom X

## 📄 Descrição do Projeto

Este projeto consiste em uma análise completa do problema de evasão de clientes (Churn) da empresa fictícia de telecomunicações Telecom X. O objetivo principal é extrair, limpar, analisar e visualizar dados para identificar os fatores que mais influenciam a decisão de um cliente em cancelar seu serviço.

O pipeline de análise incluiu as seguintes etapas:
- **Extração**: Carregamento de dados de uma API em formato JSON.
- **Limpeza e Transformação**: Tratamento de valores ausentes, correção de tipos de dados e padronização de colunas.
- **Análise Exploratória de Dados (EDA)**: Geração de estatísticas descritivas e visualizações para entender a distribuição e os padrões de evasão.
- **Conclusões e Recomendações**: Resumo dos principais insights e sugestões estratégicas para a retenção de clientes.

## 💾 Dados

Os dados foram obtidos de uma API pública da Telecom X. O conjunto de dados contém informações sobre mais de 7 mil clientes, incluindo:
- **Dados demográficos**: Gênero, idade (`Idoso`), status de parceiro e dependentes.
- **Informações de contrato**: Tipo de serviço de internet, meses de contrato (`Meses_de_Contrato`), cobrança mensal e total.
- **Serviços adicionais**: Assinaturas de segurança online, backup, proteção de dispositivo, entre outros.
- **Variável-alvo**: O status de evasão (`Churn`).

## 🛠️ Tecnologias Utilizadas

O projeto foi desenvolvido em Python e utilizou as seguintes bibliotecas:
- **Pandas**: Para manipulação e análise dos dados.
- **Numpy**: Para operações numéricas.
- **Matplotlib**: Para a criação de gráficos e visualizações.
- **Seaborn**: Para aprimorar a estética e a criação de visualizações estatísticas.
- **Requests**: Para a requisição e extração dos dados da API.

## 📊 Principais Análises e Resultados

### Distribuição da Evasão

A análise inicial mostrou a proporção de clientes que evadiram versus os que permaneceram. Esta visualização serve como a base para a análise subsequente e confirma a necessidade de um plano de retenção.

### Evasão por Variáveis Categóricas

Os gráficos de barras revelaram padrões claros:
- **Contrato**: Clientes com contratos `Month-to-month` têm a maior taxa de evasão.
- **Serviço de Internet**: O serviço de `Fiber optic` está fortemente associado ao Churn.
- **Método de Pagamento**: O uso de `Electronic check` como forma de pagamento também é um fator de risco.
- **Demografia**: Clientes idosos (`Idoso=1`) apresentam uma taxa de evasão superior à de clientes não idosos.

### Evasão por Variáveis Numéricas

Os gráficos de densidade (KDE plots) mostraram que:
- **Meses de Contrato**: A maioria das evasões ocorre nos primeiros meses após a contratação.
- **Cobrança Mensal**: Clientes com cobranças mensais mais altas tendem a evadir mais.

## 💡 Conclusões e Recomendações

O projeto identificou os principais fatores de risco para a evasão de clientes. As conclusões são claras: a Telecom X precisa focar em clientes com contratos curtos, usuários de fibra óptica e aqueles nos primeiros meses de serviço.

As seguintes recomendações estratégicas são propostas:
1.  **Programas de Retenção para Novos Clientes**: Implementar ações de acompanhamento e suporte para clientes nos primeiros 6 meses de contrato.
2.  **Investigação do Serviço de Fibra Óptica**: Analisar a qualidade do serviço ou a satisfação do cliente com a fibra óptica para entender a alta taxa de evasão.
3.  **Incentivos a Contratos Longos**: Oferecer benefícios exclusivos para clientes que optarem por contratos de um ou dois anos.
4.  **Melhoria do Suporte para Clientes Idosos**: Criar canais de atendimento e ofertas especializadas para este grupo demográfico.

Este projeto serve como um ponto de partida para o desenvolvimento de um modelo preditivo de Churn, que pode ser a próxima etapa para auxiliar a Telecom X a tomar decisões proativas de negócios.
