# Indesia: P&ID Blueprint Analyzer

Es un prototipo de equipo para cargar, visualizar y comparar planos P&ID (Piping and Instrumentation Diagrams). Lo desarrollamos para IndesIAhack 2025 usando Svelte, Vite y PDF.js.

## Qué hace

- Carga planos en formatos PDF, imagen y ZIP.
- Extrae etiquetas mediante reglas heurísticas.
- Permite comparar entre documentos.
- Tiene una integración opcional con Gemini para análisis asistido.

## Cómo funciona

El análisis principal se hace de forma local en el navegador, así que no hace falta ninguna clave externa. La integración con Gemini es opcional y cada usuario introduce su propia clave en los ajustes del navegador. Si se activa, los documentos o mensajes que se envían se transmiten a Google.

La clave del usuario se conserva en el almacenamiento de su navegador, así que solo se recomienda usarlo en un equipo de confianza.

## Limitaciones

- El análisis heurístico es un prototipo y no se ha validado para decisiones industriales.
- No se incluyen documentos industriales ni claves en el repositorio.
- Los planos de prueba se aportan desde el equipo del usuario.
