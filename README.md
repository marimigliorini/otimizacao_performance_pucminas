# Diagnóstico de Performance — Serviço Tartaruga

Repositório de apoio aos **Relatórios 01 e 02**, contendo os scripts da bancada, os dados brutos coletados e o notebook do Google Colab utilizados no diagnóstico e na otimização de performance do serviço **Tartaruga**.

## Arquivos do repositório
- **`tartaruga.py`** — Bancada determinística do serviço de triagem de chamados (geração dos dados sintéticos, modelo `TartarugaNet`, variantes de pré-processamento e utilitários de medição).

- **`coleta.py`** — Script auxiliar para registro da ficha de ambiente, monitoramento de memória e exportação de amostras em CSV.

- **`arquivo_trabalho1/amostras.csv`** — Amostras brutas de latência coletadas nas execuções de *baseline* do Trabalho 01 no Google Colab.

- **`arquivos_trabalho2\`** — Arquivos e artefatos gerados no Trabalho 02 (incluindo `amostras_m2_latencia.csv` com as medições intercaladas de latência, `predicoes_m2.csv` com as predições de verificação e os modelos exportados/comprimidos).

- **`otimizacao_performance_trabalho1.ipynb`** — Notebook do Google Colab com o passo a passo executado nos experimentos (baseline, profiling, verificação por segundo método e testes das hipóteses).

- **`otimizacao_performance_trabalho2.ipynb`** — Notebook do Google Colab com os experimentos do Trabalho 02 (baseline em 2 threads, compressão, exportação e quantização no ONNX Runtime, medição intercalada, não-regressão de qualidade e validação da hipótese da IA).

## Como executar

1. Faça o upload de `tartaruga.py` e `coleta.py` para o mesmo diretório de trabalho do notebook (no Google Colab, em `/content/`).

2. Execute as células do notebook desejado em sequência em um ambiente CPU padrão (para o Trabalho 02, utilize também `onnx` e `onnxruntime`) para reproduzir a coleta de ambiente, as medições e a geração dos arquivos em `arquivo_trabalho1/` e `arquivos_trabalho2/`.