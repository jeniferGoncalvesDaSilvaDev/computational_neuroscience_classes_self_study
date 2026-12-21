# Neurociência Computacional - estudo prático

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jeniferGoncalvesDaSilvaDev/computational_neuroscience_classes_self_study/blob/main/computational_neuroscience_classes_self_study.ipynb)

Notebook de estudo em neurociência computacional com experimentos práticos de álgebra linear e análise de atividade neuronal. O material é apresentado em português e foi desenvolvido para ser executado no Google Colab ou em Jupyter Notebook.

## Conteúdo

### Álgebra linear aplicada a tuning curves

- Modelagem de curvas de sintonia de 8 neurônios em 16 direções de movimento.
- Verificação da independência linear de uma população neural.
- Implementação manual de Gram-Schmidt para encontrar uma base ortonormal.
- Comparação com o método QR do NumPy.
- Projeção de sinais ruidosos no subespaço gerado pelas curvas de sintonia.
- Avaliação do ruído com RMSE, rugosidade, altura e posição do pico.
- Comparação da projeção com filtros circulantes e média móvel.
- Simulação de ruído gaussiano, contagem Poisson e contagem binomial.
- Efeito do número de neurônios na redução de ruído.

### Análise dos disparos neuronais

- Download de um conjunto de dados público com os tempos de disparo de 734 neurônios.
- Visualização da distribuição do número total de disparos por neurônio.
- Cálculo de média, mediana, assimetria e curtose.
- Cálculo e análise dos intervalos entre picos, ou ISI (*Inter-Spike Interval*).
- Ajuste de distribuições exponencial e gama aos ISIs.
- Ajuste dos parâmetros gama para toda a população.
- Restrição dos disparos a um intervalo temporal específico.
- Construção de gráficos de tipo raster.
- Comparação interativa de funções exponencial, inversa e linear.

## Arquivos

| Arquivo | Descrição |
| --- | --- |
| [`computational_neuroscience_classes_self_study.ipynb`](computational_neuroscience_classes_self_study.ipynb) | Notebook principal com os experimentos e visualizações |
| [`LICENSE`](LICENSE) | Licença MIT |

## Como executar

### Google Colab

Use o botão **Abrir no Colab** no início deste documento. Execute as células na ordem; o notebook baixa automaticamente o conjunto de dados necessário.

### Ambiente local

Requisitos sugeridos:

- Python 3.9 ou superior
- Jupyter Notebook ou JupyterLab

Crie um ambiente virtual e instale as dependências:

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter numpy scipy matplotlib requests ipywidgets
```

As células relacionadas ao Colab também podem instalar os pacotes auxiliares:

```python
pip install vibecheck datatops
```

Inicie o Jupyter e abra o notebook:

```bash
jupyter notebook computational_neuroscience_classes_self_study.ipynb
```

## Dados

O notebook obtém os tempos de disparo a partir de:

```text
https://osf.io/sy5xt/download
```

Os dados são carregados como um vetor onde cada elemento contém os tempos de disparo de um neurônio.

## Dependências principais

- **NumPy:** álgebra linear, arrays e simulações
- **SciPy:** assimetria, curtose e ajuste da distribuição gama
- **Matplotlib:** histogramas, gráficos raster e curvas
- **Requests:** download dos dados
- **ipywidgets:** controles interativos no notebook

## Objetivos de aprendizagem

Este projeto demonstra como conceitos matemáticos podem ser usados para representar, comparar e filtrar respostas neuronais. Também mostra como os ISIs podem ser modelados por distribuições estatísticas e como visualizações ajudam a interpretar padrões em uma população de neurônios.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
