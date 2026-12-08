# A TU RITMO — Generador Inteligente de Rutinas de Entrenamiento

**A TU RITMO** es una aplicación web interactiva diseñada para confeccionar y adaptar rutinas de entrenamiento físico personalizadas sin prescripción médica ni farmacológica. Combina un motor determinístico de filtrado y validación en Python con modelos de lenguaje grandes (Gemma a través de OpenRouter) para garantizar sesiones seguras, ajustadas al tiempo disponible y al equipamiento real del usuario.

---

## Enlaces del Proyecto

* **Aplicación web desplegada (Streamlit Cloud):** https://proyecto-entrenamiento-aturitmo.streamlit.app/
  *(Nota: si la aplicación estuvo inactiva por varias horas, hacer clic en **"Yes, get this app back up!"** y aguardar ~30 segundos).*
* **Repositorio del proyecto:** https://github.com/soficomuzzi/Proyecto-Entrenamiento
* **Video Demo (máx. 5 min):** *(https://drive.google.com/file/d/1y_S7kHv-nrJOizSCCy7ZmyYln9JR_kp7/view?usp=drive_link)*
* **Documentación del proyecto:** Ver carpeta `/docs` (Informe final y planilla de seguimiento).

---

## Características Principales

* **Cuestionario adaptativo en dos etapas:** Relevamiento del perfil físico (nivel, objetivos, restricciones) y planificación dinámica para *Hoy*, *1 semana* o *4 semanas*.
* **Control preventivo de seguridad:** Bloqueo determinístico automático ante reporte de dolor o lesiones activas antes de consultar modelos generativos.
* **Catálogo curado de 876 ejercicios:** Basado en *Free Exercise DB* (`exercises.json`), enriquecido con validación de accesorios requeridos (`requiredAccessories`) y flexibilización progresiva.
* **Arquitectura híbrida con validación estricta:** Generación estructurada en JSON mediante cascada de modelos gratuitos de Gemma (`temp = 0.25`) con cálculo temporal en segundos, reintentos automáticos y respaldo determinístico.
* **Edición iterativa y exportación:** Chat contextual para ajustar la sesión en lenguaje natural, controles rápidos de series/orden y descarga de la rutina en `.json` y tarjeta visual `.png`.

---

## Tecnologías y Métodos Utilizados

* **Lenguaje y Framework Web:** Python 3, Streamlit
* **Modelos de Lenguaje (LLM):** Cascada de modelos gratuitos de Gemma (`gemma-4-31b-it:free`, `gemma-4-26b-a4b-it:free`, `gemma-3-27b-it:free`, `openrouter/free`) vía **OpenRouter API**
* **Dataset:** `exercises.json` (876 ejercicios extraídos y curados de *Free Exercise DB*)
* **Despliegue y Versionado:** GitHub y Streamlit Community Cloud

---

## Cómo Ejecutar el Proyecto en Local

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/soficomuzzi/Proyecto-Entrenamiento.git](https://github.com/soficomuzzi/Proyecto-Entrenamiento.git)
   cd Proyecto-Entrenamiento
