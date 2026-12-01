# Monitoramento Espaço-Temporal de Plantas e Solo para Identificação de Possíveis Sinais de Estresse Hídrico e Anomalias na Irrigação

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

## Informações académicas

- **Universidade:** Universidade Federal de Santa Catarina (UFSC)
- **Curso:** Engenharia de Computação
- **Disciplina:** Visão Computacional
- **Professor:** Aldo von Wangenheim
- **Grupo:** 23
- **Ano:** 2026

### Integrantes

- Abraão Carlos Sacaia Manuel
- Edvaldo Teixeira Caculo
- Marcolino Araújo de Lemos

## 1. Sobre o projeto

Este projeto apresenta um protótipo de monitoramento espaço-temporal de plantas e solo utilizando técnicas clássicas de Visão Computacional.

O sistema analisa imagens RGB obtidas em diferentes momentos, extrai características visuais da vegetação e da região de interesse do solo e identifica alterações que possam estar associadas a possíveis sinais de estresse hídrico e anomalias na irrigação.

A abordagem possui caráter exploratório e não constitui um diagnóstico agronômico.

## 2. Objetivos

- Segmentar a vegetação verde em imagens RGB.
- Delimitar a região de interesse (ROI) do solo.
- Extrair características cromáticas, geométricas e de textura.
- Monitorar alterações visuais ao longo do tempo.
- Comparar capturas utilizando a distância Euclidiana.
- Gerar alertas interpretáveis mediante regras de classificação.

## 3. Técnicas de Visão Computacional

| Técnica | Aplicação |
|---|---|
| Histograma RGB | Análise da distribuição das intensidades |
| Convolução Gaussiana | Suavização da imagem |
| Espaço de cor HSV | Identificação das tonalidades verdes |
| Limiarização (Thresholding) | Segmentação da vegetação |
| Morfologia matemática | Refinamento das máscaras |
| Detector Canny | Detecção de bordas |
| Componentes conexos | Rotulação das regiões segmentadas |
| Contornos | Extração de características geométricas |
| Índice Excess Green (ExG) | Descrição cromática da vegetação |
| Região de Interesse (ROI) | Análise da região candidata a solo |
| Operador Laplaciano | Descrição da textura |
| Distância Euclidiana | Comparação temporal |
| Classificação por regras | Geração de alertas exploratórios |

## 4. Pipeline do sistema

```mermaid
graph TD
    A["Aquisição de imagens RGB"] --> B["Histogramas RGB"]
    A --> C["Filtragem Gaussiana"]
    C --> D["Conversão RGB para HSV"]
    D --> E["Limiarização"]
    E --> F["Morfologia matemática"]
    F --> G["Segmentação da vegetação"]
    G --> H["Extração de características da planta"]
    G --> I["Análise da ROI do solo"]
    A --> N["Detecção de bordas por Canny"]
    H --> J["Comparação temporal"]
    I --> J
    J --> K["Distância Euclidiana"]
    J --> L["Classificação por regras"]
    L --> M["Geração de alertas"]
```


## 5. Tecnologias utilizadas

- Python
- OpenCV
- NumPy
- Pandas
- Pillow
- Matplotlib
- Plotly
- ipywidgets
- Google Colab

## 6. Dataset

O projeto utiliza uma sequência demonstrativa de imagens RGB para a avaliação funcional do sistema.

Complementarmente, foram utilizados os registros de umidade do solo do dataset público Lettuce, que contempla condições de irrigação normal e restrição hídrica.

**Dataset:** A Dataset of Thermal Infrared (TIR) and RGB Images of Lettuces, Soil Moisture Data, and Pseudo-coloring RGB Images of the Lettuce's Stressed Areas.

- **Autores:** Fevgas et al. (2025)
- **Versão:** 2
- **Licença:** CC BY 4.0
- **Fonte:** [Mendeley Data](https://data.mendeley.com/datasets/294zk6k5wf/2)
- **DOI:** [10.17632/294zk6k5wf.2](https://doi.org/10.17632/294zk6k5wf.2)

Os dados de umidade são utilizados como contexto experimental, não como validação direta dos indicadores visuais.

## 7. Resultados obtidos

Após a exclusão de cinco arquivos duplicados, foram analisadas três imagens distintas.

| Característica | T0 | T1 | T2 |
|---|---:|---:|---:|
| Cobertura verde (%) | 20,256 | 18,043 | 13,705 |
| Índice ExG | 0,377 | 0,322 | 0,344 |
| Brilho do solo candidato | 93,170 | 98,081 | 107,408 |
| Distância Euclidiana | 0,000 | 0,029 | 0,086 |

### Principais resultados

- Redução relativa da cobertura verde de 32,34%.
- Aumento de 15,28% no brilho da região candidata a solo.
- Aumento progressivo da distância Euclidiana.
- Geração de alerta de possível estresse hídrico na última captura.

### Classificação

| Captura | Redução do verde | Alteração do brilho | Classificação |
|---|---:|---:|---|
| T0 | 0,00% | 0,00% | Referência |
| T1 | 10,93% | 5,27% | Normal (sem alerta) |
| T2 | 32,34% | 15,28% | Possível estresse hídrico |

### Análise complementar da umidade do solo

| Indicador | Irrigação normal | Restrição hídrica |
|---|---:|---:|
| Número de registros | 145 | 145 |
| Umidade média (%) | 74,70 | 58,27 |
| Umidade mínima (%) | 73 | 8 |
| Umidade máxima (%) | 78 | 77 |

Os resultados demonstram diferenças entre os tratamentos experimentais do dataset Lettuce, complementando a contextualização do problema investigado.

## 8. Como executar o projeto

O projeto possui carregamento automatizado das imagens e do dataset Lettuce diretamente deste repositório GitHub.

Não é necessário baixar ou carregar manualmente os arquivos, nem configurar o Google Drive.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbraaoSacaia/monitoramento-espaco-temporal-plantas-solo/blob/main/Grupo23_Projeto_visao_computacional.ipynb)

### Instruções de execução

1. Clique no botão Open in Colab.
2. Conecte-se ao ambiente de execução.
3. Acesse Ambiente de execução → Executar tudo.
4. As imagens RGB serão carregadas automaticamente do GitHub.
5. O dataset Lettuce será baixado, extraído e organizado automaticamente.
6. Selecione a planta e a fotografia desejada.
7. Confira os parâmetros HSV e a região de interesse (ROI).
8. Clique em Analisar planta para realizar a comparação temporal.
9. Selecione uma captura e clique em Comparar fotografias.
10. Clique em Atualizar alertas para visualizar a classificação final.

### Arquivos de resultados

Os resultados da análise são exportados automaticamente em formato CSV durante a execução do notebook.

- [Características extraídas](Resultados/planta_02/caracteristicas_simplificadas.csv)
- [Alertas e classificação](Resultados/planta_02/alertas.csv)

O carregamento automático dos dados foi testado no Google Colab, reproduzindo os principais resultados quantitativos da implementação original.

É necessária uma conexão à internet para o carregamento dos dados.

Os arquivos de entrada devem ser carregados novamente quando uma nova sessão do Colab for iniciada.

### Parâmetros utilizados na avaliação

| Parâmetro | Valor |
|---|---:|
| H mínimo | 25 |
| H máximo | 100 |
| S mínimo | 35 |
| V mínimo | 25 |
| Kernel Gaussiano | 5 × 5 |
| Kernel morfológico | 5 × 5 |
| Limiar de redução da cobertura verde | 15% |
| Limiar de alteração do brilho do solo | 20% |
| ROI - X início | 0,20 |
| ROI - X fim | 0,80 |
| ROI - Y início | 0,70 |
| ROI - Y fim | 0,95 |

Os limiares de classificação são ajustáveis e possuem caráter experimental.

## 9. Limitações

- Sensibilidade às condições de iluminação e enquadramento.
- Segmentação concentrada na vegetação verde.
- Possível interferência do vaso e do fundo na análise do solo.
- Quantidade reduzida de imagens na avaliação funcional.
- Limiares de classificação não calibrados experimentalmente.
- Ausência de validação agronômica direta.
- Monitoramento espacial por setores ainda não implementado.

## 10. Trabalhos futuros

- Ampliação do conjunto de imagens.
- Aperfeiçoamento da segmentação da vegetação e do solo.
- Integração com sensores de umidade.
- Calibração experimental dos limiares.
- Monitoramento de diferentes setores agrícolas.
- Validação em ambientes reais de cultivo.

## 11. Relatório técnico

O relatório técnico final será disponibilizado neste repositório após a revisão académica.

## 12. Conclusão

O projeto demonstra a aplicação de técnicas clássicas de Visão Computacional no monitoramento agrícola, permitindo extrair características visuais, acompanhar alterações temporais e gerar alertas exploratórios de forma interpretável.

A abordagem desenvolvida apresenta potencial como ferramenta auxiliar no monitoramento de plantas e solo, sem substituir medições diretas de umidade ou avaliações agronômicas.

## 13. Utilização de Inteligência Artificial Generativa

O projeto contou com o auxílio do ChatGPT, da OpenAI, durante a análise e revisão do código, a resolução de erros, a automatização do carregamento dos dados e a elaboração da documentação técnica.

Em conformidade com as orientações da disciplina, disponibilizamos os seguintes documentos:

- [Declaração de utilização de IAGen e registro dos prompts](USO_IAGEN.md)
- [Explicação detalhada do código implementado](EXPLICACAO_DO_CODIGO.md)

## 14. Redes neurais e checkpoints

A solução utiliza técnicas clássicas de Visão Computacional e classificação por regras determinísticas.

Não foram utilizadas ou treinadas redes neurais. Portanto, não se aplica a disponibilização de checkpoints de modelos treinados.


---

**Projeto académico — Grupo 23**

Universidade Federal de Santa Catarina (UFSC)

Engenharia de Computação | Visão Computacional | 2026
