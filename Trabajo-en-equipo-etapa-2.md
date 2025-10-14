# **Roles y tareas realizadas**

### **Líder de proyecto: Nicolás González**

* Coordinó la planeación y las reuniones de avance del grupo.
* Verificó el cumplimiento de tareas, tiempos y entregables parciales.
* Aseguró la alineación del proyecto con los objetivos del **UNFPA** y los **ODS priorizados (1, 3 y 4)**.
* Redactó la propuesta de valor y documentó los riesgos, beneficios y posibles impactos del modelo.
* Comunicó los resultados y hallazgos en un lenguaje accesible para audiencias no técnicas.
  **Tiempo dedicado:** 7 horas.

---

### **Ingeniero de datos: Nicolás González**

* Gestionó el dataset de las opiniones ciudadanas recolectadas.
* Ejecutó procesos de limpieza, normalización, tokenización y vectorización **TF-IDF**.
* Preparó el dataset final para el entrenamiento, validación y pruebas del modelo.
* Implementó y evaluó el modelo de clasificación: **SVM**.
  **Tiempo dedicado:** 13 horas.

---

### **Ingeniero de software responsable del diseño de la aplicación: David Quiroga**

* Grabó el video explicativo técnico y del negocio.
* Comparó las métricas de **precisión**, **recall** y **f1-score** para determinar el mejor desempeño.
* Diseñó los **wireframes** y la estructura visual de la página web.
* Documentó los resultados técnicos y las conclusiones del proyecto.
  **Tiempo dedicado:** 18 horas.

---

### **Ingeniero de software responsable de desarrollar la aplicación final: Samuel Rodríguez**

* Desarrolló la **página web del modelo** para el negocio.
* Implementó los **endpoints en FastAPI** para conectar el modelo de clasificación con la aplicación web.
* Diseñó la **interfaz funcional** que permite ingresar texto, obtener predicciones y visualizar resultados de manera dinámica.
  **Tiempo dedicado:** 17 horas.

---

# **Retos enfrentados y soluciones**

* **Desconocimiento del contexto:** fue necesario comprender los datos y adaptarse a un dominio nuevo (**ODS y analítica de textos**).
  **Solución:** se realizó investigación teórica y revisión de documentación sobre clasificación de texto y ODS.

* **Ruido en los textos** (errores ortográficos, expresiones locales y números): afectaba la limpieza y consistencia del dataset.
  **Solución:** se aplicaron expresiones regulares (**regex**) y normalización léxica personalizada.

* **Selección del modelo final:** las métricas entre los tres algoritmos fueron similares.
  **Solución:** se priorizó el **f1-score macro**, garantizando un mejor balance entre clases.

---

# **Uso de ChatGPT**

Se utilizó como apoyo para:

* Comprender el funcionamiento de los algoritmos de clasificación de texto y sus diferencias.
* Investigar librerías y técnicas adecuadas para el preprocesamiento de texto y evaluación de modelos.
* Mejorar la redacción de las secciones del informe y contextualizar el proyecto desde una perspectiva técnica y de negocio.
* Desarrollar una **visualización web más amena y profesional**, apoyándose en recomendaciones de diseño e interfaz.

ChatGPT se empleó únicamente como **herramienta de consulta y apoyo en diseño**, no como generador del código o los resultados del modelo.

