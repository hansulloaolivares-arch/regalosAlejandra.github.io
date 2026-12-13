# 🎁 Dashboard de Regalos 2026

Panel de control interactivo conectado en tiempo real a **Google Sheets** mediante **Google Apps Script**, desplegado de forma gratuita con **GitHub Pages**.

## 📊 Características

* **KPIs en vivo:** Presupuesto total acumulado, cantidad de artículos, promedio por regalo e inversión máxima.
* **Visualización dinámica:** Gráfico de gasto diario y ranking de los 5 regalos de mayor valor.
* **Tabla interactiva:** Búsqueda instantánea por nombre, filtro por fecha y ordenamiento por columna.
* **Actualización cada 1 hora:**
  * **Backend:** `CacheService` de Google Apps Script con expiración de 3.600 segundos y activador horario (`actualizarCacheCadaHora`).
  * **Frontend:** Polling automático cada 60 minutos más botón de sincronización manual bajo demanda.

## 🚀 Estructura del Proyecto

```text
├── index.html   # Interfaz web completa (Tailwind CSS + Chart.js + Fetch API)
└── README.md    # Documentación del proyecto