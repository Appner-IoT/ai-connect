# Appner AI Connect

[English](README.md) · **Español**

Pregunta a tu asistente de IA por tu flota IoT de Appner con tus propias palabras:
*"¿Cuántos dispositivos tengo?"*, *"¿Qué camiones dejaron de reportar hoy?"*,
*"¿Dónde está VEH-FRESHBOX-01?"*

Todos los asistentes se conectan al mismo servidor de Appner, `https://mcp.appner.com/mcp`, y tú
inicias sesión con tu correo, tu contraseña y el nombre de tu empresa (tenant) en Appner. El
asistente tiene exactamente tu rol en Appner y solo los datos de tu empresa. Este repositorio
incluye además **skills**: guías breves que ayudan al asistente a responder preguntas sobre la
flota (estado de los dispositivos, dispositivos sin conexión, telemetría, ubicaciones y
geocercas, alertas, comandos a dispositivos) en menos pasos.

## Cómo empezar

La [guía de conexión](https://github.com/Appner-IoT/ai-connect/wiki/Conectar) tiene los pasos
para cada asistente: Claude Code, Claude (web y escritorio), ChatGPT, OpenAI Codex, Gemini,
Antigravity y Cursor.

En Claude Code el plugin agrega tres atajos:

| Comando | Qué hace |
| --- | --- |
| `/appner-iot:fleet` | Resumen de la flota: totales, en línea y sin conexión, dispositivos que requieren atención |
| `/appner-iot:offline [horas]` | Dispositivos que dejaron de reportar, primero los más urgentes |
| `/appner-iot:where <dispositivo>` | Última ubicación conocida de un dispositivo, por nombre, IMEI o número de serie |

## Qué puede hacer el asistente

| Tu rol en Appner | El asistente puede |
| --- | --- |
| Operador | consultar dispositivos, telemetría, geocercas, alertas y comandos |
| Administrador | lo anterior, y además poner comandos en cola para los dispositivos (solo cuando tú lo pidas) y consultar el uso y el registro de auditoría |
| Propietario | lo anterior, y además ver los tokens de Grafana (los nuevos se crean en la app web de Appner) |

Para desconectar, elimina el conector o la extensión en tu asistente, o pide al administrador de
Appner de tu empresa que retire tu acceso.

## Preguntas

Contacta al administrador de Appner de tu empresa, o visita https://appner.com.

## Privacidad

Qué datos consulta y guarda el conector se describe en la
[Aviso de privacidad del producto](https://appner.com/politica-de-privacidad-del-producto/) de Appner (sección 5, conector
para asistentes de IA).
