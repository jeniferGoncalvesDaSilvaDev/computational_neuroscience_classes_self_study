# Neurociência Computacional - estudo prático

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jeniferGoncalvesDaSilvaDev/computational_neuroscience_classes_self_study/blob/main/computational_neuroscience_classes_self_study.ipynb)

Este repositório reúne estudos práticos de neurociência computacional em um único notebook Jupyter. Todo o conteúdo está em português e combina teoria, código e gráficos interativos.

O objetivo é aprender de forma aplicada:

- como curvas de resposta neuronal podem ser analisadas com álgebra linear;
- como organizar e interpretar registros de disparos;
- como intervalos entre disparos podem ser descritos por distribuições estatísticas;
- como simular neurônios com modelos simples;
- como comparar modelos e interpretar entropia e probabilidade.

## Conteúdo do notebook

### 1. Álgebra linear aplicada a neurônios

O notebook cria 8 curvas de sintonia artificiais em 16 direções de movimento. Cada curva representa a taxa de disparo de um neurônio em uma direção, seguindo um modelo cosseno.

Você verá:

- cálculo do posto da matriz de curvas de sintonia;
- a explicação de por que 8 neurônios podem ocupar apenas 3 dimensões;
- implementação manual do processo de Gram-Schmidt;
- comparação com a decomposição QR do NumPy;
- projeção de sinais ruidosos sobre o subespaço neuronal;
- comparação dos resultados por RMSE, rugosidade, altura e posição do pico;
- análise da projeção como matriz circulante e comparação com uma média móvel;
- simulação de ruído gaussiano, Poisson e binomial;
- efeito do número de neurônios na redução do ruído.

### 2. Dados reais de atividade neuronal

O notebook baixa automaticamente um conjunto público com a atividade de 734 neurônios. Os tempos de disparo são representados como vetores: cada posição indica o instante, em segundos, em que um neurônio disparou.

Você verá:

- estrutura e tamanho dos dados;
- quantidade total de disparos por neurônio;
- média, mediana, desvio padrão, assimetria e curtose;
- histogramas da população;
- intervalos entre disparos (ISI);
- ajuste de distribuições exponencial e gama;
- gráficos raster de neurônios individuais e da população.

### 3. Modelos de neurônios

O notebook implementa modelos progressivamente mais completos:

- neurônio linear *integrate-and-fire*;
- modelo *Leaky Integrate-and-Fire* (LIF);
- entradas excitatórias e inibitórias;
- períodos refratários ajustados pela distribuição gama;
- comparação entre taxas de disparo do modelo LIF e da população real;
- entropia de distribuições de probabilidade;
- demonstração Bayesiana interativa baseada em ISI e período refratário.

O notebook também inclui controles interativos com `ipywidgets` e visualizações com Matplotlib.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| [`computational_neuroscience_classes_self_study.ipynb`](computational_neuroscience_classes_self_study.ipynb) | Notebook principal com aulas, códigos, simulações e gráficos |
| [`LICENSE`](LICENSE) | Licença MIT |
| [`README.md`](README.md) | Guia rápido do projeto |

## Como executar

### Opção recomendada: Google Colab

Use o botão **Abrir no Colab** no topo desta página. Depois:

1. Faça uma cópia ou abra o notebook.
2. Execute uma célula por vez, na ordem.
3. Aguarde a instalação das dependências específicas do Colab, quando solicitada.
4. O conjunto de dados é baixado automaticamente pelo notebook.

Algumas células dependem de variáveis criadas nas células anteriores, por isso não é recomendado executar somente uma célula isolada sem ter preparado o ambiente.

### Opção local: Jupyter

Requisitos:

- Python 3.9 ou superior;
- Jupyter Notebook ou JupyterLab.

No terminal:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter numpy scipy matplotlib requests ipywidgets
jupyter notebook computational_neuroscience_classes_self_study.ipynb
```

No Windows, ative o ambiente virtual com:

```bash
.venv\Scripts\activate
```

Para executar no Jupyter os exemplos específicos do Colab:

```python
%pip install vibecheck datatops
```

## Caminho sugerido de estudo

Para iniciantes, execute o notebook nesta ordem:

1. Entenda as curvas de sintonia e a matriz das respostas.
2. Observe como o posto e o Gram-Schmidt reduzem um conjunto a uma base.
3. Compare os sinais originais, ruidosos e projetados.
4. Baixe e inspecione o conjunto de dados de disparos.
5. Compare histogramas, estatísticas e intervalos entre disparos.
6. Ajuste distribuições exponencial e gama.
7. Experimente o modelo linear e o modelo LIF.
8. Compare os modelos e explore as visualizações interativas.

## Dependências principais

| Biblioteca | Uso no projeto |
| --- | --- |
| **NumPy** | Arrays, álgebra linear, FFT e geração aleatória |
| **SciPy** | Estatísticas e ajustes de distribuições |
| **Matplotlib** | Histogramas, gráficos raster e simulações |
| **Requests** | Download do conjunto de dados |
| **ipywidgets** | Controles interativos no notebook |
| **vibecheck / datatops** | Recursos auxiliares disponíveis em células do Colab |

## Origem dos dados

Os tempos de disparo são obtidos automaticamente a partir de:

```text
https://osf.io/sy5xt/download
```

Nenhum arquivo de dados precisa ser baixado manualmente.

## Conceitos básicos

- **Curva de sintonia:** resposta média de um neurônio conforme varia uma característica do estímulo.
- **Gram-Schmidt:** método para construir vetores ortogonais a partir de um conjunto de vetores.
- **Posto:** número de direções independentes presentes em uma matriz.
- **ISI:** intervalo de tempo entre dois disparos consecutivos.
- **Poisson:** modelo comum para eventos que acontecem ao acaso em uma taxa média.
- **LIF:** modelo que acumula entradas elétricas e gera um disparo quando um limiar é alcançado.
- **Período refratário:** intervalo após um disparo em que o neurônio demora para voltar ao estado inicial.
- **Entropia:** medida da incerteza ou quantidade de informação de uma distribuição.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
