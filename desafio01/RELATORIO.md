# Desafio 1: relatório

**Aluno(a):**

## 1. Versões dos dados

Rode o comando abaixo e complete a tabela com os 8 primeiros caracteres de cada md5:

```bash
for tag in dados-v1 dados-v2 dados-v3; do
  echo "$tag $(git show $tag:data/raw/bike.csv.dvc | awk '/md5/{print $3}')"
done
```

| Tag | md5 (8 primeiros caracteres) | Período |
|---|---|---|
| `dados-v1` | `fc7d423a` | 01/01/2011 a 31/12/2011 |
| `dados-v2` | `15af08c5` | 01/01/2011 a 30/06/2012 |
| `dados-v3` | `7747b2ef` | 01/01/2011 a 31/12/2012 |

fatal: invalid object name 'dados-v1'.
dados-v1 
fatal: invalid object name 'dados-v2'.
dados-v2 
dados-v3 7747b2efcdd3801b83c1cfce2d600c15

## 2. Comparação no mesmo teste

Copie os números de `reports/comparacao.json`.
{
  "champion": {
    "versao": 1,
    "rmse": 91.00822322911482,
    "mae": 64.77237881800056,
    "r2": 0.26448839811728564
  },
  "challenger": {
    "versao": 2,
    "rmse": 68.7585787932177,
    "mae": 43.853176064947164,
    "r2": 0.8151966460440975
  },
  "teste": {
    "inicio": "2012-12-04",
    "fim": "2012-12-31",
    "linhas": 670
  }
}

**Período do teste:** ___ a ___ (___ linhas)

| Alias | Versão | RMSE | MAE | R² |
|---|---|---|---|---|
| `@champion` | 1 | 91.00822322911482 | 64.77237881800056 | 0.26448839811728564 |
| `@challenger` | 2 | 68.7585787932177 | 43.853176064947164 | 0.8151966460440975 |

## 3. Decisão

**Promovido ou rejeitado?**

Promovido, porque apresentou resultados melhores que o modelo anterior no mesmo conjunto de teste. O RMSE diminuiu de 91,008 para 68,759, enquanto o R² aumentou de 0,264 para 0,815, demonstrando uma melhora significativa na capacidade de previsão.

## 4. O que cada ferramenta fez nesse projeto?

**Pergunta 01:**
Com suas palavras, quais os dois usos do DVC nesse projeto?
Permiteir controlar as diferentes versões dos conjuntos de dados utilizados e organizar e executar cada etapa do projeto (preparação dos dados, separação entre treino e teste, treinamento e comparação dos modelos).

**Pergunta 02:**
Com suas palavras, para que serve o MLflow nesse projeto?
Ele serve para acompanhar os experimentos feitos em cada modelo, registrar o treinamento e controlar suas versões, comparando a antiga com a nova.
