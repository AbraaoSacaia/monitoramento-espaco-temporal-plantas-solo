# Explicação técnica do código — Grupo 23

**Disciplina:** Visão Computacional — UFSC  
**Notebook:** `Grupo23_Projeto_visao_computacional.ipynb`  
**Base:** versão final executada no Colab em 1 de dezembro de 2026 (registro `ttt.pdf`).

O documento descreve o código efetivamente presente na versão final, incluindo os trechos de integração com o GitHub sugeridos pelo ChatGPT. Não é uma atribuição de autoria das demais funções a uma ferramenta de IA. O grupo deve conferir e explicar o código com suas próprias palavras.

## 1. Preparação e carregamento automático dos dados

O notebook importa Python, OpenCV (`cv2`), NumPy, Pandas, Pillow, Matplotlib, Plotly, ipywidgets e utilitários da biblioteca padrão. `Path` representa os caminhos; `mkdir(parents=True, exist_ok=True)` cria diretórios intermediários sem falhar se já existirem. `ROOT` aponta para `/content/Projeto_Visao_Computacional`, armazenamento temporário do Colab. `FOTOS_DIR` e `RESULTADOS_DIR` organizam os dados e as saídas. A célula de preparação deve ser executada antes das células que dependem dessas variáveis.

### Carregamento das imagens (trecho sugerido com apoio do ChatGPT)

```python
import urllib.request

BASE_URL = (
    "https://raw.githubusercontent.com/"
    "AbraaoSacaia/"
    "monitoramento-espaco-temporal-plantas-solo/main"
)
pasta_planta = FOTOS_DIR / "planta_02"
pasta_planta.mkdir(parents=True, exist_ok=True)

for nome in ["T0.png", "T1.png", "T2.png", "T3.png"]:
    url = f"{BASE_URL}/Fotos_Proprias/planta_02/{nome}"
    destino = pasta_planta / nome
    urllib.request.urlretrieve(url, destino)
    print(f"Imagem carregada: {nome}")

print("\nCarregamento concluído!")
```

`BASE_URL` identifica o conteúdo bruto do repositório público na branch `main`. O laço percorre os quatro nomes; a f-string monta a URL de cada arquivo e o operador `/` de `Path` monta o caminho local. `urlretrieve` solicita o arquivo pela rede e grava os bytes no destino. A mensagem de sucesso é emitida após a chamada retornar. Esse trecho substitui `files.upload()`, que exigia seleção manual. Não realiza processamento de imagens. Depende de internet, arquivos acessíveis e nomes corretos; uma falha de rede pode interromper a célula.

### Carregamento do dataset (trecho sugerido com apoio do ChatGPT)

```python
url_dataset = f"{BASE_URL}/Dataset_Lettuce.zip"
urllib.request.urlretrieve(url_dataset, "Dataset_Lettuce.zip")
print("Dataset Lettuce carregado com sucesso!")
```

O arquivo compactado é salvo no diretório de trabalho. A célula seguinte usa `zipfile.ZipFile` e `extractall` para extrair o ZIP conhecido do projeto em `/content/lettuce_temp`. `rglob("Soil_Data")` localiza a pasta e `.parent` determina a raiz do dataset. `shutil.copytree(..., dirs_exist_ok=True)` copia a estrutura para `ROOT / "Dataset_Lettuce"`. A conferência lista 26 arquivos em RAW, 1 em Soil_Data e 78 em Stressed, identificando `Soil_Moisture_Values.csv`. A extração e a cópia não são etapas de treinamento. A execução em uma nova sessão recria os arquivos locais; o repositório permanece intacto.

## 2. Seleção e leitura da fotografia

`ipywidgets.Dropdown` seleciona a planta e a imagem. `atualizar_fotos()` filtra os arquivos pelas extensões aceitas e atualiza o seletor. `ler_rgb(caminho, max_lado=1100)` usa Pillow, corrige a orientação EXIF, converte para RGB e, se necessário, reduz proporcionalmente as dimensões, limitando o maior lado a 1100 pixels. `np.array(im)` retorna a matriz RGB. O EXIF é utilizado para orientação, não para validar datas de captura. O número T do nome estabelece a ordem temporal.

## 3. Histogramas RGB

O código percorre os canais R, G e B. `rgb[:,:,i].ravel()` transforma cada canal em vetor de intensidades. `hist(..., bins=256, range=(0,256))` conta os pixels nos níveis 0 a 255. Os histogramas ajudam a inspecionar distribuição de cor e iluminação, mas não determinam a saúde da planta nem são usados como entrada direta das regras finais.

## 4. Filtragem, HSV e morfologia matemática

`segmentar_verde()` aplica `cv2.GaussianBlur(rgb,(5,5),0)` para suavizar variações locais por convolução com um kernel gaussiano. `cv2.cvtColor(..., cv2.COLOR_RGB2HSV)` converte a imagem para matiz (H), saturação (S) e valor (V). `cv2.inRange` seleciona pixels no intervalo `[Hmin,Smin,Vmin]` a `[Hmax,255,255]`, formando máscara binária. Na avaliação, Hmin=25, Hmax=100 (escala OpenCV 0–179), Smin=35 e Vmin=25 (escala 0–255).

`np.ones((k,k),np.uint8)` define um elemento estruturante quadrado (k=5 na avaliação). `MORPH_OPEN` realiza erosão seguida de dilatação, reduzindo pequenas regiões; `MORPH_CLOSE` realiza dilatação seguida de erosão, preenchendo pequenas falhas. `mascara>0` converte a máscara para valores booleanos. A interface mostra original, suavização, máscara bruta, máscara refinada e sobreposição. `100*mask.mean()` calcula a porcentagem de pixels classificados como verdes. A máscara não representa necessariamente toda a planta, especialmente folhas amarelas ou secas.

## 5. Canny, rotulação e geometria

`cv2.Canny` é aplicado à imagem em cinza suavizada, com limiares 50 e 150, para visualizar bordas. `connectedComponentsWithStats` rotula regiões conectadas na máscara, com conectividade 8; `n-1` desconsidera o fundo. `findContours` com `RETR_EXTERNAL` identifica contornos externos. A área é a soma dos pixels verdadeiros da máscara, em pixels quadrados; o perímetro é a soma dos comprimentos dos contornos em pixels, calculada por `arcLength`. A rotulação não é empregada para contar folhas individualmente. Na imagem T0, a saída registra 23556 pixels de área, perímetro de 1568,01 pixels e 3 componentes.

## 6. Características cromáticas e cobertura verde

`caracteristicas_rgb` calcula médias dos canais RGB, saturação e valor na região verde. A cobertura é `100*mask.mean()`. Os canais são divididos por 255 antes de calcular `exg = 2*G - R - B`. A média de ExG é obtida apenas nos pixels da máscara verde. Se a máscara estiver vazia, os atributos que exigem pixels válidos podem retornar `NaN`.

O ExG é um descritor cromático, não uma medição da umidade nem um gatilho direto da classificação final. Não há cálculo de Lab, amarelecimento, compacidade ou razão de aspecto na versão final.

## 7. Região de interesse do solo (ROI)

`extrair_solo` converte coordenadas relativas em índices da imagem. A ROI utilizada é retangular: X de 0,20 a 0,80 da largura e Y de 0,70 a 0,95 da altura. `rgb[y1:y2,x1:x2]` extrai o recorte. `~segmentar_verde(...)[y1:y2,x1:x2]` identifica os pixels não verdes dentro da ROI, considerados candidatos a solo. A rotina rejeita recortes inválidos ou com menos de 20 pixels válidos.

O brilho é a média das intensidades em cinza dos pixels válidos; o contraste é o desvio padrão; a textura é a variância da resposta do Laplaciano no interior da máscara erodida, reduzindo efeitos de borda. Também são calculadas médias RGB e contagem de pixels válidos. A ROI pode conter vaso e fundo; não existe segmentação semântica do solo nem estimativa direta de umidade.

## 8. Comparação temporal e distância Euclidiana

`ordem()` usa expressão regular para identificar o número após T no nome do arquivo. A análise percorre as imagens em ordem; arquivos sem marcador T são ignorados. `hashlib.sha256(str(rgb.shape).encode()+rgb.tobytes())` calcula uma assinatura sobre dimensões e bytes da imagem processada. Um conjunto (`vistos`) registra assinaturas já processadas; se uma assinatura se repete, a captura é ignorada. O método detecta duplicatas exatas no espaço de imagem processado, não imagens apenas semelhantes.

Cada captura válida gera um registro com atributos de cor, solo e geometria. O vetor utilizado na distância tem dois componentes normalizados:

```python
X = df[['proporcao_verde_pct','brilho_solo']].to_numpy() / np.array([100,255])
df['distancia'] = np.linalg.norm(X-X[0], axis=1)
```

A divisão por 100 e 255 coloca cobertura e brilho em escalas comparáveis. `X[0]` representa a primeira captura válida. A norma Euclidiana calcula a raiz da soma dos quadrados das diferenças de cada componente. A distância é zero na referência e cresce conforme os dois atributos se afastam dela; não identifica a causa das alterações. O ExG não integra esse vetor. A tabela é exportada sem a coluna de caminho local em `Resultados/planta_02/caracteristicas_simplificadas.csv`.

| Captura | Cobertura verde (%) | ExG | Brilho da ROI | Distância |
|---|---:|---:|---:|---:|
| T0 | 20,256 | 0,377 | 93,170 | 0,000 |
| T1 | 18,043 | 0,322 | 98,081 | 0,029 |
| T2 | 13,705 | 0,344 | 107,408 | 0,086 |

A imagem T3 foi excluída por duplicação. Restaram três capturas únicas.

## 9. Comparação lado a lado e alertas exploratórios

A função `comparar` recupera a referência e a captura selecionada, processa ambas com os mesmos parâmetros armazenados em `cache_temporal` e apresenta imagens RGB, máscaras verdes e recortes da ROI. A diferença absoluta é obtida subtraindo o valor inicial do valor selecionado. Entre T0 e T2, a cobertura mudou em −6,551 pontos percentuais e o brilho em +14,238 níveis de intensidade. Não se trata de uma medição direta de estresse hídrico.

A seção 9.1 apresenta um alerta opcional baseado na variação relativa de verde, com limiar didático inicial de 10%. A saída dessa seção não está registrada no PDF do teste final; não deve ser apresentada como teste integralmente verificado. O classificador principal é o da seção 10.

## 10. Classificação por regras determinísticas

Para a cobertura verde, calcula-se a redução relativa: `100*(v-PVt)/v`, em que `v` é a cobertura inicial. Para o brilho, calcula-se a mudança relativa: `100*(Bt-b)/b`, em que `b` é o brilho inicial. O algoritmo trata valores inválidos como indeterminados, aplica primeiro a regra do solo e depois a da vegetação. A primeira captura recebe a classe Referência.

```python
def classificar(queda,mudanca,lv=15,ls=20):
    if not np.isfinite([queda,mudanca]).all():
        return 'Indeterminado'
    if abs(mudanca)>=ls:
        return 'Possível anomalia na irrigação'
    if queda>=lv:
        return 'Possível estresse hídrico'
    return 'Normal (sem alerta)'
```

Os limiares de 15% e 20% são ajustáveis e não calibrados agronomicamente. Em T2, a redução verde foi 32,34% e a mudança do brilho foi 15,28%. Assim, a regra da vegetação foi satisfeita e a do solo não, produzindo o alerta de possível estresse hídrico. T1 ficou sem alerta. `alertas.csv` registra indicadores, classes, sinalizadores e limiares. A distância Euclidiana e o ExG são informativos, não entram diretamente na função `classificar`.

## 12. Dataset Lettuce: contexto experimental

O código localiza exatamente um CSV oficial de umidade, verifica as colunas, renomeia os campos de horário e condições experimentais, converte datas e valores numéricos, filtra valores fora de 0–100 e ordena cronologicamente. `describe()` fornece estatísticas descritivas e Plotly apresenta a evolução temporal. Foram registrados 145 valores por condição, com médias de 74,70% (irrigação normal) e 58,27% (restrição hídrica). Os mínimos são 73% e 8%, respectivamente. O dataset não foi usado para treinar uma rede neural nem para validar diretamente os indicadores da sequência RGB demonstrativa.

Fonte do dataset: https://doi.org/10.17632/294zk6k5wf.2

## Teste funcional e limitações

O carregamento automático foi testado em um novo ambiente do Colab e os principais resultados foram reproduzidos. Algumas saídas interativas ficaram cortadas na exportação em PDF; a confirmação integral de todos os gráficos e da seção opcional 9.1 exige inspeção no Colab. O protótipo é sensível a iluminação, enquadramento, seleção da ROI e limiares; utiliza poucas capturas e não implementa monitoramento por setores agrícolas. Os resultados não demonstram acurácia diagnóstica, robustez generalizada ou causalidade hídrica.

Não foram utilizadas redes neurais na versão final; checkpoints não se aplicam. O registro da utilização de IAGen encontra-se em [USO_IAGEN.md](USO_IAGEN.md).
