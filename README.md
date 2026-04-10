# 🎬 TMDB Regresión - Predicción de Revenue

## 📌 Objetivo
Construir modelos de regresión para predecir el `log_revenue` de películas utilizando datos de TMDB.

---

## ⚙️ Modelos Implementados

### 1. Modelo Simple
- Variable: `log_budget`
- Métricas:
  - R² ≈ 0.40
  - RMSE ≈ 1.30

---

### 2. Modelo Múltiple
- Variables:
  - log_budget
  - log_popularity
  - log_vote_count
  - vote_average
  - runtime
- Escalado: `StandardScaler`
- Métricas:
  - R² ≈ 0.62
  - RMSE ≈ 1.03

---

### 3. Modelo Enriquecido
Incluye:
- Variables del modelo múltiple
- Dummies de los 8 géneros principales
- `director_avg_revenue`

Total features: ~14

- Métricas:
  - R² ≈ 0.65 - 0.70

---

## 🧠 Feature Engineering

- One-hot encoding de géneros principales
- Promedio de ingresos por director
- Transformaciones logarítmicas para reducir skew

---

## 📊 Conclusiones

- `log_budget` es la variable más importante
- Añadir más features mejora significativamente el modelo
- Géneros como Action y Adventure tienen mayor impacto positivo
- El feature engineering aporta una mejora notable en R²

---

## 🚀 Posibles mejoras

- Modelos no lineales (Random Forest, XGBoost)
- Interacciones entre variables
- NLP sobre descripciones de películas
- Variables temporales (año de estreno)

---

## 🧰 Librerías usadas

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

---

## 📁 Estructura

- Limpieza de datos
- Análisis exploratorio
- Modelado simple
- Modelado múltiple
- Feature engineering
- Evaluación

---

## ✨ Autor

Ejercicio de regresión sobre dataset TMDB