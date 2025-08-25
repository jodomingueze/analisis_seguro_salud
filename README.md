# 📊 Análisis de costos de seguros de salud

**Autor:** José Domínguez Escobar  
**Stack:** Python · Pandas · Seaborn · Scikit-learn  
**Dataset:** `insurance.csv` (age, sex, bmi, children, smoker, region, charges)

---

## 🎯 Objetivo
Explorar qué factores impactan el coste anual del seguro de salud (`charges`) y cuantificar su efecto a través de un **modelo predictivo sencillo**.

**Preguntas guía**
- ¿Cuánto varían los `charges` entre fumadores y no fumadores?
- ¿Cómo influyen la edad y el BMI en el coste?
- ¿Existen diferencias relevantes por región o sexo?

---

## 🧰 Estructura del proyecto

proyecto_seguro_salud/
├─ insurance.csv
├─ analisis_seguro_salud.ipynb
├─ outputs/
│ ├─ boxplot_charges_smoker.png
│ ├─ hist_bmi.png
│ ├─ scatter_age_charges_smoker.png
│ └─ agg_region_charges.csv
└─ README.md

---

## 🔍 Hallazgos principales (EDA)

- **Fumar** es el factor con mayor impacto: los fumadores pagan en promedio **mucho más** que los no fumadores.  
- **BMI** elevado (≥30) se asocia con `charges` más altos respecto a BMI normal.  
- **Edad** presenta relación positiva con `charges`.  
- Las diferencias por **región** existen, pero son menores frente a fumar o BMI.

*(Ver gráficos en `/outputs`)*

---

## 🤖 Mini modelo predictivo
Se implementó una **regresión lineal múltiple** (train/test split) con variables: `age`, `bmi`, `smoker`, `children`.

**Métricas reportadas**
- **MAE** (Mean Absolute Error): error medio en $, interpretable para negocio.  
- **R²**: fracción de variabilidad explicada por el modelo.

**Interpretación de coeficientes (modelo obtenido)**

- `smoker = 1` → incremento esperado en `charges` de ≈ **23,653 $** (manteniendo el resto fijo).  
- Cada año adicional de `age` → +**257 $** en `charges`.  
- Cada punto extra de `bmi` → +**328 $** en `charges`.  
- Cada hijo/a (`children`) → +**427 $** en `charges`.  

> *Nota:* el objetivo es **ilustrar** impacto relativo (modelo base), no construir un tarifario real.

---

## 🚀 Próximos pasos
- Probar **transformaciones** (log de `charges`) y términos de **interacción** (`smoker × bmi`).  
- Añadir **validación cruzada** y regularización (Ridge/Lasso).  
- Llevar agregados a **Power BI** y construir un **dashboard ejecutivo**.

---

## 🏷️ Licencia
Uso educativo / portfolio.
