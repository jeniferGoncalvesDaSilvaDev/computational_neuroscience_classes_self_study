# Neurociência Computacional: estudo prático

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jeniferGoncalvesDaSilvaDev/computational_neuroscience_classes_self_study/blob/main/computational_neuroscience_classes_self_study.ipynb)

Este repositório contém um notebook Jupyter em português para aprender
neurociência computacional pela prática. Ele combina conceitos teóricos,
cálculos com Python, simulações e gráficos interativos.

O notebook apresenta uma progressão didática:

1. como representar neurônios e suas respostas;
2. como analisar dados reais de potenciais de ação;
3. como ajustar modelos estatísticos aos intervalos entre disparos;
4. como simular neurônios com modelos matemáticos;
5. como medir entropia e aplicar raciocínio bayesiano;
6. como amostrar, reconstruir e identificar aliasing em sinais.

Não é necessário conhecer neurociência ou programação avançada antes de
começar. Os exemplos foram organizados para que cada célula construa
conceitos usados nas células seguintes.

## Para quem é este projeto

- estudantes iniciando em neurociência computacional;
- estudantes de ciência de dados que querem trabalhar com dados reais;
- programadores aprendendo NumPy, SciPy e visualização científica;
- pessoas que querem comparar modelos estatísticos e modelos biofísicos;
- quem deseja um material interativo para autoestudo em português.

## O que existe no notebook

| Parte | Conteúdo principal |
| --- | --- |
| **Álgebra linear neuronal** | Curvas de sintonia, matriz de respostas, posto, Gram-Schmidt, decomposição QR, projeções e redução de ruído |
| **Análise de disparos** | Estrutura dos dados, histograma de disparos, ISI, estatísticas, ajuste exponencial e gama |
| **Modelos de neurônios** | Neurônio linear, Leaky Integrate-and-Fire, entradas excitatórias e inibitórias e período refratário |
| **Probabilidade e entropia** | Distribuições PMF, entropia de Shannon, estimativas frequentistas e demonstração bayesiana |
| **Processamento de sinais** | Onda senoidal, amostragem, reconstrução com `sinc`, frequência de Nyquist e aliasing |

## Arquivos do repositório

| Arquivo | Função |
| --- | --- |
| [`computational_neuroscience_classes_self_study.ipynb`](computational_neuroscience_classes_self_study.ipynb) | Notebook principal com teoria, código, simulações e gráficos |
| [`README.md`](README.md) | Guia de estudo e instruções de execução |
| [`LICENSE`](LICENSE) | Licença MIT |

## Como executar

### Opção 1: Google Colab — recomendada para iniciantes

Use o botão **Abrir no Colab** no topo desta página.

1. Abra o notebook no Google Colab.
2. Faça uma cópia em sua conta do Google, se desejar salvar alterações.
3. Escolha **Ambiente de execução > Executar tudo** para executar o notebook inteiro.
4. Para estudar com mais controle, use **Shift + Enter** em cada célula.
5. Execute as células na ordem; algumas células reutilizam arrays, funções e
   gráficos criados anteriormente.

O notebook contém uma célula que tenta instalar `vibecheck` e `datatops`. Elas
são usadas em recursos auxiliares específicos do Colab e não são necessárias
para compreender o núcleo das simulações.

### Opção 2: Jupyter Notebook ou JupyterLab

Requisitos:

- Python 3.9 ou superior;
- Jupyter Notebook ou JupyterLab;
- acesso à internet para baixar o conjunto de dados.

No Linux ou macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter numpy scipy matplotlib requests ipywidgets
jupyter notebook computational_neuroscience_classes_self_study.ipynb
```

No Windows:

```powershell
py -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install jupyter numpy scipy matplotlib requests ipywidgets
jupyter notebook computational_neuroscience_classes_self_study.ipynb
```

O notebook usa principalmente NumPy, SciPy, Matplotlib, Requests e ipywidgets.
`vibecheck` e `datatops` são dependências auxiliares executadas em células
marcadas para o ambiente Colab.

## Caminho sugerido de estudo

### Rota rápida

Se tiver pouco tempo, execute nesta ordem:

1. gere e visualize as curvas de sintonia;
2. observe o resultado do posto e do Gram-Schmidt;
3. compare os dados reais de disparo;
4. ajuste uma distribuição gama aos ISI;
5. execute uma simulação LIF;
6. calcule entropias;
7. explore a demonstração de amostragem.

### Rota detalhada para iniciantes

#### 1. Álgebra linear aplicada a neurônios

O notebook cria oito curvas de sintonia artificiais em dezesseis direções.
Cada curva segue uma relação cosseno:

```text
taxa = linha de base + ganho × cos(direção - direção preferida)
```

Isso significa que o neurônio dispara mais intensamente próximo da direção
preferida e menos intensamente em direções opostas.

O notebook mostra:

- como construir uma matriz com linhas correspondentes aos neurônios;
- como calcular o posto da matriz;
- por que curvas construídas com cosseno podem ocupar menos dimensões do que
  o número de neurônios;
- como implementar Gram-Schmidt passo a passo;
- como comparar uma implementação manual com `numpy.linalg.qr`;
- como projetar respostas ruidosas no subespaço obtido;
- como medir RMSE, comprimento do arco, altura e posição dos picos;
- como analisar o projetor como matriz circulante e compará-lo a uma média móvel;
- como avaliar ruídos gaussiano, Poisson e binomial;
- como o número de neurônios influencia a redução do ruído.

**Ideia central:** projetar os dados em um subespaço pode remover parte do
ruído sem mudar toda a estrutura da resposta. O posto informa quantas
direções independentes a população realmente representa.

#### 2. Dados reais de atividade neuronal

O conjunto de dados é baixado automaticamente de:

```text
https://osf.io/sy5xt/download
```

Não é necessário baixar o arquivo manualmente. Cada elemento de
`spike_times` representa um neurônio e contém um vetor NumPy com os momentos
em que esse neurônio disparou.

Por exemplo:

```python
len(spike_times)       # quantidade de neurônios
spike_times[0].shape   # quantidade de disparos do neurônio 0
spike_times[0][0]      # primeiro instante registrado desse neurônio
```

O notebook calcula:

- número total de neurônios;
- quantidade de disparos por neurônio;
- média, mediana, desvio padrão, assimetria e curtose;
- histogramas da população;
- intervalos entre disparos consecutivos, chamados **ISI**;
- ajustes das distribuições exponencial e gama;
- gráficos raster de neurônios individuais e da população.

**Dica para a leitura dos gráficos:** em um raster plot, o eixo horizontal
representa o tempo e cada ponto representa um potencial de ação. Cada linha
costuma representar um neurônio ou uma repetição experimental.

#### 3. Modelos lineares e modelo LIF

O notebook começa com um modelo linear de integração e dispara um potencial
de ação quando o potencial acumulado ultrapassa um limiar.

Em seguida, implementa o modelo **Leaky Integrate-and-Fire (LIF)**. Neste
modelo, o potencial recebe entradas ao longo do tempo, mas vazamento faz com
que o potencial decaia em direção ao valor de repouso.

O código também demonstra:

- entradas excitatórias que aproximam o potencial do limiar;
- entradas inibitórias que afastam o potencial do limiar;
- reinicialização do potencial após um disparo;
- período refratário obtido com uma distribuição gama;
- taxa de disparo em Hertz;
- comparação entre o LIF e as taxas estimadas na população real.

**Diferença importante:** o modelo LIF é mais simples que uma descrição
completa de um neurônio biológico. Ele mantém aspectos úteis de integração,
limiar e vazamento sem representar todos os canais e mecanismos celulares.

#### 4. Entropia e inferência bayesiana

Potenciais de ação são eventos discretos. Para resumir padrões de uma
população, o notebook usa distribuições de probabilidade.

O notebook mostra:

- construção de uma PMF a partir das contagens observadas;
- cálculo da entropia de Shannon;
- comparação entre distribuições;
- taxa de disparo frequentista;
- ajuste de uma distribuição gama aos ISI;
- uma demonstração bayesiana com ISI e período refratário;
- gráficos interativos com `ipywidgets`.

A entropia mede incerteza: uma distribuição concentrada em poucos resultados
tem menor entropia do que uma distribuição distribuída por muitos resultados.

Na abordagem bayesiana, uma crença inicial é atualizada com dados observados.
O notebook usa isso para comparar como ISI e período refratário podem modificar
a probabilidade associada à atividade neuronal.

#### 5. Onda senoidal, amostragem e reconstrução

A última parte do notebook trata sinais contínuos e discretos:

- define uma onda senoidal com amplitude, frequência e fase;
- transforma a onda contínua em uma sequência de amostras;
- compara diferentes frequências de amostragem;
- reconstrói o sinal com uma soma de funções `sinc`;
- calcula o erro entre o sinal original e a reconstrução;
- demonstra aliasing;
- explora o limite da amostragem ideal.

Uma função `sinc` normalizada pode ser escrita como:

\[
\operatorname{sinc}(u)=
\begin{cases}
\dfrac{\sin(\pi u)}{\pi u}, & u \neq 0,\\
1, & u = 0.
\end{cases}
\]

O **critério de Nyquist** afirma que, para um sinal limitado em banda, a
frequência de amostragem ideal deve ser maior que duas vezes a frequência mais
alta do sinal. Quando esse limite não é respeitado, diferentes frequências
podem produzir as mesmas amostras — fenômeno chamado de **aliasing**.

## Conceitos essenciais

| Conceito | Explicação curta |
| --- | --- |
| **Curva de sintonia** | Relação entre uma característica do estímulo e a resposta média do neurônio |
| **Posto** | Número de direções linearmente independentes em uma matriz |
| **Span** | Conjunto de todas as combinações possíveis dos vetores usados como base |
| **Gram-Schmidt** | Processo que cria vetores ortogonais a partir de um conjunto de vetores |
| **Projeção** | Representação de um vetor dentro de um subespaço menor |
| **Spikes ou potenciais de ação** | Eventos discretos usados como unidade básica da atividade neural |
| **ISI** | Intervalo de tempo entre dois potenciais de ação consecutivos |
| **Poisson** | Processo probabilístico comum para modelar eventos aleatórios em uma taxa média |
| **Gama** | Distribuição flexível usada para ajustar intervalos positivos, como ISI |
| **LIF** | Modelo que acumula entradas elétricas, perde carga e dispara ao atingir um limiar |
| **Período refratário** | Intervalo após o disparo em que o neurônio demora para voltar ao estado inicial |
| **PMF** | Função que atribui probabilidade a cada valor discreto |
| **Entropia** | Medida de incerteza ou variedade em uma distribuição |
| **Sinc** | Função usada na teoria de reconstrução ideal de sinais amostrados |
| **Aliasing** | Erro em que uma frequência alta aparece como uma frequência menor após a amostragem |

## Dependências principais

| Biblioteca | Uso |
| --- | --- |
| **NumPy** | Arrays, operações vetorizadas, álgebra linear e geração aleatória |
| **SciPy** | Estatísticas, ajustes de distribuições e funções científicas |
| **Matplotlib** | Histogramas, gráficos raster e visualizações |
| **Requests** | Download do conjunto de dados |
| **ipywidgets** | Controles interativos |
| **Jupyter** | Execução célula por célula |

## Solução de problemas

### Uma célula usa uma variável que não existe

Execute as células anteriores. O notebook usa estado compartilhado: uma célula
pode criar funções, arrays ou resultados usados em outra.

### Os widgets não aparecem

Confirme que `ipywidgets` está instalado e reinicie o kernel. No Jupyter
Notebook clássico, pode ser necessário habilitar a extensão; no JupyterLab,
atualize o ambiente e reinicie o servidor.

### O conjunto de dados não é baixado

Confirme que o ambiente tem acesso à internet e execute novamente a célula
que usa `requests.get('https://osf.io/sy5xt/download')`.

### A execução local não consegue importar SciPy ou Matplotlib

Ative primeiro o ambiente virtual e instale novamente as dependências:

```bash
python -m pip install --upgrade numpy scipy matplotlib
```

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
