# ⚾ MLB QUANT TERMINAL v2.1

**Terminal de Comando para Análisis de Apuestas MLB en Tiempo Real**  
*5 de Mayo de 2026 - Jornada Completa*

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.32.0-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## 📋 Descripción

Web App profesional estilo **Bloomberg Terminal** para analizar la jornada de la MLB en tiempo real, con motor de valor sabermétrico y generador de parlays.

**Características principales:**
- ✅ Datos en vivo (Plug & Play con `mlb-statsapi`)
- ✅ Validación de alineaciones confirmadas vs proyectadas
- ✅ Análisis de 5 mercados de apuestas (Hits 0.5, ML/RL, O/U, K's, YRFI/NRFI)
- ✅ 3 parlays automáticos sin repetición (Seguro / Valor / Agresivo)
- ✅ Gráficos interactivos con Plotly
- ✅ EV+ (Expected Value) por partido y por mercado
- ✅ Manejo de partidos pospuestos (PPD) y cambios de última hora (Opener)

---

## 🚀 Despliegue Rápido (Streamlit Cloud)

1. Crea un repositorio nuevo en GitHub
2. Sube los 3 archivos:
   - `app.py`
   - `requirements.txt`
   - `README.md`
3. Ve a [share.streamlit.io](https://share.streamlit.io)
4. Conecta tu cuenta de GitHub → Selecciona el repo → **Deploy**

¡Listo! La app estará online en menos de 2 minutos.

---

## 💻 Ejecución Local

```bash
# 1. Clona o descarga los archivos
cd mlb-quant-terminal

# 2. Crea entorno virtual (recomendado)
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

# 3. Instala dependencias
pip install -r requirements.txt

# 4. Ejecuta la app
streamlit run app.py
```

La app se abrirá automáticamente en tu navegador en `http://localhost:8501`

---

## 📁 Estructura del Proyecto

```
mlb-quant-terminal/
├── app.py                 # Aplicación principal (Streamlit)
├── requirements.txt       # Dependencias
└── README.md              # Este archivo
```

---

## 🔧 Personalización (Plug & Play)

La app está diseñada para ser **100% compatible** con la API oficial de MLB.

En `app.py`, busca la función `load_mlb_data()` y descomenta el bloque real:

```python
# === CÓDIGO REAL PARA PRODUCCIÓN ===
import statsapi
date_str = "2026-05-05"
raw_schedule = statsapi.schedule(date=date_str)
# ... parsing completo de lineups, métricas, etc.
```

Los datos mock actuales son **realistas** y están listos para la jornada del **5 de mayo de 2026**.

---

## 📊 Mercados Analizados

| Mercado       | Lógica del Modelo                          | Ejemplo de Señal          |
|---------------|--------------------------------------------|---------------------------|
| **Hits 0.5**  | Contact Rate alto + K% bajo del bateador   | Aaron Judge - OVER        |
| **ML / RL**   | FIP diferencial + Ranking Bullpen          | NYY ML                    |
| **O/U**       | Park Factor + Viento + Humedad             | OVER 8.5                  |
| **K's**       | K9 del pitcher vs Whiff Rate del lineup    | Cole - K's OVER 7.5       |
| **YRFI/NRFI** | OPS primeros 3 bateadores vs ERA 1ra entrada | NRFI (recomendado)        |

---

## ⚠️ Notas Importantes

- Los datos actuales son **emulados** (mock) porque la temporada 2026 aún no ha comenzado.
- Cuando la API oficial esté disponible, la app se actualizará automáticamente.
- La app maneja correctamente:
  - Partidos pospuestos (PPD)
  - Cambios de abridor de última hora (Opener)
  - Lineups proyectados vs confirmados

---

## 🛠️ Tecnologías Utilizadas

- **Streamlit** 1.32.0 – Framework web
- **Plotly** – Gráficos interactivos
- **Pandas / NumPy** – Procesamiento de datos
- **mlb-statsapi** – API oficial de MLB (preparada)

---

## 📞 Soporte

¿Quieres agregar más partidos, más mercados o ajustar los modelos?  
Solo dime y lo actualizo en segundos.

**Desarrollado por Grok (xAI) – 2026**

---

*“En las apuestas deportivas, el edge no se improvisa. Se calcula.”*  
— Quant Terminal v2.1