# Análisis de viajes de taxi de NYC

## Objetivo

Analizar los viajes de taxi de NYC para identificar patrones de demanda,
distancia, duración, propinas, pagos y calidad de datos.

## Dataset

- Fuente: NYC Taxi & Limousine Commission
- Período esperado: octubre de 2026
- Formato: Parquet
- Ubicación local: `data/raw/`
- El archivo de datos no se incluye en Git.

## Preguntas de negocio

1. ¿Qué días y horarios tienen más viajes?
2. ¿Cuáles son las zonas con más recogidas y destinos?
3. ¿Cómo varían la distancia y duración según la hora o el día?
4. ¿Qué porcentaje de viajes deja propina?
5. ¿Qué formas de pago se usan más?
6. ¿Qué registros parecen inválidos o atípicos?

## Estructura

- `data/raw/`: archivos descargados sin modificar. El parquet con los datos, y el csv de zone_lookup que relaciona los IDs de las zonas con sus nombres.  
- `data/processed/`: datos derivados localmente.
- `notebooks/`: análisis exploratorio.
- `src/`: código reutilizable del pipeline.
- `docs/`: notas y documentación del proyecto.

## Estado

- [x] Dataset descargado y leído.
- [x] Período revisado.
- [x] Faltantes identificados.
- [x] Filas fuera de octubre identificadas y excluidas del análisis.
- [ ] Perfil de calidad y reglas de limpieza.
- [ ] Análisis de las preguntas de negocio.