# Riesgo de crédito: probabilidad de impago y provisiones IFRS 9

¿Qué clientes no devolverán su préstamo? Este proyecto estima la probabilidad de impago (PD) de 673.553 préstamos reales con una scorecard como las que usa la banca, la compara con XGBoost y muestra los resultados en Power BI.

**Estado:** modelo de PD y dashboard terminados. Siguiente fase: cálculo de provisiones IFRS 9 (ECL = PD × LGD × EAD).

![Cartera](reports/img/1_cartera.png)

## Resultados

Validación con 283.026 préstamos de 2015, un año que los modelos no vieron al entrenar:

| Modelo | Gini | KS |
|---|---|---|
| Subcalificación de Lending Club (referencia) | 0,36 | 0,26 |
| XGBoost, 15 variables (retador) | 0,34 | 0,24 |
| **Scorecard, 8 variables (elegida)** | **0,29** | **0,21** |

- **Se elige la scorecard** porque se puede explicar cliente a cliente. XGBoost ordena mejor y se usa para detectar qué información le falta.
- **Importa más la información que el algoritmo:** con solo 7 variables, XGBoost también se queda en 0,29, al nivel de la scorecard. Llega a 0,34 al usar 15.
- **Aplicación:** con un mínimo de 525 puntos se aprueba al 91,5 % de los clientes y se evita el 16 % de los impagos.

![Préstamos e impago por puntuación](reports/img/3_distribucion_pd.png)

![Estrategia de corte](reports/img/5_corte.png)

## Datos

[Histórico público de Lending Club](https://www.kaggle.com/datasets/wordsforthewise/lending-club), 2007-2018: 2,26 millones de préstamos personales en EE. UU. Solo se modelan los que ya han tenido tiempo de vencer.

## Método

1. **Carga y consultas** en SQL con DuckDB.
2. **Definición de impago** y exclusión de las variables que solo se conocen después de conceder el préstamo.
3. **Separación por fechas:** entrenamiento con 2007-2014 y validación con 2015.
4. **Scorecard:** tramos, WoE, selección por IV y regresión logística.
5. **Comparación con XGBoost:** Gini, KS y calibración.
6. **Dashboard** de 5 páginas en Power BI.

## Limitaciones

- Son préstamos de una plataforma de EE. UU., no de un banco europeo.
- Solo hay clientes a los que se concedió el préstamo, no los rechazados.
- La validación incluye solo préstamos a 36 meses.
- La scorecard infravalora el riesgo de 2015 (predice un 13,0 % y el real es un 14,9 %). Se recalibrará antes de calcular provisiones.

![Rendimiento del modelo](reports/img/4_rendimiento.png)

## Estructura

| Carpeta | Contenido |
|---|---|
| `notebooks/` | Análisis paso a paso, del 01 al 04 |
| `sql/` | Consultas de negocio |
| `reports/` | Dashboard, capturas y diccionario de variables |

## Cómo reproducirlo

```bash
git clone https://github.com/chirogeno/credit-risk-ifrs9.git
cd credit-risk-ifrs9
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Descarga `accepted_2007_to_2018Q4.csv.gz` de Kaggle en una carpeta `data/` y ejecuta los notebooks en orden.

## Autor

David Chiriac. Proyecto desarrollado con Claude (Anthropic) como herramienta de apoyo.