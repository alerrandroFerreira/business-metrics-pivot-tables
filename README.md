# Métricas de RRHH — rotación y retención de talento

Análisis de KPIs de recursos humanos sobre un dataset de 1.470 empleados modelado
sobre la estructura del dataset público IBM HR Analytics Employee Attrition.
El objetivo es identificar qué factores explican la rotación de personal y cuantificar
su impacto para orientar decisiones de retención.

---

## Objetivo

Responder cuatro preguntas de negocio concretas:

1. **¿Qué departamento concentra la mayor tasa de rotación?**
2. **¿Las horas extra tienen impacto medible en el abandono?**
3. **¿Qué grupo de edad presenta mayor inestabilidad laboral?**
4. **¿Dónde hay mayor brecha entre salario medio y mediano por puesto?**

---

## Hallazgos principales

- **Tasa de rotación global: 20.5 %** — con Ventas como departamento más afectado (23.9 %), seguido de Recursos Humanos (19.5 %) e I+D (18.6 %).
- **Las horas extra casi duplican la probabilidad de abandono**: empleados sin horas extra tienen una tasa del 17.0 %; con horas extra, asciende al 29.5 %.
- **El grupo de edad 22–29 años es el más inestable**, con la mayor tasa de rotación del conjunto — consistente con perfiles que aún están explorando trayectoria.
- **El salario mensual medio es de 5.884 €**, pero con una dispersión alta entre niveles: los puestos de nivel 1 (Técnico de Laboratorio, Representante de Ventas) concentran los salarios más bajos y la mayor rotación.
- El **28.2 % de la plantilla trabaja horas extra**, lo que combina con los datos anteriores para señalar las horas extra como la palanca de retención más accionable.

---

## Stack técnico

Python · pandas · matplotlib · openpyxl · Excel

---

## Estructura del proyecto

```
business-metrics-pivot-tables/
├── datos/
│   └── hr_analytics.csv          ← dataset de 1.470 empleados generado en el notebook
├── notebooks/
│   └── 01_analisis_hr.ipynb      ← análisis completo con tablas dinámicas y visualizaciones
├── excel/
│   └── hr_kpi_dashboard.xlsx     ← dashboard exportado con 5 hojas de análisis
├── outputs/
│   └── figures/                  ← 4 gráficos exportados como PNG
├── requirements.txt
└── .gitignore
```

---

## Metodología

### Dataset

Se generan 1.470 registros sintéticos con distribuciones y correlaciones realistas:

- **Departamentos**: I+D (43 %), Ventas (31 %), Recursos Humanos (25 %)
- **Rotación**: modelada con correlaciones reales — horas extra, satisfacción laboral, antigüedad y salario influyen en la probabilidad de abandono de cada empleado
- **Salario**: escalado por nivel de puesto (4 niveles) con variación aleatoria ±15 %

El dataset es completamente reproducible: ejecutar el notebook desde cero regenera
los mismos datos con `np.random.seed(42)`.

### Análisis

**Tablas dinámicas con `pandas.pivot_table()`:**

```python
pivot_depto = df.pivot_table(
    index='departamento',
    values='rotacion',
    aggfunc=lambda x: (x == 'Sí').mean()
)
```

Cuatro tablas dinámicas cubren dimensiones independientes del problema:
rotación por departamento, salario por puesto, impacto de horas extra y
rotación por grupo de edad.

**Exportación a Excel con `openpyxl`:**

Los resultados se exportan a un archivo Excel con cinco hojas formateadas
(encabezados en negrita, anchos de columna ajustados) lista para presentar
sin edición adicional.

---

## Cómo ejecutarlo

```bash
# 1. Clonar el repositorio
git clone https://github.com/alerrandroFerreira/business-metrics-pivot-tables.git
cd business-metrics-pivot-tables

# 2. Crear entorno e instalar dependencias
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # macOS/Linux
pip install -r requirements.txt

# 3. Ejecutar el notebook
jupyter lab
```

Abrir `notebooks/01_analisis_hr.ipynb` y ejecutar todas las celdas en orden.
El notebook genera el CSV, los gráficos y el Excel de forma automática.

---

## Lo que este proyecto no hace

- No predice la rotación futura (no es un modelo de machine learning)
- No trabaja con datos reales de ninguna empresa
- No incluye variables de clima laboral ni datos cualitativos de entrevistas de salida

Es un proyecto de análisis descriptivo con fines de demostración de habilidades técnicas.
