# Vigilante de arranque

Mantiene abierta, en horario de oficina (México, lunes a viernes 7:50-20:00),
una sola conexión a la pantalla de entrada de una app en shinyapps.io, para
que su proceso de R no se duerma y nadie pague el arranque en frío.

- `scripts/vigilante/sostener.mjs`: Chrome sin ventana (el que ya trae el
  runner de GitHub) abre la pantalla de entrada y cada minuto pregunta si
  sigue conectada. Sin usuario, sin contraseña, sin datos.
- `.github/workflows/vigilante.yml`: lo arranca. La URL llega del secreto
  `VIGILANTE_URL`. Sin el secreto, el trabajo imprime `evento=apagado` y
  termina: ese es el apagador.
- El registro es público: solo imprime `evento=<nombre> [n=<cuenta>]`.
- `scripts/vigilante/test_sostener.mjs` prueba las decisiones (ventana,
  relevo, tope de 4 relevos por día); corre en cada push (`pruebas.yml`).
