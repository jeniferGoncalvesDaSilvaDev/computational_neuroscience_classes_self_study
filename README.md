# Neurociência Computacional - estudo prático

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jeniferGoncalvesDaSilvaDev/computational_neuroscience_classes_self_study/blob/main/computational_neuroscience_classes_self_study.ipynb)

Notebook de estudo em neurociência computacional com experimentos práticos de álgebra linear, modelagem estatística e simulação de atividade neuronal. Todo o material está em português e pode ser executado no Google Colab ou em Jupyter Notebook.

## Conteúdos abordados

### Álgebra linear aplicada a curvas de sintonia

- Modelagem de 8 curvas de sintonia em 16 direções de movimento, usando o modelo cosseno de Georgopoulos.
- Cálculo do posto da matriz das curvas de sintonia e interpretação do subespaço neural.
- Implementação manual de Gram-Schmidt para obter uma base ortonormal.
- Comparação da base obtida com a decomposição QR do NumPy.
- Projeção ortogonal de sinais com ruído sobre o subespaço gerado pelas curvas de sintonia.
- Avaliação da projeção por RMSE, comprimento de arco, altura e posição do pico.
- Comparação da projeção com uma média móvel circular de três neurônios.
- Análise da matriz de projeção como filtro circulante por meio da FFT.
- Simulação de ruído gaussiano, contagens Poisson e contagens binomiais.
- Investigação do efeito do número de neurônios na redução da potência do ruído.

### Análise dos disparos neuronais

- Download automático de um conjunto público com os tempos de disparo de 734 neurônios.
- Inspeção da estrutura dos dados e do número total de disparos por neurônio.
- Cálculo de média, mediana, desvio padrão, assimetria e curtose.
- Construção e análise dos histogramas de disparos e ISI (*Inter-Spike Interval*).
- Ajuste de distribuições exponencial e gama aos intervalos entre disparos.
- Estimativa, para toda a população, dos parâmetros gama e das taxas de disparo equivalentes.
- Restrição dos dados a um intervalo temporal e cálculo da fração de disparos nesse intervalo.
- Construção de gráficos raster para neurônios individuais e para grupos da população.

### Modelos de neurônio e comparações

- Simulação de um neurônio do tipo integrate-and-fire linear.
- Simulação de um modelo LIF com entradas excitatórias e inibitórias.
- Ajuste dos períodos refratários absolutos da população por uma distribuição gama.
- Comparação das taxas de disparo obtidas pelo modelo LIF e pelo modelo gama.
- Correlações de Pearson, Spearman e Kendall entre as características estimadas da população.
- Interface interativa com controles de Matplotlib/ipywidgets.

## Arquivos

| Arquivo | Descrição |
| --- | --- |
| [`computational_neuroscience_classes_self_study.ipynb`](computational_neuroscience_classes_self_study.ipynb) | Notebook principal com as análises, simulações e visualizações |
| [`LICENSE`](LICENSE) | Licença MIT |

## Como executar

### Google Colab

Use o botão **Abrir no Colab** no início deste documento. Execute as células na ordem, pois algumas análises reutilizam variáveis criadas nas células anteriores. O notebook baixa automaticamente o conjunto de dados necessário.

### Ambiente local

Requisitos:

- Python 3.9 ou superior
- Jupyter Notebook ou JupyterLab

O projeto não inclui um arquivo `requirements.txt`. Crie um ambiente virtual e instale as principais dependências diretamente:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyter numpy scipy matplotlib requests ipywidgets
```

Para usar os recursos auxiliares específicos do Colab:

```python
%pip install vibecheck datatops
```

Inicie o Jupyter:

```bash
jupyter notebook computational_neuroscience_classes_self_study.ipynb
```

## Dados

O notebook obtém os tempos de disparo a partir de:

```text
https://osf.io/sy5xt/download
```

Os dados são carregados como um vetor onde cada elemento contém os tempos de disparo de um neurônio.

## Dependências do notebook

- **NumPy:** arrays, álgebra linear, FFT e geração de amostras aleatórias
- **SciPy:** estatísticas, ajustes gama/exponencial e distribuições de contagem
- **Matplotlib:** histogramas, gráficos raster, curvas e visualizações interativas
- **Requests:** download do conjunto de dados
- **ipywidgets:** recursos interativos no notebook
- **vibecheck/datatops:** ferramentas auxiliares usadas em células específicas do Colab

## Objetivos de aprendizagem

Este projeto conecta álgebra linear, estatística e neurofisiologia: demonstra como representar populações neurais em subespaços, filtrar respostas ruidosas e caracterizar disparos por distribuições estatísticas. Também mostra como diferentes modelos geram diferentes previsões de taxas e intervalos inter-disparos.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
