# Extracción y análisis automatizado de datos del circuito WTA

Proyecto de la asignatura **Adquisición y Transmisión de Datos (ATD)** – Grado en Ciencia de Datos, UPV. Grupo 11.

Aplicación cliente-servidor en Python que obtiene datos del circuito profesional de tenis femenino (WTA) de varias fuentes web, los cruza y responde a las consultas del usuario a través de sockets TCP.

## Funcionalidades

| Opción del menú | Funcionalidad | Fichero | Fuentes |
|---|---|---|---|
| 1 | ¿Quién ganaría? (probabilidad de victoria según el Elo) | `predecir.py`, `predecir2.py` | Tennis Abstract |
| 2 | Jugadoras infravaloradas y sobrevaloradas | `tabstract_ltennisGOOD.py` | Live Tennis + Tennis Abstract |
| 3 | Jugadoras que más mejoran (semana actual frente a la anterior) | `ranking.py` | WTA (ranking oficial) |
| 4 | Mejores jugadoras por superficie | `funcion_jugadoras.py` | Tennis Abstract |
| 5 | Meteorología histórica de un torneo | `consulta_meteorologia.py` | WTA (torneos) + Open-Meteo |

## Estructura del código

**Comunicación**
- `servidor.py`: servidor TCP. Recibe las peticiones, llama a la funcionalidad correspondiente y devuelve el resultado.
- `cliente.py`: cliente TCP con el menú para el usuario. Envía las peticiones al servidor y muestra las respuestas.

**Extracción de datos**
- `livetennis.py`: ranking WTA en directo de Live Tennis (requests + BeautifulSoup). Incluye `normalizar_nombre()`.
- `tennis_abstract.py`: ranking Elo global y por superficie de Tennis Abstract (Selenium).
- `wta_weather.py`: lista de torneos y datos de cada torneo (ciudad, fechas, superficie) de la web de la WTA (Selenium).
- `weatherAPI.py`: coordenadas de una ciudad y datos meteorológicos históricos de la API de Open-Meteo.

**Funcionalidades**
- `predecir.py`, `predecir2.py`, `tabstract_ltennisGOOD.py`, `ranking.py`, `funcion_jugadoras.py` y `consulta_meteorologia.py` (ver la tabla anterior).

## Requisitos

- Python 3
- Google Chrome (lo utiliza Selenium)
- Librerías:

```
pip install requests beautifulsoup4 selenium
```

## Ejecución

1. Abrir una terminal en la carpeta del proyecto y arrancar el servidor:

```
python servidor.py
```

2. En otra terminal, arrancar el cliente:

```
python cliente.py
```

3. Elegir una opción del menú e introducir los datos que se piden.

Por defecto, el servidor escucha en `127.0.0.1`, puerto `5000`. Se puede cambiar con `--host` y `--puerto` (por ejemplo, `python servidor.py --puerto 6000`, y lo mismo en el cliente).

Algunas consultas tardan varios minutos, porque Selenium abre un navegador para extraer los datos.

## Comunicación cliente-servidor

- Socket TCP. El cliente abre una conexión por cada consulta.
- Los mensajes se envían en formato JSON (UTF-8) y terminan con un salto de línea, que marca el final del mensaje.
- Petición: `{"operacion": "...", "parametros": {...}}`
- Respuesta: `{"ok": true, "resultado": ...}` o `{"ok": false, "error": "..."}`
