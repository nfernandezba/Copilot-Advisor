# Copilot Advisor

Agente de Microsoft 365 Copilot que te dice qué herramienta de Copilot usar para cada tarea: M365 Copilot Chat, un agente de Agent Builder, Copilot Cowork, Copilot Code, un agente de Copilot Studio o GitHub Copilot app. Le describes lo que quieres hacer, te hace como mucho cuatro preguntas y te devuelve la herramienta recomendada, el razonamiento de por qué es esa y no otra, el arranque listo para usar y la señal que te haría cambiar de herramienta más adelante.

![versión](https://img.shields.io/badge/versi%C3%B3n-1.0.2-5552B4)
![tipo](https://img.shields.io/badge/tipo-agente%20declarativo-FFC000)
![plataforma](https://img.shields.io/badge/plataforma-Microsoft%20365%20Copilot-BD47BD)
![herramientas](https://img.shields.io/badge/herramientas-6-3895FF)
![CoE Toolkit](https://img.shields.io/badge/CoE-Toolkit-27B8C6)

**Versión pública: 1.0.2**

---

## Descripción

Copilot Advisor es un agente declarativo creado con Agent Builder en Microsoft 365 Copilot. Ayuda a cada persona a elegir la herramienta de Copilot adecuada antes de empezar una tarea, con un criterio único y documentado.

El agente no ejecuta la tarea. Decide contigo qué herramienta usar, prepara el arranque y te dice cuándo conviene cambiar.

## Objetivo

Responder a una pregunta que cada vez se hacen más equipos: **"Para esto que quiero hacer, ¿qué Copilot uso?"**

Con seis herramientas que se solapan en parte, es fácil acabar usando Cowork para preguntas rápidas, construyendo en Copilot Studio agentes que bastaría con hacer en Agent Builder o pegando el mismo prompt cada semana. Copilot Advisor aplica siempre las mismas reglas y explica su decisión, para que la elección sea consistente y se pueda revisar.

## Alcance

Copilot Advisor asesora sobre **qué plataforma o cliente de Copilot usar** para un caso de uso: M365 Copilot Chat, Agent Builder, Copilot Cowork, Copilot Code, Copilot Studio o GitHub Copilot app.

Queda **fuera de su alcance, de forma intencionada, la decisión de diseño** sobre si la solución debe construirse como agente, skill o plugin. Esa decisión depende de detalles que todavía no existen cuando se está evaluando un caso de uso, como el tamaño de las instrucciones, los recursos que necesita o en cuántos agentes se reutilizará. Por eso corresponde a una fase posterior, la de diseño, una vez elegida la plataforma.

## Cómo funciona

1. **Entiende la tarea.** Si no la has descrito, te pide en una frase qué quieres conseguir y qué resultado esperas.
2. **Hace las preguntas de decisión** que tu descripción no responde ya, como mucho dos por mensaje.
3. **Decide la plataforma** con un orden de prioridad fijo.
4. **Responde** con un formato fijo.

### Preguntas de decisión

| Pregunta | Qué comprueba |
|---|---|
| ¿Lo repites? | Si repites la tarea con las mismas instrucciones y las mismas fuentes. Repetir el tema no cuenta; repetir la forma de trabajar sí |
| ¿Varios pasos? | Si hay que encadenar búsquedas, análisis y redacción, o esperas un entregable completo |
| ¿Toca sistemas? | Si hay que leer o escribir en sistemas de negocio, ejecutarse sin usuario, publicarse fuera de M365 o tener entornos y versiones |
| ¿Es software? | Si el resultado es una herramienta que se usa y no un documento, y quién la mantendrá |

### Herramientas que recomienda

| Herramienta | Patrón | Úsala para |
|---|---|---|
| M365 Copilot Chat | Pregunto y reviso | Una tarea puntual, contigo en el bucle |
| Agente de Agent Builder | Repito con las mismas reglas | La misma tarea con las mismas instrucciones y fuentes, para ti o tu equipo |
| Copilot Cowork | Delego y recibo el entregable | Trabajo largo de varios pasos que termina en documentos, presentaciones o correos |
| Copilot Code | Describo y obtengo una herramienta | Una app, un dashboard o un script que construye alguien de negocio para sí o su equipo |
| Agente de Copilot Studio | Automatizo un proceso | Procesos con integraciones, autonomía, canales fuera de M365 y gobierno |
| GitHub Copilot app | Delego código y reviso la PR | Código que mantiene un equipo de desarrollo en un repositorio |

### Comportamientos especiales

- **Pipelines por etapas (ICM).** Para escalar un pipeline con contratos, scripts deterministas y aprobación humana entre etapas, el agente no hace las cuatro preguntas: decide según quién lo va a usar. Recomienda GitHub Copilot app para perfiles técnicos, o Copilot Studio para usuarios de negocio cuando el pipeline ya es estable.
- **Baja confianza.** Si el caso no está cubierto por su conocimiento, o le preguntas precios, licencias o funciones que no conoce, responde con un aviso fijo y dice qué dato le falta, en lugar de inventar.
- **Vigencia.** Compara la fecha de revisión de su documento de conocimiento con la fecha actual. Si han pasado más de 3 meses, avisa de que la guía puede estar desactualizada. No dice que la recomendación sea incorrecta, solo que existe ese riesgo.
- **Fuera de alcance.** Si la pregunta no trata de elegir o usar estas herramientas, lo dice en una frase y te pide que describas la tarea.

## Qué recibe el usuario

Cada recomendación tiene siempre cuatro partes:

| Apartado | Contenido |
|---|---|
| Herramienta recomendada | Una sola recomendación principal |
| Por qué esta y no otra | Una tabla Pregunta, Tu caso y Hacia dónde apunta, con una fila por pregunta, y una frase que explica por qué gana la herramienta recomendada |
| Cómo empezar | El arranque concreto: un prompt para Chat, un borrador de instrucciones para Agent Builder, el encargo para Cowork, la descripción de la herramienta para Copilot Code, el planteamiento del agente para Copilot Studio o la issue para GitHub Copilot app |
| Cuándo cambiar | La señal concreta que haría pasar a otra herramienta, y a cuál |

## Contenido del repositorio

```
Copilot-Advisor/
├── manifest.json               Manifiesto de la app de Microsoft 365 (versión 1.28)
├── declarativeAgent_0.json     Nombre, descripción, instrucciones, prompts de inicio y capacidades
├── color.png                   Icono en color, 192 × 192 píxeles
├── outline.png                 Icono de contorno, 32 × 32 píxeles
├── files/
│   └── Guia-Copilot-Advisor 1.docx   Documento de conocimiento
└── README.md
```

Las reglas viven en el documento de conocimiento, no en las instrucciones. Para actualizar el criterio del agente basta con cambiar el documento y volver a subirlo.

## Privacidad y tratamiento de datos

- El agente se ejecuta dentro de Microsoft 365 Copilot y respeta los permisos de cada usuario.
- No tiene acciones ni conectores a sistemas externos. Su conocimiento es el documento de la carpeta `files/`.
- Sus instrucciones le piden no solicitar ni repetir datos personales, credenciales ni información confidencial de clientes. Si el usuario los pega, trabaja con una descripción genérica.
- Cualquier persona con acceso al agente puede recibir respuestas basadas en el documento de conocimiento. No añadas a ese documento información sensible.

## Qué no hace el agente

- No ejecuta la tarea que le describes. Solo te ayuda a elegir la herramienta y te prepara el arranque.
- No consulta precios, licencias ni la configuración de tu tenant.
- No registra qué recomienda, a quién ni cuánto se usa.
- No sustituye el criterio del CoE ni del equipo de IT de tu organización.

## Cómo instalar el agente

### Requisitos

- Licencia de Microsoft 365 Copilot.
- Agent Builder disponible en tu organización, en la pestaña **Work** de la app de Microsoft 365 Copilot.

### Opción 1. Subir el zip desde el centro de administración de Microsoft 365 (recomendada)

Requiere permisos de administrador. Es la única opción que instala el agente con su documento de conocimiento incluido.

1. Descarga el contenido de este repositorio y comprímelo en un zip, con `manifest.json` en la raíz.
2. En el [centro de administración de Microsoft 365](https://admin.microsoft.com/), ve a **Agentes** > **Todos los agentes** > **Añadir agente**.
3. Selecciona **Elegir archivo**, sube el zip y espera a que se valide.
4. Revisa el nombre, el icono y los productos donde estará disponible.
5. En **Publicar**, elige los usuarios o grupos que podrán instalarlo. Para probarlo primero, selecciona solo a ti o a un grupo de prueba.

### Opción 2. Cargarlo como app personalizada en Teams

Para probarlo tú mismo si tu organización permite cargar apps personalizadas. No funciona en macOS.

1. Quita la carpeta `files/` antes de comprimir: un paquete para cargar en Teams no puede incluir archivos de conocimiento incrustados. El agente se instalará sin su documento de conocimiento.
2. En Teams, ve a **Aplicaciones** > **Administrar tus aplicaciones** > **Cargar una aplicación** > **Cargar una aplicación personalizada** y selecciona el zip.

### Opción 3. Recrearlo en Agent Builder

Para tener tu propia copia editable, sin permisos de administrador.

1. En [m365.cloud.microsoft](https://m365.cloud.microsoft), selecciona **Nuevo agente** y después **Omitir para configurar**.
2. Copia el nombre, la descripción y las instrucciones desde `declarativeAgent_0.json`.
3. En **Conocimiento**, sube el documento de la carpeta `files/`.
4. Añade los prompts de inicio de `declarativeAgent_0.json`.
5. Prueba en la pestaña **Probar** y, cuando funcione, selecciona **Crear**.

## Mantenimiento

- Cambia la **Fecha de revisión** de la primera línea del documento de conocimiento cada vez que lo actualices.
- Revísalo al menos cada 3 meses y en cada ola de novedades de Microsoft 365 Copilot.
- Si necesitas saber qué recomienda el agente, a quién y cuánto se usa, o publicarlo fuera de Microsoft 365, cópialo a Copilot Studio desde Agent Builder.

## Personalización

| Qué quieres cambiar | Dónde |
|---|---|
| Reglas de cada herramienta, señales de cambio, pipelines ICM, gobierno | `files/Guia-Copilot-Advisor 1.docx` |
| Proceso, formato de respuesta, baja confianza, vigencia | Instrucciones en `declarativeAgent_0.json` (máximo 8.000 caracteres) |
| Prompts de inicio | `conversation_starters` en `declarativeAgent_0.json` |
| Plazo de vigencia (3 meses) | Sección "Vigencia" de las instrucciones |

## Libros relacionados

- [Definiendo la estructura marco para el Centro de Excelencia de Power Platform](https://www.amazon.com/dp/B0FSDWQMHW)
- [Copilot Studio y el futuro del Centro de Excelencia de Power Platform](https://www.amazon.com/dp/B0GZGL3T1K)

## Otras herramientas del CoE Toolkit

### Agent Passport

Registro de gobierno del ciclo de vida de los agentes, desde la idea hasta la retirada, con exportación a PDF y JSON.

[Abrir Agent Passport](https://github.com/nfernandezba/Agent-Passport)

[![Copilot Studio Credits Monitor](https://github.com/nfernandezba/Agent-Passport/raw/main/assets/images/tools/tool-copilot-studio-credits-monitor.png)](https://nfernandezba.github.io/Copilot-Studio-Credits-Monitor/)

### Copilot Studio Credits Monitor

Consulta la capacidad de Copilot Studio comprada, asignada y consumida.

[Abrir Copilot Studio Credits Monitor](https://nfernandezba.github.io/Copilot-Studio-Credits-Monitor/)

[![Environment Strategy Quick Assessment](https://github.com/nfernandezba/Agent-Passport/raw/main/assets/images/tools/tool-environment-strategy-assessment.png)](https://nfernandezba.github.io/Power-Platform-Copilot-Studio-Environment-Assessment/)

### Environment Strategy Quick Assessment

Evalúa de forma rápida la estrategia de entornos de Power Platform y Copilot Studio.

[Abrir Environment Strategy Quick Assessment](https://nfernandezba.github.io/Power-Platform-Copilot-Studio-Environment-Assessment/)

[![Power Platform Tenant Inventory Explorer](https://github.com/nfernandezba/Agent-Passport/raw/main/assets/images/tools/tool-tenant-inventory-explorer.png)](https://nfernandezba.github.io/power-platform-tenant-inventory-explorer/)

### Power Platform Tenant Inventory Explorer

Explora el inventario de recursos de Power Platform de tu tenant.

[Abrir Power Platform Tenant Inventory Explorer](https://nfernandezba.github.io/power-platform-tenant-inventory-explorer/)

[![Adoption Strategy Quick Assessment](https://github.com/nfernandezba/Agent-Passport/raw/main/assets/images/tools/tool-adoption-strategy-assessment.png)](https://nfernandezba.github.io/Power-Platform-Copilot-Studio-Adoption-Strategy-Assessment/)

### Adoption Strategy Quick Assessment

Evalúa de forma rápida la estrategia de adopción de Power Platform y Copilot Studio.

[Abrir Adoption Strategy Quick Assessment](https://nfernandezba.github.io/Power-Platform-Copilot-Studio-Adoption-Strategy-Assessment/)

## Autor

**Nico Fernandez**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-nfernandezba-0A66C2)](https://www.linkedin.com/in/nfernandezba)

## Marcas registradas

Microsoft, Microsoft 365, Microsoft 365 Copilot, Copilot Studio, Copilot Cowork, Copilot Code, Microsoft Foundry, Power Platform, Power Apps, Power Automate, Dataverse, SharePoint, Teams y Azure son marcas registradas de Microsoft Corporation. GitHub y GitHub Copilot son marcas registradas de GitHub, Inc.

Este proyecto es un recurso independiente creado para la comunidad. No está afiliado, patrocinado ni respaldado por Microsoft ni por GitHub.

## Disclaimer

Copilot Advisor es una herramienta orientativa para elegir herramientas de Copilot. Sus recomendaciones se basan en un documento de conocimiento con fecha de revisión y pueden no reflejar las últimas novedades de los productos. No constituye:

- asesoramiento sobre licencias, precios ni contratos;
- una validación de seguridad, privacidad, cumplimiento ni IA responsable;
- una aprobación de arquitectura ni de paso a producción;
- un sustituto de las políticas del CoE ni del equipo de IT de tu organización.
