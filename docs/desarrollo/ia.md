---
layout: default
permalink: /desarrollo/ia.html
---

# IA

## Enlaces

### Cursos

* [fast.ai](https://www.fast.ai)
* [IA para todos - Coursera](https://es.coursera.org/learn/ai-for-everyone)
* [Cursos de Machine Learning Andrew Ng - Coursera](https://es.coursera.org/courses?query=andrew%20ng)
* [Stanford video lectures of course CS224n: Natural Language Processing with Deep Learning - YouTube](https://m.youtube.com/playlist?list=PLqdrfNEc5QnuV9RwUAhoJcoQvu4Q46Lja)
* [Lecture Collection | Convolutional Neural Networks for Visual Recognition - YouTube](https://m.youtube.com/playlist?list=PL3FW7Lu3i5JvHM8ljYj-zLfQRF3EO8sYv)
* [Machine Learning (aprendizaje automático) con Python: una introducción práctica](https://www.edx.org/es/course/machine-learning-aprendizaje-automatico-con-python): Reseña en [Genbeta](https://www.genbeta.com/desarrollo/ibm-lanza-curso-gratuito-espanol-machine-learning-python-que-puedes-comenzar-edx)

### TensorFlow

* [TensorFlow For Poets](https://codelabs.developers.google.com/codelabs/tensorflow-for-poets/)

### Variational Autoencoders (VAE)

* [Tutorial on Variational Autoencoders](https://arxiv.org/pdf/1606.05908.pdf)
* [Variational autoencoders](https://www.jeremyjordan.me/variational-autoencoders/)
* [Building Variational Auto-Encoders in TensorFlow](https://danijar.com/building-variational-auto-encoders-in-tensorflow/)
* [Building Autoencoders in Keras](https://blog.keras.io/building-autoencoders-in-keras.html)
* [Variational Autoencoder: Intuition and Implementation](https://wiseodd.github.io/techblog/2016/12/10/variational-autoencoder/)
* [World Models](https://worldmodels.github.io/). En [PDF](https://arxiv.org/pdf/1803.10122.pdf)

## LLMs

* [Models.dev](https://models.dev/): An open-source database of AI models.

## Hermes

### Skills interesantes

* [Skills especificación](https://agentskills.io/home)
* [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing): Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and edit-in-place modes, plus voice profiles.
* [Ponytail](https://github.com/DietrichGebert/ponytail): Impone al agente disciplina de código mínimo.
* [by2kb](https://github.com/Charlesmpc/by2kb): Convierte una URL de vídeo (Bilibili, YouTube o archivo local) en tres artefactos Markdown dentro de tu propia base de conocimiento: la transcripción original, un breve resumen de interés y notas de estudio extensas. Su flujo principal es agéntico: envías el enlace o el fichero a un agente como Hermes, que se encarga de la descarga y de la transcripción local (faster-whisper) o en la nube, y usa su propio modelo para generar los dos resúmenes. También puede usarse de forma independiente con una clave de API compatible con OpenAI.

### MCPs interesantes

* [SolidCraft](https://solidcraft.io/mcp/): Servidor MCP local de SolidCraft, un CAD paramétrico de código abierto para escritorio y navegador, que permite a los agentes de IA crear geometría y operaciones, inspeccionar y medir el diseño, hacer capturas de pantalla y deshacer o exportar, tanto en modo headless como conectados a la app de escritorio.

### Servicios e integraciones

* [AgentMail](https://www.agentmail.to/build/hermes): Servicio de correo para agentes de IA que proporciona buzones propios y permite enviar y recibir mensajes y gestionar conversaciones mediante una API. Ofrece SDKs para Python y TypeScript; requiere una cuenta y una clave de API. Su integración con Hermes no se presenta como un plugin específico.

### Guías

* [Hermes Agent Docs](https://hermes-agent.nousresearch.com/docs/user-stories)
* [Hermes Atlas](https://hermesatlas.com/): Mapa y catálogo curado de la comunidad del ecosistema de Hermes Agent de Nous Research: más de 240 herramientas, skills, plugins e integraciones de código abierto organizados por categorías, con datos actualizados de GitHub.
* [Hermes Agent: La referencia para profesionales (2026)](https://blakecrosley.com/es/guides/hermes): Guía práctica muy completa sobre Hermes Agent, el agente de IA de código abierto de Nous Research: autenticación con proveedores, archivos de configuración, sistema de skills y uso como gateway de mensajería multiplataforma.
* [Hermes Agent Blog](https://hermes-agent.ai/blog): Artículos, guías y análisis extensos sobre Hermes Agent: configuración, memoria, skills, proveedores de modelos, despliegue en VPS/Docker, integraciones de mensajería, costes y comparativas con otros agentes de IA.
* [MEGATHREAD - How Hermes Agent Memory Actually Works in 2026: Native Memory, Providers, Obsidian, Profiles, Backups & Recall Tests](https://www.reddit.com/r/hermesagent/comments/1w301d0/megathread_how_hermes_agent_memory_actually_works/): Recopilatorio muy completo sobre la memoria de Hermes Agent: funcionamiento de la memoria nativa (`MEMORY.md`/`USER.md`), búsqueda de sesiones, aciertos y mitos sobre los proveedores externos, integración con Obsidian, aislamiento por perfiles, copias de seguridad y pruebas de recuperación.

### Routers de modelos

* [AI Router](https://airouter.ch/): Router alojado en Suiza con tarifa plana (42€/mes, sin contar tokens) y API compatible con OpenAI. Da acceso ilimitado bajo política de uso razonable a Qwen3.8 y DeepSeek-V4-Flash (262K de contexto), además de embeddings, transcripción Whisper y TTS Kokoro. Sin registro de prompts ni entrenamiento con tus datos.
* [FreeLLMAPI](https://freellmapi.co/es/): Router autoalojado y de código abierto, de un solo usuario, que reúne bajo una única clave compatible con OpenAI cientos de modelos de decenas de proveedores aprovechando sus cuotas gratuitas (más de 7.000 millones de tokens gratis al mes). El router es gratis; un plan premium de pago mantiene actualizado el catálogo de modelos y cuotas.
* [OpenRouter](https://openrouter.ai/): Agregador de referencia que da acceso a cientos de modelos de multitud de proveedores mediante una única API compatible con OpenAI, con enrutado automático, fallback entre proveedores y precios competitivos.
* [OpenCode Go](https://opencode.ai/es/go) y [OpenCode Zen](https://opencode.ai/es/zen): Go es una suscripción de bajo coste (10 $/mes, o 40 $/mes en Go Plus) con límites generosos sobre modelos de código abierto seleccionados para programación agéntica; Zen es un catálogo de modelos probados y optimizados para agentes de codificación que se paga por uso (saldo prepago de 20 $), sin recargos y con auto-recarga.
* [OmniRoute](https://www.omniroute.online/): Router autoalojado de código abierto (MIT) que unifica más de 350 proveedores en un único endpoint compatible con OpenAI en `localhost:20128/v1`, con fallback automático, compresión de contexto (reduce tokens entre un 15 y un 95 %), pools de cuotas gratuitas y soporte para Claude Code, Codex, Cursor u OpenCode, entre otros.
* [9router](https://9router.com/): Router autoalojado y de código abierto (MIT) que unifica más de 60 proveedores y 9 tipos de servicio (chat, embeddings, TTS, STT, imagen, vídeo, búsqueda y fetch web) en un único endpoint compatible con OpenAI en `localhost:20128/v1`. Su enrutado en 3 niveles (suscripción → barato → gratis) con fallback automático evita cortes al agotar cuotas, e incluye modo Caveman y RTK para ahorrar entre un 20 y un 65 % de tokens. Compatible con Claude Code, Codex, Cursor, Cline, Copilot, Hermes Agent y más.