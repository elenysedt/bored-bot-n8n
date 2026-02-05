{\rtf1\ansi\ansicpg1252\cocoartf2822
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Pre-entrega: Bored Bot (Asistente de Actividades)\
\
Elenys Diaz Tejjidor\
\
**Nombre del caso:** Asistente de Actividades Din\'e1mico con Validaci\'f3n de Entrada.\
\
### Descripci\'f3n del Workflow\
Este flujo permite a un usuario obtener sugerencias de actividades basadas en el n\'famero de participantes, interactuando a trav\'e9s de un bot de Telegram.\
\
### Descripci\'f3n de los Nodos:\
1. **Telegram Trigger:** Inicia el flujo al recibir cualquier mensaje del usuario.\
2. **IF (Validaci\'f3n de Entrada):** Utiliza una expresi\'f3n regular (Regex: `^[0-9]+$`) para verificar si el usuario envi\'f3 un n\'famero o un texto. Si es texto (ej. "Hola"), env\'eda un saludo instructivo; si es n\'famero, avanza a la API.\
3. **HTTP Request:** Realiza una consulta GET a la Bored API. Se utiliza la funci\'f3n `parseInt()` para asegurar que el dato del mensaje sea procesado como un n\'famero entero por el par\'e1metro `participants`.\
4. **IF (Condicional Social):** Eval\'faa si la actividad devuelta es de tipo "social".\
5. **Telegram Send Message:** Notifica la actividad al usuario o el saludo de bienvenida seg\'fan el camino tomado.\
\
### Buenas Pr\'e1cticas Aplicadas:\
* **Manejo de Datos:** Validaci\'f3n de tipos de datos mediante Regex y conversi\'f3n de String a Integer con expresiones de n8n.\
* **Seguridad:** Uso del gestor de credenciales de n8n para el Bot Token de Telegram, evitando la exposici\'f3n de datos sensibles en el archivo JSON.\
* **Experiencia de Usuario (UX):** El flujo maneja entradas no v\'e1lidas (saludos o texto) sin romperse, guiando al usuario para que env\'ede el dato correcto.\
* **Idempotencia:** Cada mensaje se procesa de forma independiente bas\'e1ndose en el Chat ID del remitente.}