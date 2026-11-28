# TRIS Lab (app)

Aplicación web instalable (PWA) que muestra los resultados oficiales de TRIS,
combinaciones **experimentales** selladas antes de cada sorteo, su evaluación
frente al azar y un simulador **sin dinero real**.

No existe evidencia estadística de ventaja sobre el azar: el valor esperado de
toda apuesta TRIS es ≈ −50 %. Nada de lo publicado aquí es una recomendación
de juego.

- `estado/vivo.jsonl`: memoria de predicciones selladas (cadena sha256; el
  historial de Git y su hora de commit prueban que se sellaron antes del sorteo).
- `estado/conteos_replay.json`: estado del aprendizaje continuo.
- El sitio lo actualiza `.github/workflows/actualizar.yml` cada mañana.
