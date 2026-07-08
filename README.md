# Modelos Bayesianos vs. Frecuentistas para Detección de Tráfico Malicioso en IoT

Comparación empírica entre clasificadores bayesianos (Naive Bayes) y métodos frecuentistas (Regresión Logística, Random Forest) para la detección de tráfico malicioso en redes de Internet de las Cosas (IoT).

Proyecto desarrollado en el marco del Semillero de Investigación en Estadística, UNAL Medellín.

## Dataset

`IoT Network Traffic` (~211,043 conexiones de red), con variable objetivo binaria (tráfico normal / malicioso).

## Pipeline de preprocesamiento

1. **Limpieza**: eliminación de nulos, duplicados e identificadores no informativos.
2. **Transformación**: `log1p` sobre variables de volumen, `MinMaxScaler` para variables continuas, `OneHotEncoder` para variables categóricas (protocolos, puertos).
3. **Balanceo de clases**: `SMOTE` aplicado únicamente sobre el conjunto de entrenamiento, tras el escalado.
4. **Evaluación**: comparación de seis clasificadores sobre un conjunto de prueba (20%).

## Modelos evaluados

| Enfoque | Modelo |
|---|---|
| Bayesiano | GaussianNB, ComplementNB, BernoulliNB, MixedNB |
| Frecuentista | Regresión Logística, Random Forest |

## Resultados principales

| Modelo | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---|---|---|---|
| Random Forest | 0.9969 | 0.9986 | 0.9974 | 0.9980 | 0.9996 |
| Regresión Logística | 0.9515 | 0.9910 | 0.9449 | 0.9674 | 0.9889 |
| MixedNB | 0.8462 | 0.9507 | 0.8422 | 0.8931 | 0.9422 |
| BernoulliNB | 0.8482 | 0.9902 | 0.8090 | 0.8905 | 0.9691 |
| ComplementNB | 0.8126 | 0.9416 | 0.8043 | 0.8676 | 0.9312 |
| GaussianNB | 0.6179 | 0.9945 | 0.5020 | 0.6672 | 0.9646 |

Random Forest y Regresión Logística superan consistentemente a los clasificadores bayesianos, lo que sugiere que el tráfico IoT presenta relaciones no lineales que el supuesto de independencia condicional de Naive Bayes no logra capturar. Entre las variantes bayesianas, MixedNB es la más competitiva por su capacidad de manejar variables mixtas (continuas y categóricas).

## Trabajo futuro

- Validación cruzada estratificada.
- Curvas de calibración.
- Prueba de McNemar para comparación estadística entre modelos.
- Extensión a clasificación multiclase por tipo de ataque.

## Cómo ejecutar

```bash
git clone <url-del-repo>
cd <repo>
jupyter notebook Notebook_IoT_final_github.ipynb
```

Requiere `pandas`, `scikit-learn`, `imbalanced-learn`, `matplotlib`/`seaborn`.

## Autoría

Yuliana S. Guzmán-Montoya¹, Andrés C. Pinto-Montes¹, Julián Saavedra-Echavarría², René Iral-Palomino³
¹Estudiante de Estadística, UNAL Medellín · ²Estadístico, Estudiante de Maestría en Analítica, UNAL Medellín · ³Profesor, Dpto. de Estadística, UNAL Medellín
