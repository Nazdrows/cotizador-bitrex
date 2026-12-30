# Cotizador interno · Bitrex Puebla

Página de un solo archivo (`index.html`) para calcular el precio sugerido de una fumigación.

## Cómo se calcula

```
precio = servicio × gravedad  (+ % zona premium)  + cargo por traslado   → redondeado a $10
```

| Parámetro | Valor actual |
|---|---|
| Rastreros (cucarachas), base por pisos | 1 piso $640 · 2 pisos $870 · 3 pisos $1,130 (el sugerido equivale al precio medio anterior) |
| Roedores, base por pisos | igual que rastreros: $640 · $870 · $1,130 |
| Chinches | Igual que rastreros por pisos + $100 por cama (rastreros + chinches no se cobra doble) |
| Gravedad | baja ×1.0 · media ×1.2 · alta ×1.4 |
| Traslado desde Lomas de Angelópolis | hasta 3 km $0 · 5 km $20 · 8 km $40 · 10 km $70 · 12 km $100 · de 12 a 15 km también $100 · después de 15 km +$15/km |
| Departamento | precio de casa de 1 piso (ajustable en %) |
| Zona premium | +20 % sobre el servicio |
| Roedores + otra plaga en la misma visita | la otra plaga completa y roedores suma +15 % (ajustable) |
| Precio mínimo | $680 (el "desde" del catálogo): ninguna cotización baja de ahí |
| Refuerzo 15 días | 50 % del total |
| Precio a cobrar (botones) | Sugerido · Medio (−3 %) · Bajo (−5 %); el elegido va en el mensaje |

Cuadra con los dos casos reales:
- Colonia cercana (~8 km), cucarachas, baja, 1 piso → **$680** (antes precio medio)
- Casa de 2 pisos (~8 km), cucarachas, baja → **$910** (antes precio medio)

## Cambiar precios

- **Rápido (solo en tu navegador):** abre “⚙️ Ajustes de precios y mensaje” al final de la página. Ahí también puedes cambiar el texto del mensaje de WhatsApp.
- **Para todos los dispositivos:** edita el bloque `DEFAULTS` al inicio del `<script>` en `index.html` y sube el cambio.

## Publicarlo con GitHub Pages

1. Crea un repositorio nuevo (por ejemplo `cotizador-bitrex`) y sube `index.html` y este `README.md`.
2. En el repositorio: **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
3. En 1–2 minutos queda en `https://TU-USUARIO.github.io/cotizador-bitrex/`.

> Ojo: en el plan gratis de GitHub, Pages solo funciona con repositorios **públicos**, así que cualquiera con el enlace puede abrir la página (no aparece en Google porque tiene `noindex`). No pongas ahí nada que no quieras que vea un cliente.
