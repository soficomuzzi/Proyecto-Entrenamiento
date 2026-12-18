# A TU RITMO 💪

Asistente web de planificación y generación de rutinas de entrenamiento personalizadas, desarrollado con **Streamlit** e integrado con modelos gratuitos de IA a través de **OpenRouter**.

---

## ✨ Qué hace la app

1. **Perfil personalizado**: registra nombre del usuario, nombre del asistente (por defecto *Gemma*), experiencia entrenando, equipamiento habitual (con opción excluyente de *Sin equipamiento* y detalle libre para *Máquinas* / *Otro*) y restricciones médicas.
2. **Planificación flexible**: permite armar **una sesión para hoy**, **una semana** o **cuatro semanas**, definiendo objetivo, músculos prioritarios, días, minutos, franjas horarias, excepciones de equipamiento y ejercicios a incluir/evitar.
3. **Entrada en lenguaje natural con IA**: en la pantalla de inicio del plan podés escribir tu pedido de hoy en tus propias palabras (ej.: *"Tengo 35 minutos, solo mancuernas y quiero hacer espalda y brazos"*) y el asistente completa la planificación automáticamente.
4. **Filtrado inteligente de catálogo (`exercises.json`)**: selecciona ejercicios compatibles con tu equipamiento, nivel y músculos objetivo, aplicando flexibilización progresiva si hay pocos candidatos.
5. **Generación y ajuste con IA**:
   - Arma la rutina en castellano respetando la duración pedida dentro del rango **-5% a +3%**.
   - Incluye **chat de ajustes** y chips rápidos (más intensa, más suave, menos descanso, sumar grupos musculares) + reemplazo individual de ejercicios.
   - Si los modelos gratuitos no están disponibles, ofrece un **borrador manual sin IA**.
6. **Modo "Entrenar ahora"**: checklist de series con barra de progreso, cronómetro de descanso en vivo, tarjetas con imágenes y guía paso a paso (*Cómo hacerlo*), edición rápida de series/orden y feedback post-sesión.
7. **Exportación**: descarga del perfil en **JSON** y de cada rutina en **PNG** y **PDF**.

---

## 🛠️ Requisitos

- Python 3.9 o superior
- `streamlit`
- `pillow` (opcional, necesario para exportar rutinas en PNG y PDF)
- Una API Key de [OpenRouter](https://openrouter.ai/) (solo se usan modelos `:free` / `openrouter/free`)

---

## 🚀 Instalación y ejecución

1. **Instalá las dependencias:**
   ```bash
   pip install streamlit pillow