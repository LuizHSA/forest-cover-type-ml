# Classificação de cobertura vegetal florestal com variáveis cartográficas abertas: comparação de modelos e limites de generalização

Repositório oficial com o código-fonte, notebooks reprodutíveis e planilhas de resultados do artigo científico homônimo, desenvolvido no âmbito da Universidade de Brasília (UnB) em articulação com o Programa Institucional de Bolsas de Extensão (PIBEX — vigência abril a dezembro de 2026).

**Autores:**
* Luiz Henrique Silva de Andrade (UnB)
* João Pedro Freitas Maroja (UnB)
* **Orientador:** Prof. Marcelo Carneiro Gonçalves (UnB)

---

## Sobre o estudo

Este trabalho avalia o desempenho, a interpretabilidade e a capacidade de transferência espacial de modelos de aprendizado de máquina aplicados à classificação de sete tipologias florestais a partir de variáveis cartográficas abertas (relevo, hidrografia, sombreamento solar, solo e distâncias a estradas e focos de incêndio).

Além da comparação tradicional em partição aleatória estratificada e validação cruzada ($k = 5$), o estudo investiga o papel real dos atributos por meio de triangulação entre **importância por impureza (Gini)**, **importância por permutação agrupada** e **ablação sistemática**, expondo ainda o impacto da autocorrelação espacial ao validar o modelo em áreas selvagens inéditas (*leave-one-area-out*).

---

## Estrutura do repositório

| Caminho | Descrição |
| :--- | :--- |
| `README.md` | Documentação geral do projeto, resultados resumidos e instruções de reprodução. |
| `requirements.txt` | Lista de bibliotecas Python e versões exatas utilizadas nos experimentos. |
| `LICENSE` | Licença MIT aplicável ao código-fonte e aos notebooks deste repositório. |
| `notebooks/01_exploracao_e_modelos_base.ipynb` | Análise exploratória completa (estatísticas descritivas, correlações de Pearson e Spearman, razão de correlação $\eta^2$, PCA, LDA, distribuição das classes) e modelos iniciais. |
| `notebooks/02_experimentos_artigo.ipynb` | Pipeline experimental completo: comparação entre modelos, validação cruzada, sensibilidade ao número de árvores e `class_weight`, ablação, permutação agrupada, curva de aprendizagem no dataset integral e validação espacial por área (*leave-one-area-out*). |
| `resultados/resultados_artigo.xlsx` | Planilha consolidada com as 17 abas de métricas e saídas numéricas utilizadas nas tabelas do artigo. |
| `figuras/` | Gráficos em alta resolução gerados a partir dos experimentos para o manuscrito. |

---

## Base de dados (*Forest Cover Type*)

Os experimentos utilizam o conjunto de dados **Forest Cover Type**, originalmente compilado por Blackard e Dean (1999) a partir de levantamentos cartográficos do *US Forest Service* (USFS) em quatro áreas selvagens do *Roosevelt National Forest* (Colorado, EUA): *Rawah*, *Neota*, *Comanche Peak* e *Cache la Poudre*.

* **Dimensões:** 581.012 células de terreno ($30 \times 30\text{ m}$), sem valores ausentes.
* **Atributos preditoras (54):** 10 variáveis numéricas contínuas (elevação, orientação, declividade, distâncias horizontal e vertical à hidrologia, distância horizontal a estradas, índices de sombreamento às 9h, 12h e 15h e distância horizontal a pontos de fogo) e 44 variáveis binárias *one-hot* (4 áreas selvagens e 40 tipos de solo).
* **Variável-alvo (`Cover_Type`):** 7 classes de cobertura vegetal florestal (*Pinheiro-lodgepole*, *Espruce/Abeto*, *Pinheiro-ponderosa*, *Krummholz*, *Abeto-de-douglas*, *Álamo-tremedor* e *Choupo/Salgueiro*).
* **Fonte e licença:** Disponível no [UCI Machine Learning Repository](https://doi.org/10.24432/C50K5N) e no [Kaggle](https://www.kaggle.com/datasets/uciml/forest-cover-type-dataset), sob licença **CC BY 4.0**.

> **Nota:** O arquivo bruto `covtype.csv` (~75 MB) não é versionado neste repositório. Os notebooks realizam o download automaticamente via `kagglehub` (com *fallback* nativo para `sklearn.datasets.fetch_covtype`).

---

## Resumo dos principais resultados

| Experimento / Configuração | Acurácia | F1-macro | Observação principal |
| :--- | :---: | :---: | :--- |
| **Baseline** (classe majoritária) | 0,488 | 0,094 | Referência mínima (*Pinheiro-lodgepole*, 48,8% da base). |
| **Árvore de Decisão** (amostra 100k) | 0,859 | 0,783 | Treino rápido (~3,0 s), menor capacidade de generalização. |
| **HistGradientBoosting** (padrão, 100k) | 0,795 | 0,723 | Alta variância entre partições ($\pm 0,020$ na validação cruzada). |
| **Random Forest** (100 árvores, 100k) | 0,907 | 0,839 | Melhor equilíbrio; validação cruzada (5-fold): $0,903 \pm 0,003$. |
| **Random Forest** (dataset completo, 464.809 treino) | **0,953** | **0,924** | Avaliado sobre conjunto de teste fixo de 116.203 células. |
| **Generalização espacial** (*leave-one-area-out*) | 0,335–0,599 | 0,241–0,438 | Queda acentuada ao testar em área selvagem ausente do treino. |

---

## Como reproduzir os experimentos

Todos os experimentos fixam a semente aleatória `RANDOM_STATE = 42` e foram executados em ambiente Python com `scikit-learn 1.6.1`, `pandas 2.2.3` e `numpy 2.4.6`.

### Opção 1: Google Colab (recomendado)
1. Abra o notebook desejado diretamente pelo link no GitHub ou faça upload dos arquivos da pasta `notebooks/` no [Google Colab](https://colab.research.google.com/).
2. Execute as células sequencialmente (`Ambiente de execução > Executar tudo`).
3. *Observação sobre tempo de execução:* O bloco de curva de aprendizagem no conjunto de dados completo (`02_experimentos_artigo.ipynb`) leva cerca de 30 minutos em instâncias gratuitas de 2 vCPUs. Os demais blocos executam em poucos minutos.

### Opção 2: Ambiente local
```bash
git clone [https://github.com/](https://github.com/)<SEU-USUARIO>/classificacao-cobertura-vegetal-ml.git
cd classificacao-cobertura-vegetal-ml
python -m venv .venv
source .venv/bin/activate  # No Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
