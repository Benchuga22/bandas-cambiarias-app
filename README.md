# Bandas Cambiarias

Página que grafica el dólar mayorista contra las bandas cambiarias del BCRA
desde el inicio del régimen (14/04/2025).

**Ver online:** https://benchuga22.github.io/bandas-cambiarias-app/

Es un único `index.html` estático publicado con GitHub Pages (Settings → Pages →
Deploy from a branch → `main` / `(root)`). La versión anterior en Streamlit
sigue en el repo mientras dure la transición.

## Datos

| Archivo | Qué tiene | Fuente |
|---|---|---|
| `data/mayorista.csv` | Cierre diario del dólar mayorista (`fecha, precio`) | [A3 Mercados / MAE](https://marketdata.mae.com.ar/titulos/FOR/UST$T?plazo=000&segmento=M&moneda=T) — UST$T, plazo 000, segmento mayorista |
| `data/bandas.csv` | Límites de la banda (`fecha, piso, techo`) | [API de estadísticas del BCRA](https://api.bcra.gob.ar/estadisticas/v4.0/monetarias) — series 1187 (piso) y 1188 (techo) |

El último punto del gráfico se toma en vivo de [DolarAPI](https://dolarapi.com/v1/dolares/mayorista)
cada vez que se abre la página. Si no responde, se muestra sólo el histórico.

## Actualización automática

El workflow [`actualizar-datos`](.github/workflows/actualizar_datos.yml) corre de lunes a viernes
a las 16:47 y a las 20:47 (hora Argentina), baja ambas series y commitea los CSV sólo si hubo cambios.
Si alguna fuente falla, guarda la otra y el workflow queda en rojo (GitHub avisa por mail).

La página lee los CSV desde `raw.githubusercontent.com` y no de su propia copia, porque los commits
del bot no vuelven a publicar GitHub Pages. Los datos nuevos aparecen a los pocos minutos.

Para correrlo a mano: pestaña **Actions → actualizar-datos → Run workflow**. El campo opcional
"desde" permite rehacer el histórico del mayorista desde una fecha (`YYYY-MM-DD`).

## Correr localmente

```bash
# la página: http://localhost:8000
python -m http.server

# la versión anterior en Streamlit
pip install -r requirements.txt
streamlit run app3.py

# actualizar los datos a mano
python scripts/actualizar_mayorista.py
python scripts/actualizar_bandas.py
```
