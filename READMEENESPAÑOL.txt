🤖 Bot de Trading de Valor y Momentum (pe_bot.py)
📄 Descripción General
Este script de Python es una herramienta avanzada de análisis y simulación de trading diseñada para evaluar acciones utilizando un conjunto robusto de métricas fundamentales y técnicas.
El bot combina criterios de inversión de valor (basado en P/E, P/B y Deuda/Patrimonio) con análisis de momentum y sobrecompra/sobreventa (usando SMA 200 y RSI) para generar señales de trading claras (STRONG_BUY, BUY, HOLD, SELL, STRONG_SELL).
Es ideal para automatizar el proceso de filtrado de acciones y simular estrategias de inversión antes de comprometer capital real.
✨ Características Principales
* Análisis Multifactorial: Evalúa las acciones basándose en:
   * P/E (Price-to-Earnings): Criterio principal de compra/venta.
   * P/B (Price-to-Book): Filtro adicional para compras de valor.
   * D/E (Deuda-a-Patrimonio): Métrica de salud financiera.
   * SMA 200 (Media Móvil Simple de 200 días): Para confirmar momentum de largo plazo.
   * RSI (Índice de Fuerza Relativa): Para detectar condiciones de sobrecompra (Overbought) o sobreventa (Oversold).
* Simulación de Portafolio: Incluye una clase Portfolio para simular operaciones, calcular el efectivo restante y aplicar tasas de comisión.
* Modos de Ejecución: Soporta ejecución única (--once) o en bucle continuo (--loop) con intervalos definibles.
* Fuente de Datos: Utiliza la librería yfinance para obtener datos financieros y de precios actualizados.
🛠️ Instalación
Asegúrate de tener Python 3.x instalado. Luego, instala las dependencias necesarias:
pip install pandas yfinance requests python-dotenv tqdm

🚀 Uso
El bot puede ejecutarse en modo de Interfaz de Línea de Comandos (CLI) o en modo Interactivo (si se ejecuta sin argumentos).
1. Modo Interactivo
Simplemente ejecuta el script y sigue las indicaciones en español:
python pe_bot.py

2. Modo CLI (Ejemplo Completo)
Ejecuta una vez la simulación de portafolio para tickers de valor, estableciendo un umbral de P/E de compra más alto y una comisión del 0.1%:
python pe_bot.py \
   --once \
   --simulate \
   --simulate-cash 50000 \
   --tickers WMT,JPM,XOM,CVX \
   --buy-threshold 18.0 \
   --commission-rate 0.001 \
   --sma-required

⚙️ Parámetros de Configuración Clave
Puedes ajustar estos valores mediante argumentos CLI o editando las variables de entorno:
Parámetro
	Argumento CLI
	Valor por Defecto
	Descripción
	Tickers
	--tickers
	AAPL,MSFT,AMZN,GOOGL
	Lista de símbolos separados por coma.
	Umbral de Compra (P/E)
	--buy-threshold
	12.0
	Genera BUY si P/E < X.
	Umbral de Venta (P/E)
	--sell-threshold
	25.0
	Genera SELL si P/E > X.
	Umbral P/B
	--pb-threshold
	3.0
	Confirma STRONG_BUY si P/B < X.
	Requerir SMA 200
	--sma-required
	False
	Requiere Precio > SMA 200 para STRONG_BUY.
	Tasa de Comisión
	--commission-rate
	0.0
	Comisión por operación (ej. 0.001 es 0.1%).
	Modo Bucle
	--loop
	False
	Ejecución continua.
	Intervalo (minutos)
	--interval
	60
	Tiempo de espera entre ejecuciones en modo bucle.
	🔒 Propiedad y Licencia
Autor: pmonsivaisrivera08
Licencia:
Este software es completamente propietario. No está distribuido bajo ninguna licencia de código abierto. Todos los derechos reservados al autor.