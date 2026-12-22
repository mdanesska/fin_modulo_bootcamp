# 📊 Empresas en España e Italia: ¿cómo se financian, cobran, gestionan e innovan?

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-ETL-150458?logo=pandas&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-consultas-003B57?logo=sqlite&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-gráficos-6B4E9B)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)

Proyecto de **ETL, SQL y análisis exploratorio** con microdatos de las [World Bank Enterprise Surveys](https://www.enterprisesurveys.org) (edición 2024).

| 🇪🇸 España | 🇮🇹 Italia | 🧮 Total | 🧱 Columnas finales |
|:---:|:---:|:---:|:---:|
| 1.431 empresas | 1.216 empresas | 2.647 empresas | 35 |

---

## 🎯 Preguntas de negocio

| # | Tema | Pregunta | Variables |
|:---:|---|---|---|
| 1 | 💰 Financiación | ¿Qué proporción de empresas que necesitan capital se autoexcluye de pedir crédito y qué proporción recibe un rechazo? | `k162`, `k17`, `k20a1` |
| 2 | 💳 Pagos digitales | ¿Qué nivel de digitalización tienen los cobros (ventas) y los pagos? | `k33`, `k38` |
| 3 | 📈 Gestión | ¿Se relacionan las prácticas de gestión con la productividad? | `r2`, `r4`, `r8`, `d2`, `l1` |
| 4 | 💡 Innovación | ¿Qué relación hay entre la inversión en I+D y la innovación? | `h9`, `d2`, `h1`, `h5` |

---

## 🔍 Resultados principales

> Resultados **sin ponderar**: describen las empresas analizadas, no el conjunto de cada país.

### 💰 1. La autoexclusión es mucho mayor en Italia

| Sobre empresas con necesidad de capital | 🇪🇸 España (n=572) | 🇮🇹 Italia (n=735) |
|---|:---:|:---:|
| Se autoexcluyen por una barrera | **6,3 %** (36) | **26,8 %** (197) |
| Reciben un rechazo | 1,2 % (7) | 0,3 % (2) |

Entre las empresas que **sí solicitaron** crédito, casi todas obtienen respuesta favorable:

| Resultado de la solicitud | 🇪🇸 España | 🇮🇹 Italia |
|---|:---:|:---:|
| Aprobada | 95,7 % | 90,6 % |
| Aprobada parcialmente | 2,3 % | 6,2 % |
| Rechazada | 1,4 % | 0,5 % |

Los rechazos son muy pocos (7 en España y 2 en Italia), por lo que su comparación debe tomarse con cautela. La diferencia entre países está en quién **no llega a pedir** el crédito, no en quién lo recibe. El análisis no desglosa qué barrera pesa más.

### 💳 2. La digitalización es alta en ambos países

| Mediana (percentil 25) | 🇪🇸 España | 🇮🇹 Italia |
|---|:---:|:---:|
| Cobros electrónicos (% de las ventas) | 98 % (81,5 %) | 98 % (80 %) |
| Pagos electrónicos | 100 % (98 %) | 100 % (90 %) |

El comercio es el macrosector con menos cobros digitales (media: 78,9 % en España y 72,7 % en Italia, frente a 89–90 % en industria).

### 📈 3. Más prácticas de gestión, más ventas por trabajador

Prácticas consideradas: seguimiento de indicadores, objetivos y bonos a directivos.

| Nº de prácticas | 🇪🇸 España (mediana) | 🇮🇹 Italia (mediana) |
|:---:|:---:|:---:|
| 0 | 98.815 € | 180.310 € |
| 1 | 130.435 € | 240.000 € |
| 2 | 154.357 € | 250.162 € |
| 3 | **188.252 €** | **333.333 €** |

Se incluyen solo las empresas que respondieron las tres preguntas de gestión (984 en España y 633 en Italia). Es una asociación, **no una relación de causa y efecto**. El tamaño de la empresa puede influir.

### 💡 4. España declara más innovación, pero invertir más no garantiza innovar más

| Empresas que innovan (sobre el total) | 🇪🇸 España | 🇮🇹 Italia |
|---|:---:|:---:|
| En productos o servicios | **59,3 %** | 35,8 % |
| En procesos | **38,6 %** | 25,3 % |

La intensidad de I+D (gasto como % de las ventas) solo se calcula para las empresas con gasto informado: **400 de 1.431 en España (28,0 %) y 233 de 1.216 en Italia (19,2 %)**.

Entre ellas, el porcentaje que innova en producto según su nivel de inversión:

| Inversión en I+D (% de las ventas) | 🇪🇸 España | 🇮🇹 Italia |
|---|:---:|:---:|
| Menos del 1 % | 79,4 % (n=189) | 51,8 % (n=110) |
| Entre 1 % y 5 % | 85,3 % (n=136) | 67,0 % (n=97) |
| Más del 5 % | 81,1 % (n=74) | 53,8 % (n=26) |

La mediana de intensidad de I+D es 1,16 % en las empresas españolas que innovan y 0,83 % en las que no; en Italia, 1,18 % y 1,14 %. **No se observa una relación creciente entre más inversión y más innovación dentro de cada país; la brecha mayor está entre países** (España innova más con el mismo esfuerzo). El tramo de más del 5 % en Italia tiene solo 26 empresas.

---

## ⚙️ Flujo del proyecto

```mermaid
flowchart LR
    A[📥 Archivos .dta] --> B[🧹 Limpieza con pandas]
    B --> C[🔧 Variables derivadas]
    C --> D[💾 CSV limpios]
    D --> E[🗄️ SQLite]
    E --> F[📊 Consultas y gráficos]
```

**🧹 Limpieza**
- Los códigos especiales (−9 a −4) se convierten en `NaN`.
- Se validan rangos y duplicados.
- No se eliminan filas ni se imputan valores: muchos vacíos se deben a saltos del cuestionario.

**🔧 Variables creadas**

| Variable | Significado |
|---|---|
| `tamano` | Pequeña (hasta 19), mediana (20 a 99) o grande (100 o más) |
| `ventas_por_trabajador` | Ventas anuales / trabajadores fijos |
| `innova_algo` | Innovó en producto o en proceso |
| `intensidad_id` | Gasto en I+D como % de las ventas |
| `grupo_financiacion` | Situación de la empresa frente al crédito |

La función reutilizable `limpiar()` aplica el mismo proceso a los dos países. Cada fila lleva `empresa_pk`, `pais` y `anio`.

**🗄️ SQL:** base `encuestas_wb.db`, con la tabla `empresas` (unión de los dos países con `UNION ALL`) y el catálogo auxiliar `catalogo_sectores`. Las consultas usan `GROUP BY`, `HAVING`, `LIMIT`, `INNER JOIN` y funciones de ventana (`OVER`).

---

## 🚀 Cómo ejecutarlo

1. Descarga los microdatos de España e Italia 2024 desde el [portal de Enterprise Surveys](https://www.enterprisesurveys.org) (requiere registro).
2. Abre `Proyecto_final_modulo_GRAFICOS_ULTIMO_2.ipynb` en Google Colab.
3. Sube a `/content/` los archivos `Spain-2024-full-data.dta` e `Italy-2024-full-data.dta`.
4. Selecciona **Entorno de ejecución → Reiniciar sesión y ejecutar todo**.

El notebook genera `espana_limpio.csv`, `italia_limpio.csv`, `empresas_limpio.csv` y `encuestas_wb.db`.

---

## ⚠️ Limitaciones

- No se aplican los pesos oficiales de la encuesta.
- Las respuestas son declaradas por las propias empresas.
- El módulo de gestión no se pregunta a todas las empresas.
- La intensidad de I+D solo está disponible para el 28 % (España) y el 19 % (Italia) de las empresas.
- `2024` es la edición de la encuesta; el año fiscal de los datos puede ser anterior.
- Las relaciones observadas no prueban causalidad.

## 🔭 Próximos pasos

- [ ] Analizar la relación entre I+D e innovación controlando por sector y tamaño, e incorporando `h8`.
- [ ] Analizar gestión y productividad dentro de cada tamaño de empresa.
- [ ] Desglosar qué barrera (`k17`) explica la autoexclusión en cada país.
- [ ] Repetir las cifras principales con ponderaciones.

