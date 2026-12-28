# Indesia: P&ID Blueprint Analyzer

Prototipo de equipo para cargar, visualizar y comparar planos P&ID (Piping and Instrumentation Diagrams). Desarrollado para IndesIAhack 2025 con Svelte, Vite y PDF.js.

## Qué hace

- Carga de planos en formatos PDF, imagen y ZIP.
- Extracción de etiquetas mediante reglas heurísticas.
- Comparación entre documentos.
- Integración opcional con Gemini para análisis asistido.

## Cómo funciona

El análisis principal es local en el navegador, sin necesidad de clave externa. La integración con Gemini es opcional: cada usuario introduce su propia clave en los ajustes del navegador. Si se activa, los documentos o mensajes enviados se transmiten a Google.

La clave del usuario se conserva en el almacenamiento de su navegador. Solo se recomienda en un equipo de confianza.

## Limitaciones

- El análisis heurístico es un prototipo. No se ha validado para decisiones industriales.
- No se incluyen documentos industriales ni claves en el repositorio.
- Los planos de prueba se aportan desde el equipo del usuario.
