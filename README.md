# ION · Demo de Triage Logístico

Demo **100% visual** (sin backend) que muestra cómo ION absorbe una avalancha de
alertas logísticas que un operador humano no alcanza a procesar, las **analiza**,
descarta **falsos positivos** y **baja prioridad**, y reparte solo las **alertas
reales** a los operarios por zona.

Un solo archivo autocontenido: `index.html` (HTML + CSS + JS, sin dependencias
salvo la fuente de Google Fonts, opcional).

## Flujo de la demo

1. **▶ Iniciar** → llueven alertas sobre el mapa y caen en la tarjeta de ION;
   el medidor de *capacidad humana* se satura en rojo.
2. **Analizar con ION ⟶** → barrido radar; marca falsos positivos (rojo) y baja
   prioridad (ámbar), deja las reales (verde).
3. Reparte las reales a **Operario 1 / 2 / 3** (Zona Norte / Centro / Sur).
4. **Resumen** con métricas y comparación contra el operador humano.

## Probar en local

Cualquier servidor estático sirve. Por ejemplo:

```bash
python -m http.server 4321
# abrir http://localhost:4321
```

O simplemente abrir `index.html` en el navegador (doble clic).

## Publicar en GitHub Pages

1. Crear un repo (p. ej. `ion-demo-logistica`) y subir estos archivos a la raíz:
   ```bash
   git init
   git add .
   git commit -m "Demo ION triage logístico"
   git branch -M main
   git remote add origin https://github.com/<usuario>/ion-demo-logistica.git
   git push -u origin main
   ```
2. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a
   branch**, rama `main`, carpeta `/ (root)`. Guardar.
3. En ~1 min queda en `https://<usuario>.github.io/ion-demo-logistica/`.

## Ajustes rápidos

Todo está en el bloque `CONFIG` dentro de `index.html`:

- `total` — cantidad de alertas (48 por defecto)
- `spawnEvery` — velocidad de llegada (ms)
- `ratio` — proporción real / falso positivo / baja prioridad
- `ZONES` — zonas, colores y operario asignado
- `CATALOG` — textos e iconos de cada tipo de alerta
