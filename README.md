# **[CovidScan-AI](https://github.com/Pedrh316/CovidScan-AI)**

Projeto acadêmico de processamento de imagens para classificação binária de radiografias PA do tórax entre as classes **COVID-19** e **normal**. O treinamento e a avaliação estão implementados no notebook `backend/notebooks/analysis.ipynb`.

> **Aviso:** este projeto é experimental e educacional. As métricas e previsões não devem ser usadas para diagnóstico, triagem ou decisões clínicas.

## Estrutura

```text
.
├── README.md
├── Projeto Final - Processamento de Imagens-2026-2.pdf
├── backend/
│   ├── datasets/
│   │   ├── covid/          # Imagens COVID-19 (não versionadas)
│   │   ├── normal/         # Imagens normais (não versionadas)
│   │   └── preprocessed/   # Imagens geradas pelo notebook (não versionadas)
│   ├── docs/               # Documentação complementar
│   ├── models/             # Pesos de modelos treinados
│   ├── notebooks/
│   │   └── analysis.ipynb  # Pré-processamento, fine-tuning e avaliação
│   ├── results/
│   │   └── model_results.csv
│   ├── src/                # Espaço reservado para código-fonte
│   └── main.py             # Ponto de entrada ainda sem implementação
└── frontend/               # Espaço reservado; ainda sem aplicação
```

O notebook divide as imagens de forma estratificada em treino, validação e teste (70%, 15% e 15%, respectivamente), ajusta uma DenseNet-121 pré-treinada e registra os resultados em `backend/results/model_results.csv`. A documentação passo a passo está em [`backend/docs/analysis-notebook.md`](backend/docs/analysis-notebook.md).

## Dataset

Baixe o conjunto **[COVID-19 &amp; Normal Posteroanterior (PA) X-rays no Kaggle](https://www.kaggle.com/datasets/tarandeep97/covid19-normal-posteroanteriorpa-xrays)**. É necessário ter acesso ao Kaggle e aceitar os termos de uso aplicáveis.

Extraia e organize as imagens diretamente nas pastas de classe:

```text
backend/datasets/
├── covid/
│   ├── imagem_covid_1.jpeg
│   └── ...
├── normal/
│   ├── imagem_normal_1.jpeg
│   └── ...
└── preprocessed/           # Criada/preenchida pelo notebook
```

São aceitas imagens `.jpg`, `.jpeg`, `.png` e `.bmp`. Os arquivos de dados nessas pastas são ignorados pelo Git; os arquivos `.gitkeep` mantêm a estrutura vazia no repositório.

## Como executar

### Preparar o ambiente

Requer Python (o notebook foi registrado com Python 3.12) e Jupyter. No PowerShell:

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install torch torchvision torchxrayvision numpy pillow jupyter
```

Se precisar de suporte a CUDA, instale `torch` e `torchvision` conforme as instruções oficiais do [PyTorch](https://pytorch.org/get-started/locally/) para sua versão de CUDA e sistema operacional.

### Executar o treinamento e a avaliação

Com o ambiente ativado e o dataset copiado para as pastas acima:

```powershell
jupyter lab
```

Abra `notebooks/analysis.ipynb` no Jupyter e execute as células na ordem. O notebook seleciona CUDA automaticamente quando disponível; caso contrário, usa CPU. A primeira execução também pode precisar baixar os pesos pré-treinados usados pelo TorchXRayVision.

Ao final, os pesos treinados são salvos em `backend/models/` com nomes versionados (`densenet121_covid_vN.pt`) e as métricas são acrescentadas a `backend/results/model_results.csv`.

## Estado atual

O treinamento/avaliação está no notebook. `backend/main.py` está vazio e `frontend/` ainda não contém aplicação; portanto, o projeto atualmente não oferece uma API ou interface web executável.

Os resultados já registrados no CSV são resultados experimentais do conjunto de teste utilizado pelo notebook. O conjunto observado é pequeno e os resultados não demonstram generalização para outros hospitais, populações ou equipamentos.

Link do Github:
[github.com/Pedrh316/CovidScan-AI](https://github.com/Pedrh316/CovidScan-AI)
