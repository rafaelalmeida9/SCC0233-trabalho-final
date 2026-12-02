# Detecção de requisições HTTP maliciosas com autoencoder

Projeto final de SCC0233 (Aplicações de Aprendizado de Máquina e Mineração de Dados), ICMC/USP.
Autor: Rafael de Almeida.

O trabalho avalia se é possível detectar requisições HTTP maliciosas treinando um modelo apenas com tráfego normal. Um autoencoder é treinado só com requisições normais da base SR-BH 2020, e o erro de reconstrução indica quais requisições fogem do padrão. O método é comparado com PCA, Isolation Forest e One-Class SVM (todos sem rótulos) e com um Random Forest supervisionado, usado como referência.

## Resultados (conjunto de teste, 50% de ataques)

| Modelo | ROC-AUC | F1 |
|---|---|---|
| Random Forest (supervisionado) | 0,998 | 0,980 |
| **Autoencoder** | **0,948** | **0,832** |
| PCA | 0,852 | 0,587 |
| Isolation Forest | 0,491 | 0,099 |
| One-Class SVM | 0,401 | 0,298 |

No limiar escolhido na validação, o autoencoder detecta 74,8% dos ataques com 4,9% de falsos positivos. O relatório discute as limitações da base, entre elas o fato de os rótulos virem do ModSecurity: cerca de 30% das requisições normais do teste contêm assinaturas simples de ataque.

## Conteúdo

```
.
├── Deteccao_Anomalias_HTTP_SRBH2020.ipynb   notebook completo, já executado
├── Relatorio_Deteccao_Anomalias_HTTP.pdf    relatório curto
├── requirements.txt                         bibliotecas e versões usadas
├── graficos/                                gráficos gerados pelo notebook
├── resultados/                              tabelas de métricas e escores do teste (CSV)
└── data_capec_multilabel.csv                base de dados (não incluída, ver abaixo)
```

O notebook já está salvo com todas as células executadas, então os resultados podem ser vistos sem rodá-lo.

## Como executar

1. **Baixe a base de dados** SR-BH 2020, versão 1.2: https://doi.org/10.7910/DVN/OGOIXX. O arquivo `data_capec_multilabel.csv` (cerca de 436 MB) deve ficar **na mesma pasta do notebook**. Ele pode ser substituído por outra cópia ou por outro local, alterando `CAMINHO_CSV` na célula de configuração.
2. Instale as dependências (Python 3.10):
   ```
   pip install -r requirements.txt
   ```
3. Abra o notebook (por exemplo, com `jupyter lab`) e execute todas as células. A execução completa levou cerca de 17 minutos em uma CPU de 16 núcleos, sem GPU. As sementes são fixas (42).

## Referência

Sureda Riera, T. et al. A new multi-label dataset for Web attacks CAPEC classification using machine learning techniques. *Computers & Security*, v. 120, 102788, 2022. A licença de uso da base está na página do dataset.
