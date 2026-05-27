# Sistema de Recuperación de Información — Examen 1er Bimestre
**Autor:** Daniel Flores  
**Curso:** ICCD753 Recuperación de Información 2026-A  
**Profesor:** Iván Carrera — EPN-FIS

---

## Descripción

Sistema de recuperación de información que indexa un corpus de películas de Rotten Tomatoes mediante embeddings semánticos y recupera los documentos más relevantes para una consulta usando similitud coseno.

---

## Requisitos previos

- Python 3.9 o superior
- Cuenta de Kaggle con API configurada

---

## Instalación

**1. Clona el repositorio**
```bash
git clone <url-del-repositorio>
cd <nombre-del-repositorio>
```

**2. Crea un entorno virtual**
```bash
python -m venv venv
```

**3. Activa el entorno virtual**

Windows:
```bash
venv\Scripts\activate
```
Mac/Linux:
```bash
source venv/bin/activate
```

**4. Instala las dependencias**
```bash
pip install -r requirements.txt
```

---

## Configurar Kaggle API

1. Ve a [kaggle.com](https://www.kaggle.com) → Account → API → Create New Token
2. Descarga el archivo `kaggle.json`
3. Colócalo en:
   - Windows: `C:\Users\<tu_usuario>\.kaggle\kaggle.json`
   - Mac/Linux: `~/.kaggle/kaggle.json`

---

## Ejecución

Abre el notebook y ejecuta todas las celdas en orden:
```bash
jupyter notebook FloresDaniel_ex1bim_ir26a.ipynb
```

> **Nota:** La primera ejecución descarga el dataset (~243 MB) y el modelo (~90 MB). Las siguientes son más rápidas por caché.

---

## Estructura del notebook

| Celda | Contenido |
|-------|-----------|
| 1 | Instalación de dependencias |
| 2 | Importaciones y semilla aleatoria |
| 3 | Carga del dataset desde Kaggle |
| 4 | Merge redundante eliminado / Decisiones documentadas |
| 5 | Agrupamiento: 3 reseñas por película |
| 6 | Construcción del corpus final + reducción a 4K |
| 7 | Preprocesamiento del texto |
| 8 | Generación de embeddings (`all-MiniLM-L6-v2`) |
| 9 | Función de búsqueda por similitud coseno |
| 10 | Benchmark: 8 consultas obligatorias |
| 11 | Tabla resumen Top-1 por consulta |
| 12 | Desafío: comparación de dos modelos |
| 13 | Desafío: visualización PCA 2D |

---

## Decisiones técnicas principales

- **4,000 películas muestreadas** en vez de 17K — generación de embeddings viable en CPU (~15 min)
- **3 reseñas por película** — evita truncamiento por límite de tokens del modelo
- **`all-MiniLM-L6-v2`** como modelo principal — balance velocidad/calidad en CPU
- **`all-mpnet-base-v2`** como modelo secundario — comparación en submuestra de 500 docs
- **Preprocesamiento mínimo** — sentence-transformers funciona mejor con texto natural
