---
title: Política de privacidad de Mi Alarma
lang: es
---

# Política de privacidad de Alarm Clock: Wake Up Game

*Esta es una traducción. Si difiere de la [versión en inglés](../privacy), prevalece la versión en inglés.*

Fecha de entrada en vigor: 2026-12-14

Esta política explica cómo Alarm Clock: Wake Up Game (que aparece como «Mi Alarma» en su pantalla de inicio, la «App»), desarrollada por Stanislau Malchanau («nosotros»), trata su información. En pocas palabras: **no recopilamos, vendemos ni compartimos sus datos personales. Sus alarmas, sus mañanas y las fotos de sus misiones se quedan en su iPhone (y en su propio iCloud, si lo usa). No tenemos ningún servidor para la App. Las fotos de las misiones nunca se guardan ni se envían a ninguna parte; en su iPhone solo quedan una pequeña huella y una miniatura.**

## 1. Datos que guarda la App

La App guarda en su dispositivo: sus alarmas (hora, días, nombre, misión y su dificultad, ajustes del control de despertar, de la repetición y de las alarmas de refuerzo), sus mañanas (cuándo sonó una alarma, cuándo se completó su misión, cuántos timbres hicieron falta, si se superó el control de despertar y el resultado de la mañana), sus siestas con auriculares (inicio, hora de despertar, sonido y cómo terminaron), las referencias de misión que configure (vea la sección 4), las respuestas que eligió en la historia del primer inicio (qué le impide despertar, la hora, la misión) y sus ajustes (hora de dormir, música, sonidos, vibración).

## 2. Alarmas (AlarmKit)

Las alarmas suenan mediante AlarmKit de Apple, el propio servicio de alarmas del sistema, así que suenan aunque la App esté cerrada, en silencio y en modo Concentración. La App le da a iOS solo lo que una alarma necesita: su hora, sus días, su título y su sonido. AlarmKit las guarda en su iPhone según la Política de privacidad de Apple (https://www.apple.com/legal/privacy/). Puede permitirlo o detenerlo en cualquier momento en Ajustes de iOS > Mi Alarma.

## 3. Movimiento

Las misiones Pasos, Agitar y Press militar leen los sensores de movimiento de su iPhone (Movimiento y forma física, si lo permite para los pasos) solo mientras una misión está en curso, para contarla. Los pasos y el movimiento no se guardan y nunca salen de su dispositivo. La App no lee Apple Salud.

## 4. Cámara: misiones de foto y código de barras

Si elige la misión de foto, de código de barras o de luz, la App usa la cámara mientras la configura y mientras la misión está en curso. Cuando toma una foto de referencia (por ejemplo, de su lavabo o de su cafetera), la App guarda solo una huella numérica de la imagen, creada en su iPhone por el framework Vision de Apple, y una pequeña miniatura para que la reconozca; la foto en sí no se guarda. Una misión de código de barras guarda el texto del código. Durante una misión, las imágenes de la cámara se comparan en su iPhone y se descartan al instante. Nada de la cámara se envía nunca a nosotros, a las estadísticas, a iCloud ni a nadie más. La App no lee su fototeca.

## 5. Siesta con auriculares

En «Siesta con auriculares», la App reproduce un sonido para dormir y el sonido para despertar en sus auriculares mientras funciona en segundo plano, y solo vigila si los auriculares están conectados, para no sonar nunca por el altavoz. Por si los auriculares ya no están, unos minutos después espera una alarma de refuerzo de AlarmKit. La App no graba sonido ni usa el micrófono.

## 6. iCloud

Si ha iniciado sesión en iCloud, la App puede sincronizar sus alarmas, mañanas, siestas con auriculares y ajustes mediante CloudKit de Apple, en la base de datos privada de su propia cuenta de iCloud, para que estén en sus otros dispositivos y en un teléfono nuevo. Cada registro lleva un identificador aleatorio del iPhone en el que se creó (la App lo crea y lo guarda solo en ese iPhone), para que una alarma suene solo en el iPhone donde se puso y una mañana cuente una sola vez. Las referencias de misión (sección 4) nunca se sincronizan. No podemos ver ni leer sus datos de iCloud. Cuando algo cambia, el servicio de notificaciones push de Apple puede activar la App para que recoja el cambio; esa notificación no lleva ninguno de sus datos.

## 7. Notificaciones, widgets y Actividades en Vivo

Las notificaciones, los widgets y las Actividades en Vivo (por ejemplo, una cuenta atrás hasta el próximo timbre o la misión que espera) se crean en su iPhone a partir de los datos de la App. No se envía nada a ningún servidor para ellos.

## 8. Compras

Apple vende y procesa las suscripciones a través del App Store. No recibimos sus datos de pago. Apple indica a la App si su suscripción está activa, qué plan eligió y con qué precio, si la renovación está activada y si hay una oferta disponible para su cuenta de Apple; la sección 9 explica qué parte de ello va a nuestras estadísticas de uso.

## 9. Estadísticas de uso e informes de fallos

Para saber qué funciones ayudan y dónde estorba la App, esta envía señales de uso anónimas a TelemetryDeck, un servicio de estadísticas de TelemetryDeck GmbH (Augsburgo, Alemania) con servidores en la UE. Su código es el único código de la App que no procede de Apple ni de nosotros. Una señal nombra una acción en la App: por ejemplo, que se completó un paso del primer inicio y cuál de sus respuestas de opción se eligió (qué impide despertar, el tipo y la dificultad de la misión, si la alarma de prueba sonó o se rechazó), que se puso una alarma (el tipo de su misión y si el control de despertar está activado), que se completó una misión, que se abrió una hoja o una pista, que se mostró la pantalla de suscripción o una oferta, se eligió un plan, o que una suscripción se inició, se renovó, se restauró, terminó o se reembolsó, que la App pidió una valoración, o, como un breve código de error, que algo no funcionó, por ejemplo que el App Store no respondió. Llega con una marca de tiempo redondeada a la hora y datos técnicos generales: las versiones de la App y de iOS, el modelo del dispositivo, el idioma, la región y la zona horaria, y ajustes de pantalla y accesibilidad como el modo oscuro o el tamaño del texto. Cuando una suscripción empieza o se renueva, su señal también lleva el plan, su precio convertido a dólares estadounidenses, la moneda y el país de su App Store.

Una señal nunca contiene las horas de sus alarmas, sus nombres, sus horas de despertar, nada de la cámara ni de los sensores de movimiento, ni su nombre, su correo electrónico, su cuenta de Apple o su ubicación. Su instalación se identifica solo con un identificador aleatorio que la App sala y convierte en hash antes de enviarlo, de modo que las señales no pueden vincularse con usted ni seguirse entre apps. TelemetryDeck no guarda direcciones IP ni usa cookies. Solo miramos estas señales como estadísticas para mejorar la App; no las vendemos, no las compartimos con anunciantes ni las usamos para seguirle. La App no contiene código publicitario ni de rastreo y no le sigue en otras apps ni sitios web.

Por otra parte, si decide compartir análisis con los desarrolladores de apps en Ajustes de iOS > Privacidad y seguridad > Análisis y mejoras, Apple puede facilitarnos estadísticas de uso e informes de fallos agregados y anónimos. No le identifican.

## 10. Game Center

Si ha iniciado sesión en Game Center, los logros por mañanas levantadas, buenas semanas y siestas con auriculares se comunican a Game Center de Apple con su cuenta de Game Center y se tratan según la Política de privacidad de Apple. Un logro solo dice que se alcanzó una meta; no se envía ninguna hora de despertar, y no hay tablas de clasificación. No recibimos su identidad de Game Center.

## 11. Lo que la App no hace

La App no registra ni diagnostica su sueño, y no lee su ubicación, sus contactos, su fototeca, su micrófono ni Apple Salud. No tiene cuenta, inicio de sesión, anuncios, chat ni muro público.

## 12. Menores

La App no está dirigida a niños menores de 13 años y no recopila a sabiendas información personal de nadie, incluidos los niños menores de 13 años (o la edad equivalente en su país). Todo lo que una persona introduce se queda en su dispositivo y en su propio iCloud.

## 13. Conservación y eliminación de datos

Los datos se quedan mientras usted los conserve. Puede borrar una alarma o una referencia de misión en la App en cualquier momento. Puede borrar todo lo que guarda la App eliminando la App, y sus datos de iCloud en Ajustes de iOS > [su nombre] > iCloud > Gestionar almacenamiento de la cuenta > Mi Alarma. Como no tenemos ninguna copia, no hay nada más que borrar por nuestra parte. Las señales de uso son anónimas y no pueden asociarse a usted, así que no existe ningún registro personal de ellas que consultar o borrar.

## 14. Sus derechos

Según dónde viva (por ejemplo, en virtud del RGPD en la UE, el UK GDPR, la CCPA/CPRA en California, la APPI en Japón, la PIPA en Corea o la LGPD en Brasil), puede tener derecho a acceder a sus datos personales, corregirlos, eliminarlos y transferirlos, así como a oponerse a su tratamiento o limitarlo. Como no tenemos sus datos, puede ejercer estos derechos directamente en su dispositivo y en iCloud, como se describe arriba. También puede escribirnos con cualquier solicitud o pregunta, y puede presentar una reclamación ante su autoridad local de protección de datos.

No vendemos ni compartimos información personal según la definición de la CCPA/CPRA.

## 15. Cambios

Si esta política cambia, actualizaremos la fecha de arriba y, en caso de cambios importantes, se lo indicaremos en la App.

## 16. Contacto

Stanislau Malchanau, Bielorrusia
Correo electrónico: 7tam.official@gmail.com
