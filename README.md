# Diagnóstico de Performance — Serviço Tartaruga

Repositório de apoio ao **Relatório 01**, contendo os scripts da bancada, os dados brutos coletados e o notebook do Google Colab utilizados no diagnóstico de performance do serviço **Tartaruga**.

## Arquivos do repositório
- **`tartaruga.py`** — Bancada determinística do serviço de triagem de chamados (geração dos dados sintéticos, modelo `TartarugaNet`, variantes de pré-processamento e utilitários de medição).

- **`coleta.py`** — Script auxiliar para registro da ficha de ambiente, monitoramento de memória e exportação de amostras em CSV.

- **`amostras.csv`** — Amostras brutas de latência coletadas nas execuções de *baseline* no Google Colab.

- **`otimizacao_performance_trabalho1.ipynb`** — Notebook do Google Colab com o passo a passo executado nos experimentos (baseline, profiling, verificação por segundo método e testes das hipóteses).

## Como executar

1. Faça o upload de `tartaruga.py` e `coleta.py` para o mesmo diretório de trabalho do notebook (no Google Colab, em `/content/`).

2. Execute as células do notebook em sequência em um ambiente CPU padrão para reproduzir a coleta de ambiente, as medições e a geração de `amostras.csv`.