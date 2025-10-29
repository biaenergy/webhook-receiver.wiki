# Documentación consumo de energía y estados de facturas

📋 ### Guía de Configuración de Webhooks de Energía - BIA Energy

🎯 ¿Qué es un Webhook de energía?
Un webhook es como un "mensajero automático" que envía información de tu consumo de energía a una dirección web que tú especifiques, de forma automática y programada.
Piénsalo así: Es como tener un asistente que cada mes te envía un reporte completo de tu consumo de energía directamente a tu sistema o aplicación.

🔧 Configuración Paso a Paso
1. Información Básica del Webhook
Nombre del Webhook:
Dale un nombre descriptivo, por ejemplo: "Reporte Mensual Energía - Oficina Principal"
Este nombre te ayudará a identificar el webhook en el futuro
URL de Destino:
Esta es la dirección web donde quieres recibir la información
Ejemplo: https://tu-sistema.com/recibir-datos-energia
Importante: Esta URL debe estar funcionando y lista para recibir datos
Clave Secreta:
Es como una "contraseña" que garantiza que los datos vienen realmente de BIA Energy
Debe ser una clave fuerte y única
Ejemplo: mi-clave-secreta-energia-2024

2. Tipo de Datos: Consumo Energético
Selecciona "Consumo Energético" para recibir información sobre:
Cuánta energía has consumido
En qué momentos del día/mes
Qué tipo de energía (activa, reactiva, etc.)

3. Agrupación de Datos
Opción "Mes":
Los datos se agrupan por mes completo
Recibirás un resumen mensual de todo el consumo
Ideal para análisis de tendencias a largo plazo
¿Por qué elegir "Mes"?
Te permite ver patrones de consumo estacionales
Facilita la comparación mes a mes
Es perfecto para reportes ejecutivos

4. Tipos de Energía a Incluir
✅ Activa: La energía que realmente consumes y pagas
✅ Activa Exportada: Energía que generas y devuelves a la red
✅ Reactiva Inductiva: Energía "invisible" que afecta la eficiencia
✅ Reactiva Capacitiva: Energía de compensación
Recomendación: Marca todas las opciones para tener un panorama completo de tu consumo.

5. Frecuencia de Envío
"Mes - Envío el primer día de todos los meses a las 8:00am"
¿Qué significa esto?
Cada mes, el día 1, a las 8:00 AM
Recibirás automáticamente el reporte del mes anterior
Por ejemplo: El 1 de febrero recibirás el reporte de enero
¿Por qué el día 1?
Los datos del mes anterior ya están completos
Tienes tiempo para procesar la información antes de las facturas
Es un momento ideal para análisis y planificación

📊 ¿Qué Información Recibirás?
Cada mes recibirás un archivo con:

📅 Período: Enero 2024
🏢 Contrato: Oficina Principal
📈 Datos por mes:
   - Enero: 1,250 kWh activa
   - Febrero: 1,180 kWh activa
   - Marzo: 1,320 kWh activa


Incluye:
Consumo total por mes
Desglose por tipo de energía
Comparación con meses anteriores
Datos de todos tus contratos

🛡️ Seguridad y Verificación
¿Cómo sabemos que los datos son auténticos?
Firma Digital: Cada envío incluye una "firma" única
Timestamp: Cada mensaje tiene fecha y hora exacta
Clave Secreta: Solo quien tenga tu clave puede verificar la autenticidad
Es como recibir un paquete con:
Sello de BIA Energy (firma digital)
Fecha de envío (timestamp)
Código de verificación (clave secreta)

🔧 Configuración Técnica para Desarrolladores
Si tienes un desarrollador, comparte esta información:
Headers Requeridos:

X-Webhook-Signature: [firma-hmac-sha256]
X-Webhook-Timestamp: [fecha-rfc3339]
X-Webhook-ID: [id-del-webhook]

Ejemplo de formato de Datos en consumo de energía:
<img width="531" height="507" alt="image" src="https://github.com/user-attachments/assets/45da55f2-b83a-428b-9ee1-c5c820126a0e" />



### Guía de Configuración de Webhooks de Facturas - BIA Energy

🎯 ¿Qué es un Webhook de Facturas?
Un webhook de facturas es un "mensajero automático" que te notifica inmediatamente cuando:
📄 Una nueva factura está disponible para descargar
💳 Una factura ha sido pagada exitosamente

Piénsalo así: Es como tener un asistente que te avisa instantáneamente cada vez que hay una nueva factura o cuando se confirma un pago, sin que tengas que revisar constantemente tu cuenta.

🔧 Configuración Paso a Paso
1. Información Básica del Webhook
Nombre del Webhook:
Dale un nombre descriptivo, por ejemplo: "Notificaciones Facturas - Oficina Principal"
Este nombre te ayudará a identificar el webhook en el futuro

URL de Destino:
Esta es la dirección web donde quieres recibir las notificaciones
Ejemplo: https://tu-sistema.com/recibir-facturas
Importante: Esta URL debe estar funcionando y lista para recibir datos

Clave Secreta:
Es como una "contraseña" que garantiza que las notificaciones vienen realmente de BIA Energy
Debe ser una clave fuerte y única
Ejemplo: mi-clave-secreta-facturas-2024

2. Tipo de Datos: Facturas
Selecciona "Facturas" para recibir notificaciones sobre:
📄 Nuevas facturas disponibles
💳 Confirmaciones de pago
📊 Estados de facturas actualizados

3. Cuándo Recibir Notificaciones
Opción 1: "Las facturas estén disponibles"
✅ Recomendado para la mayoría de casos
Recibes notificación inmediatamente cuando hay una nueva factura
Te permite procesar la factura antes del vencimiento
Ideal para sistemas de contabilidad automatizados

Opción 2: "Se paguen las facturas"
Útil para confirmar que los pagos se procesaron correctamente
Ideal para sistemas de seguimiento de pagos
Te ayuda a mantener un registro actualizado de estados

¿Cuál elegir?
Para gestión de facturas: Elige "disponibles"
Para seguimiento de pagos: Elige "pagadas"
Para ambos: Configura dos webhooks separados


📊 ¿Qué Información Recibirás?
Cuando una Factura está Disponible:

<img width="525" height="242" alt="image" src="https://github.com/user-attachments/assets/9bd42ba9-ae31-45df-bea4-f47c7464b091" />


Incluye:
📄 ID único de la factura
🏢 Contrato asociado
📅 Período facturado
💰 Monto total
📋 Estado actual
🔗 Enlace para descargar el XML

Cuando una Factura es Pagada:

<img width="523" height="244" alt="image" src="https://github.com/user-attachments/assets/512a359e-d41b-4911-b874-e1c877ecad2d" />


🛡️ Seguridad y Verificación
¿Cómo sabemos que las notificaciones son auténticas?
Firma Digital: Cada notificación incluye una "firma" única
Timestamp: Cada mensaje tiene fecha y hora exacta
Clave Secreta: Solo quien tenga tu clave puede verificar la autenticidad
ID de Webhook: Cada notificación incluye el ID de tu webhook
Es como recibir un paquete con:
Sello de BIA Energy (firma digital)
Fecha de envío (timestamp)
Código de verificación (clave secreta)
Número de seguimiento (webhook ID)
🔧 Configuración Técnica para Desarrolladores
Si tienes un desarrollador, comparte esta información:
Headers Requeridos:

X-Webhook-Signature: [firma-hmac-sha256]
X-Webhook-Timestamp: [fecha-rfc3339]
X-Webhook-ID: [id-del-webhook]
X-Idempotency-Key: [clave-para-evitar-duplicados]

Estructura de Datos:

Para Factura Disponible:

<img width="525" height="242" alt="image" src="https://github.com/user-attachments/assets/9bd42ba9-ae31-45df-bea4-f47c7464b091" />


Para Factura Pagada:

<img width="523" height="244" alt="image" src="https://github.com/user-attachments/assets/512a359e-d41b-4911-b874-e1c877ecad2d" />


📞 Casos de Uso Comunes
1. Sistema de Contabilidad Automatizado
Recibe facturas automáticamente
Procesa y registra en tu sistema contable
Genera reportes automáticos
2. Seguimiento de Pagos
Recibe confirmaciones de pago
Actualiza estados en tu sistema
Genera reportes de flujo de caja
3. Notificaciones a Equipos
Envía alertas a contabilidad
Notifica a administración
Integra con sistemas de gestión


## 📚 Documentación
- [Guía de Configuración de Webhooks](https://github.com/user-attachments/files/23220951/documentacion-webhook.4.pdf)


## 🚀 Inicio Rápido
```bash
git clone https://github.com/biaenergy/webhook-receiver/webhook_receiver.git
cd webhook_receiver
go run main.go
```