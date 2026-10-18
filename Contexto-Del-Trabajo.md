# 1. Contexto del Trabajo

## 1.1 Problemática

El proceso de compraventa de inmuebles en Colombia sigue dependiendo, en buena parte, de trámites presenciales y en papel: imprimir el contrato, firmarlo a mano, escanearlo o llevarlo físicamente a una notaría o inmobiliaria, y repetir ese proceso con cada una de las partes involucradas. Esto genera demoras, dificulta el seguimiento del estado real del acuerdo ya firmó el vendedor?, falta el comprador?, y deja evidencia dispersa y fácil de perder o alterar.

El contrato en sí nunca necesita imprimirse: se revisa y se firma completo dentro del navegador. Lo único que puede involucrar papel, de forma opcional, es la firma de la propia persona cuando elige subir la foto de una firma que ya tenía hecha de antes; las otras dos modalidades teclado y trazo a mano en el navegador no requieren papel en ningún momento.

A esto se suma que, cuando interviene una inmobiliaria como intermediaria, el cierre del negocio depende de coordinar la disponibilidad de tres partes comprador, vendedor y administrativo/dueño de la inmobiliari en vez de solo dos, lo que multiplica la fricción del proceso manual.

## 1.2 A quién está dirigido

- Compradores y vendedores de inmuebles personas naturales que participan en una negociación dentro de la plataforma.

- Inmobiliarias y agentes independientes que actúan como intermediarios y necesitan validar y cerrar formalmente cada negocio.

- Administrativos o dueños de la inmobiliaria, responsables de dar el visto bueno final antes de que un acuerdo quede legalmente cerrado.

## 1.3 Qué se va a realizar

Se desarrollará un módulo de firmas electrónicas integrado a la plataforma inmobiliaria, que permite a comprador, vendedor y, cuando aplica, al administrativo de la inmobiliaria, firmar el contrato de compraventa directamente desde el navegador, sin necesidad de imprimir el contrato en ningún caso. El acuerdo firmado se plasma en un PDF único, que incluye el contrato completo, las firmas de cada parte y la evidencia técnica (fecha, hora, IP, hash) que respalda su validez legal conforme a la Ley 527 de 1999.

## 1.4 Funcionalidades relevantes

- Inicio de sesión mediante cuenta de Google (OAuth), sin necesidad de crear ni recordar una contraseña propia de la plataforma.

- Tres métodos de firma electrónica: escrita en teclado (convertida a cursiva), dibujada a mano canvas y subida por foto.

- Flujo de aceptación de condiciones antes de permitir firmar.

- Firma secuencial de comprador, vendedor y, al final, del administrativo/dueño de la inmobiliaria, incluyendo la posibilidad de que este último rechace el contrato con observaciones.

- Generación automática del PDF final en el servidor, con bloqueo de edición una vez cerrado.

- Envío automático del PDF por correo a todas las partes al cerrarse el acuerdo.

- Registro de trazabilidad (logs) y cumplimiento de protección de datos personales (Ley 1581 de 2012).

- Soporte para distintos tipos de inmueble (apartamento, casa, lote, local comercial) mediante bloques de cláusulas específicas.

- Catálogo de inmuebles con filtros de búsqueda que se actualizan en tiempo real: tipo de inmueble (apartamento, casa, lote, local comercial), rango de precio, ubicación/ciudad/zona, área en m², número de habitaciones y baños, número de personas que habitan actualmente el inmueble, y estado del inmueble (disponible, en proceso de negociación, vendido).