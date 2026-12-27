# Prisma Walkie — concepto y requisitos
26 de diciembre de 2026. Proyecto independiente. El propietario desea un walkie-talkie sencillo para conectarse con otros usuarios mediante Wi-Fi o datos móviles y hablar manteniendo pulsado un botón grande. Al soltarlo, el micrófono se silencia automáticamente. Además, desea un botón pequeño que permita dejar el micrófono abierto o volver a cerrarlo. Nombre establecido: Prisma Walkie.

## Flujo de uso propuesto
1. Abrir aplicación y elegir nombre/perfil de usuario; crear o unirse a un canal privado mediante invitación (código o QR, a revisar); no exigir datos personales innecesarios.
2. Mostrar canal, participantes en línea y conexión (Wi-Fi, datos o sin conexión). Entrar con micrófono silenciado.
3. Mantener pulsado botón principal para hablar; mostrar estado inequívoco de emisión, hablante y recepción.
4. Soltar, cancelar gesto, perder foco, permiso o red: detener transmisión. Nunca reactivar el micrófono automáticamente al reconectar.
5. Botón independiente para abrir/cerrar micrófono voluntariamente. Si está abierto, mostrar indicador destacado y ofrecer silenciamiento inmediato. Cerrar o cambiar canal devuelve el estado a silencio. Definir convivencia entre transmisión continua y PTT sin bloqueo de otros participantes; resolver modalidad de audio, prioridad y conflictos antes de ejecutar.
6. Salir o revocar dispositivo/invitación. No admitir oyentes desconocidos. No guardar ni grabar conversaciones por defecto.

## Apariencia y experiencia
Estética estándar Prisma D (vidrio sofisticado simulado, fondo pizarra #131923, superficie #202A39, texto #EAF0F9/#B5C0D2, borde #48576D, botón principal hielo-lavanda #9CD8F1→#BBB5F4, estado claro de micrófono activo), logo original Prisma adaptado y símbolo de voz propio, sin fondo espacial ni efectos costosos. Botón grande central accesible con una mano, acción de micrófono continuo más pequeña, estado conectado visible, nombre del hablante, lista de participantes y ajustes mínimos. Video, mensajería, mapas y funciones no esenciales quedan fuera de la primera versión. Definir contraste, lector de pantalla y tamaño táctil; iconografía y nombre originales.

## Conectividad y protección
- Wi-Fi con Internet y datos móviles, incluyendo redes distintas. No confundir con Wi-Fi local sin Internet, radio VHF/UHF o Bluetooth. Investigar compatibilidad de canales privados de voz, señalización, transporte y retransmisión necesaria entre redes; soluciones gratuitas con términos sostenibles, sin asumir servidor ilimitado ni compra de servicios.
- Priorizar baja latencia, cifrado en tránsito, identidad y autenticación adecuadas al riesgo, invitación con expiración/revocación y separación de usuarios/canales. Sin emisión automática, sin grabaciones ni permisos superfluos. Probar fallo de conexión, pérdida de presión táctil, cambio de canal, llamadas e interrupciones. Diferenciar enlace directo y tráfico fuera de LAN.
- Comportamiento con la pantalla apagada y recepción en segundo plano requiere estudiar permisos, servicio y notificación visible conforme a Android. No prometer disponibilidad si el sistema detiene la aplicación ni mantener micrófono abierto de forma oculta.

## Aceptación inicial propuesta
Dos dispositivos Android (teléfono y tablet), un canal privado, conexión Wi-Fi común y luego redes diferentes (Wi-Fi/datos móviles), envío y recepción real, mute al soltar, micrófono abierto explícito, estado del hablante, desconexión y reconexión silenciada, revocación, interrupciones/llamadas, latencia y consumo medidos. Criterios y límites se fijarán con investigación y pruebas; no declarar funcionamiento basándose en simulación.

## Estado y alcance
Nombre, diseño sencillo, Wi-Fi/datos móviles y dos controles de voz son decisiones de concepto; tecnología, modalidad de permisos, icono final, alojamiento, límites de usuarios y funcionamiento sin Internet quedan por investigar y revisar. Sin implementación, instalaciones, servicios, gastos, publicación de APK ni pruebas físicas. Prioridad Android; valorar otras plataformas después.