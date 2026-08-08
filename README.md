================================================================================
ANÁLISE DE MODELOS ESTATÍSTICOS E ALGORITMOS DE CLASSIFICAÇÃO PARA PROGNÓSTICO 
DO COMPORTAMENTO DO FLUXO DE CAIXA OPERACIONAL
================================================================================

Este repositório contém o código-fonte, a base de dados e os artefatos computacionais 
desenvolvidos para a dissertação de mestrado indicada acima. O objetivo principal é 
avaliar, comparar e projetar o comportamento direcional e quantitativo do Fluxo de 
Caixa Operacional (FCO) utilizando modelos estatísticos e algoritmos de aprendizado 
de máquina.

---

### ESTRUTURA DOS ARQUIVOS

1. Comparativo_Dissertacao_FCO.ipynb
   * Notebook principal contendo todo o pipeline de tratamento de dados, engenharia 
     de atributos, treinamento, validação cruzada estratificada/temporal, geração 
     das tabelas comparativas (Regressão e Classificação) e projeções ex-ante para 2025.

2. dados_fco_nivel_final.csv
   * Base de dados estruturada contendo as séries temporais trimestrais e as 
     variáveis explicativas utilizadas nos modelos.

---

### INSTRUÇÕES PARA REPROCESSAMENTO NO GOOGLE COLAB

Para replicar integralmente os resultados apresentados na dissertação, siga os passos abaixo:

1. **Acesse o Google Colab:**
   * Abra o Google Colab em seu navegador (https://colab.research.google.com/).

2. **Carregue o Notebook:**
   * Vá em **Arquivo** > **Fazer o upload do notebook...** e selecione o arquivo:
     `Comparativo_Dissertacao_FCO.ipynb`.

3. **Disponibilize a Base de Dados:**
   * No painel esquerdo do Google Colab, clique no ícone de **Arquivos** (pasta).
   * Faça o upload do arquivo `dados_fco_nivel_final.csv` diretamente para a pasta 
     raiz (`/content/`) do ambiente virtual.

4. **Execute o Pipeline:**
   * No menu superior, clique em **Ambiente de execução** (**Runtime**).
   * Selecione **Executar tudo** (**Run all**).
   * O script irá processar automaticamente as métricas de regressão, classificação 
     e exibir os resultados consolidados nas tabelas 1, 2 e 3 no console.

---

### AMBIENTE E DEPENDÊNCIAS

O notebook instala e gerencia as bibliotecas necessárias de forma automatizada 
durante a execução, utilizando frameworks amplamente consolidados em ciência de 
dados e aprendizado de máquina, tais como:
* Python 3.x
* Pandas / NumPy / Scikit-Learn
* Statsmodels
* TensorFlow / Keras
