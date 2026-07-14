# 🛠️ Predictia-4.0: Pipeline de IA para Manutenção Preditiva

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Modelagem-orange.svg)](https://scikit-learn.org/)
[![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classificação-green.svg)]()

Este repositório contém a solução completa para o projeto de encerramento do Módulo 1 (Semana 14). O objetivo é construir e documentar um **Pipeline Preditivo fim-a-fim** aplicado à Indústria 4.0 para prever falhas mecânicas em um parque fabril monitorado por sensores.

---

## 📌 O Problema
Em linhas de produção modernas, paradas não planejadas devido a quebras mecânicas causam prejuízos financeiros massivos. A proposta do **Predictia-4.0** é analisar dados históricos de sensores para prever se uma máquina irá falhar (`falha_maquina = 1`) ou continuará operando normalmente (`falha_maquina = 0`).

---

## ⚙️ Tecnologias e Técnicas Utilizadas

*   **Linguagem:** Python 3
*   **Manipulação de Dados:** `Pandas` & `Numpy`
*   **Visualização Gráfica:** `Matplotlib` & `Seaborn`
*   **Machine Learning:** `Scikit-Learn` (KNN e Árvores de Decisão)
*   **Balanceamento de Dados:** `Imbalanced-Learn` (Técnica **SMOTE**)
*   **Versionamento:** Git e GitHub (Fluxo GitFlow adaptado)

---

## 📊 Estrutura do Pipeline (Etapas Técnicas)

O projeto está dividido de forma explícita em 6 fases dentro do arquivo principal `Pipeline_Manutencao_Preditiva.ipynb`:

1.  **Fase 1: Análise Exploratória (EDA):** Verificação das dimensões dos dados, resumo descritivo e visualização gráfica da distribuição do torque, correlações e comprovação do desbalanceamento de classes.
2.  **Fase 2: Limpeza e Tratamento de Dados (Data Prep):** Remoção de linhas duplicadas, tratamento de metadados e imputação de dados nulos nas colunas de sensores pela **Mediana** (justificado devido à assimetria das variáveis).
3.  **Fase 3: Feature Engineering:** Criação da variável física de energia `potencia = velocidade_rotacao_rpm * torque_nm`.
4.  **Fase 4: Divisão e Balanceamento:** Divisão estratificada (80/20) e aplicação do **SMOTE** *exclusivamente nos dados de treino* para evitar o vazamento de dados (*Data Leakage*).
5.  **Fase 5: Escalonamento:** Padronização com `StandardScaler` apenas nas variáveis destinadas ao KNN. A Árvore de Decisão foi mantida sem escala (imune ao efeito de escala das features).
6.  **Fase 6 & 7: Combate ao Overfitting & Veredito Final:** Teste de múltiplos hiperparâmetros (como `max_depth` e `n_neighbors`) e escolha do modelo campeão com base na acurácia do teste.

---

## 🏗️ Como Executar o Projeto

### 1. Clonar o Repositório
```bash
git clone [https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git](https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git)
cd NOME_DO_REPOSITORIO
