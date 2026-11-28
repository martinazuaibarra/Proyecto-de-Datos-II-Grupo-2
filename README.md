# Predicción de paradas en boxes en Fórmula 1

Solución a la competencia de Kaggle **Playground Series S6E5**: predecir `PitNextLap`, es decir, si un piloto entrará a boxes en la **próxima vuelta**.

**Caso de negocio (respuesta a un undercut):** el estratega de un equipo quiere saber, vuelta a vuelta, si un rival parará en la siguiente, para decidir si reacciona entrando a boxes o sigue en pista. Una falsa alarma cuesta más que una parada no avisada, por lo que el umbral de decisión se elige con F-β (β = 0,5) y con un análisis de costos.

## Contenido del notebook

`F1_Pit_Stops_Prediction.ipynb` (en español, con salidas incluidas para verlo directo en GitHub):

1. Configuración y carga de datos
2. EDA
3. Revisión de train vs. test (validación adversarial)
4. Decisión: excluir el año 2023
5. Estrategia de validación
6. Preprocesamiento (tratamiento de `Driver`)
7. Ingeniería de variables
8. Baseline (regresión logística y LightGBM)
9. LightGBM, XGBoost y CatBoost
10. Ajuste de hiperparámetros (Optuna)
11. Comparación de modelos y ensamble
12. Umbral, calibración y costos
13. Análisis de errores
14. Interpretación con SHAP

## Estructura

```
.
├── F1_Pit_Stops_Prediction.ipynb
├── data/
│   └── playground-series-s6e5.zip   # train.csv, test.csv, sample_submission.csv
├── figuras/                         # figuras generadas por el notebook
├── requirements.txt
└── README.md
```

## Cómo ejecutarlo

```bash
git clone <URL-de-este-repositorio>
cd f1-pit-stops-prediction

python -m venv .venv
source .venv/bin/activate          # En Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab F1_Pit_Stops_Prediction.ipynb
```

Ejecuta el notebook de arriba hacia abajo. El primer bloque de código descomprime los datos en `data/`.

Con `USAR_GUARDADOS = True` (sección 1), los modelos y la búsqueda de Optuna se cargan desde disco si ya existen (`oof_*.npy`, `test_*.npy`, `hiperparametros.json`). Esos archivos no están en el repositorio, así que la primera ejecución entrena todo; las siguientes los reutilizan.

## Datos

Los datos son los de la competencia [Playground Series S6E5](https://www.kaggle.com/competitions/playground-series-s6e5) de Kaggle. Revisa las reglas y la licencia de la competencia antes de hacer público el repositorio.

## Versiones usadas

Python 3.12 · numpy 2.5 · pandas 3.0 · scikit-learn 1.9 · LightGBM 4.7 · XGBoost 3.4 · SHAP 0.52
