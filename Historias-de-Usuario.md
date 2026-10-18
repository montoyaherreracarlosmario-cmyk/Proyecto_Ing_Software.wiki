# 2. Historias de Usuario

## 2.1 Autenticación

*Como* **usuario (comprador, vendedor o administrativo)***, quiero* **iniciar sesión con mi cuenta de Google***, para* **entrar a la plataforma rápido y de forma segura, sin crear ni recordar otra contraseña***.*

**Criterios de aceptación:**

- El login se realiza mediante Google OAuth 2.0.

- El sistema toma el nombre y el correo verificados por Google para asociarlos al usuario y a sus firmas.

- Si ya existe una cuenta con ese correo, el usuario entra directo a la plataforma (sin registro aparte).

- No se almacena ninguna contraseña propia de la plataforma para este usuario.

*Como* **usuario que inicia sesión por primera vez***, quiero* **completar mis datos de identificación (cédula y datos de contacto)***, para* **poder participar como comprador o vendedor en un contrato***.*

**Criterios de aceptación:**

- El formulario de "completa tu perfil" aparece solo la primera vez que el correo de Google no está registrado.

- Se solicitan únicamente cédula y datos de contacto; el usuario NO elige su rol.

- El rol de comprador o vendedor lo determina el contrato específico al que la persona fue invitada a firmar, no una elección libre en el registro.

- El rol "Administrativo" nunca aparece como opción autoseleccionable en este formulario.

*Como* **dueño o administrador ya existente de la inmobiliaria***, quiero* **ser quien asigna el rol de Administrativo a otro usuario dentro de la plataforma***, para* **evitar que cualquier persona se autoasigne permisos para aprobar o cerrar contratos***.*

**Criterios de aceptación:**

- El rol Administrativo solo puede otorgarse desde un panel interno accesible a quienes ya tienen ese rol (no es un campo editable por el propio usuario).

- Un usuario sin ese rol asignado nunca ve habilitada la opción de revisar/firmar contratos como administrativo.

## 2.2 Firma y flujo de firma

*Como* **comprador o vendedor***, quiero* **escribir mi nombre y que el sistema lo convierta en una firma cursiva***, para* **firmar rápido desde el celular sin dibujar nada***.*

**Criterios de aceptación:**

- El campo permite ingresar el nombre completo o el texto que la persona quiera usar como firma.

- El texto se renderiza en una tipografía cursiva/script (ej. Dancing Script, Great Vibes).

- El usuario puede elegir entre 2 o 3 estilos de letra distintos.

- El resultado se guarda como imagen (PNG/SVG) lista para insertarse en el PDF.

*Como* **comprador o vendedor***, quiero* **dibujar mi firma con el mouse, el dedo o el touchpad***, para* **firmar de forma similar a como lo haría en papel***.*

**Criterios de aceptación:**

- El canvas permite borrar y reintentar cuantas veces sea necesario antes de confirmar.

- El trazo se ve fluido, sin "escalones", gracias a suavizado de línea.

- Funciona correctamente en pantallas táctiles y con mouse/touchpad.

- Al confirmar, la firma se exporta como imagen.

*Como* **comprador o vendedor***, quiero* **subir una foto de mi firma en papel***, para* **usar la firma que ya tengo en vez de crear una nueva***.*

**Criterios de aceptación:**

- El sistema valida que el archivo sea una imagen real (jpg, png) y rechaza otros formatos.

- El sistema recorta o deja transparente el fondo cuando es posible.

- Se muestra una vista previa de cómo quedará la firma antes de confirmar.

- Existe un tamaño máximo de archivo definido para evitar sobrecargar el sistema.

*Como* **usuario que va a firmar (cualquier rol)***, quiero* **ver una vista previa final de mi firma antes de confirmarla***, para* **estar seguro de que quedará como espero antes de que sea definitiva***.*

**Criterios de aceptación:**

- Se muestra el mensaje "así va a quedar tu firma en el contrato".

- Existen dos botones: confirmar y volver a intentar.

- La firma no se registra en el sistema hasta que el usuario confirma.

*Como* **comprador o vendedor***, quiero* **que el sistema me obligue a revisar el contrato antes de poder firmar***, para* **no firmar "a ciegas" un acuerdo que no leí***.*

**Criterios de aceptación:**

- El botón de firmar permanece deshabilitado hasta que la persona hace scroll completo o marca explícitamente que leyó las condiciones.

- El sistema pide una confirmación final ("¿confirmas que quieres firmar este acuerdo?") antes de registrar la firma.

*Como* **comprador, vendedor o administrativo***, quiero* **confirmar mi identidad con un segundo factor justo antes de que mi firma quede registrada***, para* **evitar que alguien más firme el contrato en mi nombre si mi sesión de Google queda expuesta***.*

**Criterios de aceptación:**

- Antes de registrar cualquier firma (escrita, dibujada o por foto), el sistema exige un código de verificación (OTP) enviado por SMS o correo al dato de contacto registrado por el usuario.

- El inicio de sesión con Google confirma el acceso a la cuenta de correo, pero no reemplaza esta verificación adicional al momento de firmar, dado que la cédula y el teléfono son datos autodeclarados por el usuario y no verificados por un tercero.

- Si el código no se ingresa correctamente dentro de un tiempo límite, la firma no se registra y el usuario puede solicitar el reenvío del código.

- El resultado de esta verificación queda incluido en el log de trazabilidad junto con el hash, la IP y la fecha/hora, como parte de la evidencia que respalda la validez legal de la firma conforme a la Ley 527 de 1999.

## 2.3 Rol del administrativo / dueño de la inmobiliaria

*Como* **administrativo o dueño de la inmobiliaria***, quiero* **revisar el contrato después de que comprador y vendedor ya firmaron***, para* **validar que todo esté correcto antes de que el acuerdo quede cerrado legalmente***.*

**Criterios de aceptación:**

- El sistema solo habilita la firma del administrativo cuando comprador y vendedor ya firmaron.

- El administrativo puede usar cualquiera de los 3 métodos de firma disponibles.

- Su firma queda registrada con el mismo respaldo técnico (fecha, hora, IP, hash) que las demás.

*Como* **administrativo o dueño de la inmobiliaria***, quiero* **poder rechazar el contrato con una observación en vez de firmarlo si detecto un error***, para* **evitar cerrar un acuerdo con datos incorrectos o cláusulas faltantes***.*

**Criterios de aceptación:**

- El sistema ofrece una opción de "rechazar / devolver con observaciones" además de "firmar".

- Al rechazar, el contrato cambia a estado "en corrección" y se notifica a comprador y vendedor con el motivo.

- Un contrato rechazado requiere que comprador y vendedor vuelvan a firmar la versión corregida.

## 2.4 PDF y notificaciones

*Como* **comprador o vendedor***, quiero* **recibir el PDF final firmado en mi correo***, para* **tener un respaldo del acuerdo sin tener que entrar a la plataforma***.*

**Criterios de aceptación:**

- El correo se envía automáticamente apenas el administrativo firma y el contrato queda "cerrado".

- El PDF adjunto incluye el contrato completo, las 3 firmas y los datos de validación (hash, IP, fecha/hora).

- Si el envío de correo falla, el sistema reintenta y deja el PDF disponible para descarga desde la plataforma.

*Como* **cualquier parte del contrato***, quiero* **ver en qué estado está el proceso de firma (pendiente, en corrección, completado, cerrado)***, para* **saber si falta que alguien firme o si ya puedo dar el negocio por cerrado***.*

**Criterios de aceptación:**

- El estado del contrato es visible en la plataforma para cada parte involucrada.

- El estado cambia automáticamente según las firmas registradas, sin intervención manual.