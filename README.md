# Comparação entre redes MLP e CNN 1D para identificação não intrusiva de cargas elétricas

Código do Trabalho de Conclusão de Curso (Engenharia Elétrica, UFOP/ICEA, João Monlevade, 2026).

- **Autor:** Kewvyn Cardoso de Paiva
- **Orientador:** Prof. Dr. Thainan Santos Theodoro

## Descrição

Implementação e comparação de uma rede Perceptron Multicamadas (MLP, três classificadores
binários independentes, treinados por mínimos quadrados com TRF/LSMR) e de uma Rede Neural
Convolucional unidimensional (CNN 1D, três saídas, treinada com entropia cruzada binária e Adam)
na identificação de três cargas simuladas no PLECS: retificador a tiristor, carga resistiva e
retificador a diodo.

A partir de tensão e corrente (250 kHz, janelas de 0,2 s) a classe `SmartMeterIEEE` extrai
109 características: Freq, Hc01–Hc50, Hv01–Hv50, THDv, THDi, FP, Irms, P, Q, S e Vrms.

## Estrutura

```
notebooks/experimentos.ipynb   notebook com a execução e as saídas
src/experimentos.py            mesmo código exportado como script
plecs/                         arquivos de simulação .plecs (adicionar)
data/                          sinais simulados em CSV (não versionados; ver abaixo)
```

## Como executar

1. Python 3.10 ou superior.
2. `pip install -r requirements.txt`
3. Coloque os CSVs dos oito estados (`OFF`, `A`, `B`, `C`, `A B`, `A C`, `B C`, `A B C`) em `data/`.
4. Ajuste `INPUT_DIR` e `STEADY_STATE_DIR` no início do código. No original eles apontam para o
   Google Drive (`/content/drive/MyDrive/...`).
5. Execute o notebook em ordem, ou `python src/experimentos.py`.

A semente aleatória é fixa (`RANDOM_SEED = 42`). Os tempos de treinamento dependem do hardware.

## Dados

Cada sinal simulado tem 1 s e 250.000 amostras, por isso os CSVs não estão no repositório.
Eles podem ser regenerados com os arquivos da pasta `plecs/` ou baixados em: *(inserir link)*.

## Como citar

PAIVA, K. C. *Código-fonte do TCC: comparação entre redes MLP e CNN 1D para identificação
não intrusiva de cargas elétricas*. 2026. Disponível em: <[inserir URL](https://github.com/Kewvynpaiva/tcc-nilm-mlp-cnn)>.

## Licença

MIT (ver `LICENSE`).
