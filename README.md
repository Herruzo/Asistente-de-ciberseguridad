# Asistente de ciberseguridad y cumplimiento con IA y RAG

Proyecto de fin de curso de Antonio Mata Herruzo para el programa #IMPACT / #include13 de Fundación GoodJob. El proyecto explora el análisis de políticas de seguridad con inteligencia artificial y recuperación de documentación mediante RAG.

## Qué hace

El asistente combina n8n, Qdrant y modelos de OpenAI para consultar documentos de referencia sobre seguridad y analizar una política empresarial en PDF. Sus respuestas sirven como apoyo inicial y deben ser revisadas por una persona; no constituyen una auditoría ni garantizan el cumplimiento normativo. La calidad y la trazabilidad dependen de los documentos realmente cargados y de la respuesta generada.

## Flujos

1. **Carga_Document_RAG**: lee archivos PDF desde una carpeta local, extrae el texto y almacena sus representaciones vectoriales en Qdrant.
2. **Evaluar_Politica_Seguridad_RAG**: permite formular consultas por chat a un agente que dispone de Qdrant como herramienta de recuperación.
3. **Analizar_Politica_Empresa_RAG**: recibe una consulta y una política en PDF mediante un formulario, extrae el texto y genera un informe en HTML. El PDF se obtiene mediante la opción de impresión del navegador.

Los prompts mencionan RGPD, ENS, ISO 27001/27002 y otras referencias. El alcance real depende de qué documentos se hayan indexado; los documentos normativos no se incluyen en este repositorio.

## Arquitectura

```text
PDF normativos → extracción → embeddings → Qdrant
Consulta o política PDF → n8n → agente con consulta a Qdrant → respuesta o informe HTML
```

## Contenido

- `workflows/`: los tres flujos exportados en formato JSON.
- `docs/`: informes técnicos del proyecto (portada corregida en el primero).
- `docker-compose.example.yml`: ejemplo orientativo para arrancar n8n y Qdrant.
- `.env.example` y `.gitignore`: plantilla de variables y exclusiones.

## Cómo probarlo en local

1. Instala Docker y Docker Compose. Revisa `docker-compose.example.yml`: es un ejemplo, no una copia exacta de la instalación original. Arráncalo con `docker compose -f docker-compose.example.yml up -d`.
2. Abre `http://localhost:5678`, configura n8n y crea tus propias credenciales de OpenAI y Qdrant. Los JSON se proporcionan sin referencias a las credenciales originales; selecciónalas en los nodos después de importar.
3. Importa los tres JSON desde n8n. Revisa la compatibilidad de versiones, los modelos, la configuración de los nodos y la conexión entre n8n y Qdrant.
4. El flujo de carga busca PDF en `/home/node/.n8n-files/*.pdf` y usa la colección `rgpd_docs`. El volumen de ejemplo monta la carpeta local `documentos` en esa ruta. Créala, añade documentos que tengas derecho a usar y ajusta rutas y colección a tu entorno. Indexa los documentos antes de consultar.
5. Ejecuta los flujos manualmente o mediante el chat y el formulario según corresponda. Para generar PDF desde el HTML, ábrelo en el navegador y usa Imprimir → Guardar como PDF.

El archivo `.env.example` es ilustrativo: el Compose incluido no consume automáticamente todas sus variables. El acceso a OpenAI requiere cuenta y puede generar costes. Esta configuración de ejemplo es para uso local; revisa autenticación y seguridad antes de exponer servicios.

## Limitaciones

Los flujos se exportaron de una instalación local y no se han probado en un entorno nuevo. Pueden necesitar ajustes de versiones, credenciales, rutas, colección y permisos. Los informes documentan el desarrollo y reflejan el estado y las decisiones del momento en que fueron redactados. No se incluyen documentos normativos sujetos a licencia ni una base Qdrant precargada.

## Autor

Antonio Mata Herruzo · Proyecto formativo de IA aplicada a ciberseguridad.
