# Proyecto Integrador: De los Datos al Conocimiento 🚀
**Asignatura:** Programación para la Ciencia de Datos (SCY1101)  
**Profesor:** Oscar Cuarto Oliva Gonzalez

---

## 📄 Descripción del Proyecto
Este proyecto implementa un flujo completo (*end-to-end*) de ciencia de datos enfocado en resolver una problemática de negocio mediante analítica predictiva y descriptiva. El desarrollo integra técnicas avanzadas de manipulación de datos, aprendizaje supervisado, clustering no supervisado y optimización de modelos, garantizando la reproducibilidad técnica en entornos profesionales.

## 🗂️ Estructura del Repositorio
El repositorio está organizado bajo estándares de la industria para facilitar el mantenimiento y la auditoría del código:

```text
├── data/
│   ├── raw/student_ENTRADA.csv         # Datos crudos / originales
│   └── new/student_SALIDA.csv          # Datos procesados y con predicciones
├── Documentación/
│   ├── Técnico.md                      # Detalle de ingeniería de variables y modelos
│   └── Conclusiones.md                 # Hallazgos de negocio e intervenciones
├── Visualizaciones/
│   ├── matrices_confusion.png          # Gráficos de rendimiento de evaluación
│   └── curva_roc.png                   # Desempeño probabilístico del modelo
├── Notebook/
│   └── notebook.ipynb                  # Pipeline de código documentado paso a paso
├── src/                                # Módulos auxiliares de python (.py)
├── README.md                           # Guía general del proyecto
└── requirements.txt                    # Dependencias del proyecto
```

## 🛠️ Requisitos e Instalación Local
Para clonar, ejecutar y replicar los resultados de este entorno experimental, siga las siguientes instrucciones en su terminal:

1. Clonar el repositorio
    ```Bash
    git clone [https://github.com/tu-usuario/tu-repositorio.git](https://github.com/tu-usuario/tu-repositorio.git)  
    cd tu-repositorio
    ```  

2. Configurar el Entorno Virtual  

    En Windows:
    ```DOS  
    python -m venv .venv
    .venv\Scripts\activate
    ```

    En Linux / macOS:    
    ```Bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```  

3. Instalar Dependencias
    ```Bash
    pip install -r requirements.txt
    ```
4. Lanzar el Entorno de Trabajo
    ```Bash
    jupyter notebook Notebook/notebook.ipynb
    ```


## 🚀 Gestión de Dependencias (Flujo de Trabajo del Equipo)

Para mantener el proyecto compatible entre desarrolladores que usan **`uv`** y los que usan **`pip`**, la fuente de la verdad es el archivo `pyproject.toml`, pero mantenemos un archivo `requirements.txt` sincronizado.

### 🅰️ Si tú usas `uv` (Para agregar librerías)
Cuando necesites instalar un nuevo paquete (ej: `scikit-learn`), ejecuta estos dos comandos para actualizar el entorno y exportar los cambios para el resto del equipo:

```bash
uv add scikit-learn
uv pip compile pyproject.toml -o requirements.txt
```
*Asegúrate de hacer Git Commit tanto de `pyproject.toml` como de `requirements.txt`.*

### 🅱️ Si tú usas `pip` (Para recibir actualizaciones)
Cuando un compañero agregue nuevas librerías al repositorio, descarga los cambios de Git y actualiza tu entorno virtual ejecutando:

```bash
pip install -r requirements.txt
pip install -e .
```


## 📊 Resumen del Pipeline de Trabajo
1. Exploración & Limpieza: Imputación de nulos, remoción de duplicados y codificación mediante variables dummy.
1. Segmentación (No Supervisada): Uso de Clustering / PCA para detección de patrones ocultos.
1. Modelado Predictivo: Entrenamiento y selección entre algoritmos clasificadores candidatos.
1. Optimización: Búsqueda en grilla exhaustiva (GridSearchCV) con validación cruzada (cv=3).
1. Evaluación: Validación mediante análisis de sensibilidad en métricas F1 y AUC−ROC.

## 🔬 Autores / Integrantes
Gabriel Toledo - Estudiante de Ciencia de Datos