# Asistente Virtual de Atención al Paciente 24/7 en WhatsApp (n8n + Gemini)

[![n8n](https://img.shields.io/badge/Orquestación-n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)](https://n8n.io/)
[![WhatsApp Cloud API](https://img.shields.io/badge/Canal-WhatsApp_Business_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://developers.facebook.com/docs/whatsapp/cloud-api)
[![Google Gemini](https://img.shields.io/badge/IA_&_Audio-Google_Gemini-4285F4?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)
[![Google Sheets](https://img.shields.io/badge/Base_de_Datos-Google_Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)](https://workspace.google.com/products/sheets/)
[![Gmail](https://img.shields.io/badge/Escalamiento-Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](https://workspace.google.com/products/gmail/)

Asistente conversacional autónomo diseñado para consultorios médicos y negocios de servicios. Atiende consultas por WhatsApp las 24 horas del día, comprende tanto **mensajes de texto como notas de voz**, consulta tarifas y horarios en tiempo real desde Google Sheets, registra nuevas solicitudes y escala automáticamente casos delicados a un humano vía Gmail.

---

## Demostración

> *(Espacio reservado para incrustar el GIF o enlace al video de 2 minutos grabado en Canva)*
>
> ![Demo del Asistente en WhatsApp](./assets/demo-whatsapp.gif)

---

## El Problema de Negocio

En consultorios médicos y pequeñas empresas de servicios, una gran parte de las citas y ventas se pierden por tres cuellos de botella operativos:
1. **Mensajes fuera de horario:** Pacientes que escriben en la noche o fines de semana y buscan otra opción si no reciben respuesta inmediata.
2. **Fricción con notas de voz:** Clientes que prefieren enviar audios largos que el equipo no puede escuchar mientras atiende presencialmente.
3. **Carga repetitiva:** Horas invertidas respondiendo siempre los mismos horarios, ubicación y tarifas, en lugar de enfocarse en casos prioritarios.

---

## La Solución y Arquitectura

El sistema utiliza **n8n** como orquestador principal conectado a la API oficial de **Meta WhatsApp Business Cloud** y potenciado por **Google Gemini**.

```text
[WhatsApp del Paciente]
         │
         ▼
 [WhatsApp Trigger]
         │
         ▼
    [Interruptor] ──(text)──────────────────────────────┐
         │                                              │
      (audio)                                           ▼
         │                                       ┌─────────────┐
         ▼                                       │ Agente de IA│ ──► [Enviar mensaje (WhatsApp)]
[Descargar Media (Meta)]                         │   (Gemini)  │
         │                                       └──────┬──────┘
         ▼                                              │
 [Solicitud HTTP (GET)]                          Herramientas y Memoria
         │                                      ├── Memoria simple (por teléfono)
         ▼                                      ├── Google Sheets: Leer tarifas/servicios
 [Analizar Audio (Gemini)] ─────────────────────┤── Google Sheets: Leer FAQs/horarios
                                                ├── Google Sheets: Crear nueva solicitud
                                                └── Gmail: Escalamiento a humano
```

### Capacidades Clave
* **Procesamiento Multimodal (Texto y Voz):** Un nodo `Switch` detecta el tipo de mensaje. Si es una nota de voz (`audio`), el flujo obtiene la URL temporal de Meta, descarga el archivo binario (`audio/ogg`) mediante una solicitud HTTP autenticada y lo transcribe en español con **Google Gemini** antes de pasarlo al agente.
* **Control Sin Código para el Cliente:** Las tarifas, servicios y preguntas frecuentes viven en **Google Sheets**. El dueño del negocio puede actualizar un precio en segundos y el asistente refleja el cambio al instante.
* **Escalamiento Humano con Contexto:** Cuando el paciente solicita hablar con una persona, pregunta por interpretación de exámenes o presenta un caso fuera de la base de conocimiento, el agente dispara un correo automático en **Gmail** incluyendo **Nombre completo, Teléfono y Motivo exacto**.
* **Arquitectura Modular Multi-Nicho:** Aunque el caso base es el asistente *"Sam"* para un consultorio de Medicina Interna, el flujo está diseñado para adaptarse a odontología, estéticas, restaurantes o talleres cambiando únicamente el *System Prompt* y las hojas de cálculo.

---

## Stack Tecnológico

| Componente | Tecnología | Rol en el sistema |
| :--- | :--- | :--- |
| **Orquestación** | n8n | Lógica de enrutamiento, manejo de binarios y ejecución del Agente de IA. |
| **Mensajería** | Meta WhatsApp Business Cloud API | Recepción de webhooks (texto/audio) y envío de respuestas. |
| **Motor de IA** | Google Gemini API | Razonamiento conversacional, uso de herramientas y transcripción de audio. |
| **Base de Conocimiento** | Google Sheets | Almacenamiento editable de tarifas, FAQs y registro de solicitudes. |
| **Notificaciones** | Gmail | Alertas en formato HTML para escalamiento al equipo humano. |

---

## Estructura del Repositorio

```text
whatsapp-ai-assistant-n8n/
├── README.md                     # Documentación principal del proyecto
├── docs/
│   ├── arquitectura-flujo.png    # Captura del lienzo en n8n
│   └── documentacion-tecnica.md  # Detalle técnico nodo por nodo y troubleshooting
├── workflows/
│   └── agente-whatsapp-n8n.json  # Plantilla del flujo en n8n (sin credenciales)
├── prompts/
│   └── system-prompt-sam.md      # Ingeniería de prompts del asistente
└── assets/
    └── demo-whatsapp.gif         # Demostración visual de uso
```

---

## Cómo Replicar este Proyecto

1. **Importar el flujo:** Descarga el archivo `workflows/agente-whatsapp-n8n.json` e impórtalo en tu instancia de n8n.
2. **Configurar credenciales:**
   * **Meta for Developers:** Crea una app de WhatsApp Business y configura el `App ID`, `App Secret` y un **Token Permanente** (System User).
   * **Google Gemini:** Agrega tu API Key en las credenciales de *Google Gemini (PaLM) API*.
   * **Google Workspace:** Conecta tus credenciales OAuth para Google Sheets y Gmail.
3. **Personalizar variables:**
   * Reemplaza el `Phone Number ID` en el nodo **Enviar mensaje**.
   * Conecta tus propias hojas de Google Sheets en las herramientas del agente.
   * Actualiza el correo destinatario en el nodo **escalar_a_humano**.
4. **Activar:** Publica el flujo en n8n y verifica la clave de sesión (`Session Key`) en el nodo de memoria usando `{{ $('WhatsApp Trigger').item.json.messages[0].from }}` para aislar cada conversación.

---

## Hoja de Ruta (Próximas Mejoras)

* [ ] Integración bidireccional con **Google Calendar** para agendamiento automático de citas.
* [ ] Procesamiento de imágenes y documentos PDF (lectura de comprobantes de pago y órdenes médicas).
* [ ] Migración de memoria volátil a base de datos persistente (**PostgreSQL / Supabase**).
* [ ] Implementación de un *Error Workflow* dedicado con alertas automáticas de monitoreo.

---

## Contacto

**Yoselyn Mogollón** — *Automatización de Operaciones e IA*

* **LinkedIn:** `[Tu enlace a LinkedIn]`
* **Portafolio / Web:** `[Tu enlace]`
* **Correo:** `[Tu correo profesional]`
