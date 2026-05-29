# INMENSIA HoldCo — Dashboard Financiero

Simulador financiero interactivo del modelo de adquisición de administradores de fincas (AAFF). Horizonte 5 años (2025–2029).

## Demo

🔗 [inmesia-holdco-jlv2.vercel.app](https://inmesia-holdco-jlv2.vercel.app)

## Qué incluye

- **Dashboard** — KPIs ejecutivos, ingresos por vertical con % y gráficos en tiempo real
- **Operativo** — P&L participadas 100%, evolución cartera y CCPP
- **Community & Property** — parámetros de conversión editables servicio a servicio
- **HoldCo P&L** — cuenta de resultados y cash flow de la holding
- **Valoración** — DCF, múltiplo EBITDA y múltiplo Revenue comparados
- **Adquisiciones** — cronograma semestral y cartera de AAFF

## Parámetros simulables

Todos los sliders del panel lateral son editables en tiempo real:

| Bloque | Variables |
|--------|-----------|
| Generales | CCPP/AAFF, Facturación, Múltiplo compra, Stake, Crecimiento |
| Valoración | WACC, g, Múltiplo EBITDA, Múltiplo Revenue, Tasa impositiva |
| Costes AAFF | % Personal Año 1–5, % Otros gastos Año 1–5 |
| CAPEX & NOF | % CAPEX, % Amortización, % Capital de trabajo, Tipo interés |
| HoldCo | Personal y costes fijos Año 1 y Año 5 |

El botón **↺ Restaurar valores base** devuelve todos los parámetros a los valores del modelo Excel original.

## Stack

Archivo HTML único — sin dependencias ni build step.

- [Chart.js 4.4](https://www.chartjs.org/) — gráficos
- [Google Fonts — Manrope + DM Mono](https://fonts.google.com/)
- Logo embebido en base64

## Deploy en Vercel

El repo contiene dos archivos:

```
index.html      ← dashboard completo
vercel.json     ← routing SPA
```

Conecta el repo en [vercel.com](https://vercel.com), selecciona framework **Other** y despliega. No requiere build command ni output directory.

---

*Documento confidencial · INMENSIA Group · 2025*
