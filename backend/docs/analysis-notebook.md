# Notebook `analysis.ipynb`

O notebook [`backend/notebooks/analysis.ipynb`](../notebooks/analysis.ipynb) implementa o fluxo experimental de classificação de radiografias do tórax em duas classes: **normal** (rótulo `0`) e **COVID-19** (rótulo `1`).

## Fluxo de execução

1. **Leitura das imagens:** procura `datasets/covid` e `datasets/normal` a partir do diretório de execução e seus diretórios ancestrais. Lê arquivos JPG, JPEG, PNG e BMP e fixa a semente aleatória em `42`. A saída já registrada no notebook contabiliza 280 imagens: 140 por classe.
2. **Pré-processamento:** converte cada imagem para escala de cinza, redimensiona para `224 × 224` e grava a versão PNG em `datasets/preprocessed/covid` ou `datasets/preprocessed/normal`.
3. **Dataset e divisão:** cria tensores normalizados e divide cada classe separadamente em treino (70%), validação (15%) e teste (15%). Com 140 imagens por classe, a divisão exibida é de 196 imagens para treino, 42 para validação e 42 para teste.
4. **Modelo:** carrega a DenseNet-121 com pesos pré-treinados `densenet121-res224-all`, fornecidos pelo TorchXRayVision. Substitui o classificador por uma saída binária; congela os demais pesos e libera o `denseblock4`, `norm5` e o classificador para fine-tuning.
5. **Fine-tuning:** usa `BCEWithLogitsLoss` e AdamW, com taxas de aprendizado menores nas camadas ajustadas da DenseNet do que no classificador. O treinamento tem limite de 10 épocas e parada antecipada após 3 épocas sem melhora na perda de validação; ao final, restaura os melhores pesos de validação.
6. **Salvamento do modelo:** salva os pesos em CPU em `backend/models/densenet121_covid_vN.pt`, escolhendo a próxima versão disponível.
7. **Avaliação:** aplica sigmoid às saídas e usa limiar `0.5` para gerar a matriz de confusão no conjunto de teste. Calcula acurácia, precisão, recall e especificidade.
8. **Registro:** acrescenta ao arquivo `backend/results/model_results.csv` o nome da versão, os valores TP/TN/FP/FN e as métricas.

## Observações e limitações

- As células devem ser executadas em ordem. O diretório de trabalho precisa permitir encontrar `datasets/covid` e `datasets/normal`; abrir o Jupyter a partir de `backend/` satisfaz essa busca.
- As imagens pré-processadas e o modelo pré-treinado podem consumir espaço em disco. Os pesos iniciais do TorchXRayVision podem exigir acesso à rede na primeira execução.
- Os valores já presentes no CSV (incluindo métricas de 1,0) descrevem somente as execuções registradas e este conjunto de teste. Não são evidência de desempenho clínico nem de generalização. O dataset é pequeno, e não há avaliação externa ou validação clínica descrita no notebook.
- O modelo é um protótipo acadêmico e não deve ser utilizado para decisões médicas.
