# RindeViaje — Calculadora de Presupuestos para Viajes en Auto

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Demo](https://img.shields.io/badge/Demo-rindeviaje.vercel.app-003B71?logo=vercel)](https://rindeviaje.vercel.app)

Aplicación web liviana para calcular el presupuesto estimado de un viaje en auto en Argentina: combustible, peajes, alojamiento, alquiler de vehículo, comida y gastos extras, con división por viajero y por día.

## Funcionalidades

- **Cálculo de combustible:** distancia en km, consumo estimado del vehículo, tipo de combustible y precio actualizado desde `precios.json`.
- **Alojamiento y gastos:** viajeros, días/noches, alojamiento, alquiler de vehículo opcional, comida/viáticos, peajes y gastos extras dinámicos.
- **Resumen visual:** costo total estimado y desglose por categoría (combustible, alojamiento, peajes y extras).
- **Origen y destino:** planificación clara del recorrido.

## Stack

- HTML5 + Tailwind CSS + JavaScript vanilla (sin pasos de build)
- Desplegado en **Vercel** → [rindeviaje.vercel.app](https://rindeviaje.vercel.app)

## Uso local

Abrí `index.html` en tu navegador o levantá un servidor estático local:

```bash
npx serve .
```

## Licencia

MIT © 2026 Emiliano Zarza
