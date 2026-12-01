# Declaração de utilização de Inteligência Artificial Generativa

**Disciplina:** Visão Computacional — Universidade Federal de Santa Catarina (UFSC)  
**Grupo:** 23  
**Projeto:** Monitoramento Espaço-Temporal de Plantas e Solo para Identificação de Possíveis Sinais de Estresse Hídrico e Anomalias na Irrigação

## 1. Ferramenta e finalidade

Foi utilizado o ChatGPT, da OpenAI, como ferramenta de apoio à análise, revisão e explicação do código, à resolução de erros, à automatização do carregamento de dados pelo GitHub, à realização de testes funcionais e à preparação da documentação técnica.

A versão final foi construída a partir do notebook do grupo, mantendo os algoritmos de visão computacional da versão adotada. A assistência do ChatGPT incluiu a proposição de trechos Python para preparação do ambiente local do Colab, obtenção automática das imagens e do arquivo `Dataset_Lettuce.zip` por HTTP, orientação para execução ordenada das células, exportação dos arquivos CSV e documentação do repositório. Esses trechos foram incorporados e testados pelos estudantes. Uma versão alternativa do notebook sugerida durante o desenvolvimento não foi adotada como base da entrega final.

## 2. Prompts registrados e contexto de utilização

Os itens a seguir são mensagens efetivamente registradas na conversa de apoio ao projeto. As citações preservam a redação original, inclusive eventuais erros de digitação. Algumas são instruções de continuidade ou pedidos de explicação, não pedidos diretos de geração de código.

| Prompt registrado | Finalidade e relação com o trabalho |
|---|---|
| “Agora diz-me no notbook em que parte utilizamos que e que e onde, porque precisamos explicar.” | Identificação e explicação das técnicas presentes no notebook. |
| “Quero subir o trabalho no github o notbook que fizemos no colab e o relatório.” | Publicação do projeto e organização dos arquivos. |
| “Como faço para carregar, o código está na nuvem no calab” | Orientação para a integração Colab–GitHub. |
| “mbora para próxima” | Continuidade da etapa de teste do notebook publicado; nesse contexto, o ChatGPT sugeriu automatizar a obtenção dos dados. |
| “# Carregar as fotografias” e “retiro isso e boto esse?” (trechos do prompt que incluía o código proposto) | Confirmação da substituição da célula de upload manual pelo download automático das quatro imagens com `urllib.request.urlretrieve`. |
| “NameError: name 'FOTOS_DIR' is not defined” (trecho do erro enviado ao ChatGPT) | Diagnóstico da falha de execução causada pela ausência da variável no ambiente recém-iniciado; orientação para executar primeiro a célula de preparação. |
| “Agora deu certo: Imagem carregada: T0.png” (trecho do relato de execução) | Confirmação do download das imagens; na sequência, foi sugerido o download automático do dataset Lettuce. |
| “como faço para testar o algoritmo?” | Orientação para executar as células e conferir máscaras, métricas e classificação. |
| “Rodei tudo e deu isso, baixei no formato pdf para teres uma ideia.” | Revisão das saídas do notebook por meio do PDF exportado. |
| “como eu daria exemplo do último slide onde mostra o diagrama de processo no código para que o pessoal possa ver na prática?” | Preparação da demonstração e explicação técnica das funções do notebook. |

### Limite do registro

Esta relação contém os prompts recuperáveis da conversa de apoio à integração e à avaliação final. Não constitui um histórico integral das interações durante a elaboração inicial do código. Antes da submissão, o grupo deve conferir as conversas de desenvolvimento de todos os integrantes, acrescentar os demais prompts efetivamente empregados na geração ou revisão de código e identificar outras ferramentas de IAGen eventualmente utilizadas. Não se deve atribuir ao ChatGPT a autoria de código de um integrante sem verificar a sua origem.

## 3. Explicação do código e verificação

O documento [EXPLICACAO_DO_CODIGO.md](EXPLICACAO_DO_CODIGO.md) apresenta a lógica dos principais trechos da versão final, incluindo entradas, operações, parâmetros, saídas, fórmulas e limitações. A explicação deve ser complementada pela demonstração dos estudantes e pela compreensão individual dos algoritmos.

Em 1 de dezembro de 2026, o grupo realizou uma execução em ambiente limpo do Google Colab, carregando os dados diretamente do GitHub. As saídas registraram quatro imagens, uma duplicata removida e três capturas distintas, com reprodução dos principais indicadores quantitativos e da análise estatística dos dados de umidade. Isso constitui avaliação funcional, não validação agronômica nem comprovação de robustez geral.

## 4. Rede neural e checkpoints

O método implementado utiliza técnicas clássicas de visão computacional e classificação por regras determinísticas. Não foram utilizadas ou treinadas redes neurais na solução final. Portanto, não existem checkpoints de modelos treinados a disponibilizar.

## 5. Responsabilidade acadêmica

O grupo deve assumir a responsabilidade pela versão entregue, pela identificação das ferramentas de IAGen e dos prompts utilizados, pela compreensão e explicação do código e pela interpretação dos resultados. A utilização de IAGen não substitui a verificação técnica nem a aprendizagem dos integrantes.
