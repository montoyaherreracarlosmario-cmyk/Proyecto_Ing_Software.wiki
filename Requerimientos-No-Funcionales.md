# 3. Requerimientos No Funcionales

Se listan clasificados por atributo de calidad y ordenados de mayor a menor prioridad dentro de cada bloque.

| Requerimiento no funcional | Atributo de calidad | Prioridad |
|---|---|---|
| El inicio de sesión debe realizarse mediante Google OAuth 2.0, sin almacenar contraseñas propias de la plataforma. | Seguridad | Alta |
| El sistema debe exigir un segundo factor de verificación (OTP por SMS o correo) inmediatamente antes de registrar cualquier firma, ya que el login con Google confirma el acceso al correo pero no la identidad real de la persona. | Seguridad | Alta |
| El rol Administrativo debe ser asignado únicamente por otro administrador ya existente, nunca autoseleccionado por el usuario. | Seguridad | Alta |
| Las imágenes de firma y los documentos deben viajar y almacenarse cifrados. | Seguridad | Alta |
| Cada firma debe quedar asociada de forma única e inalterable a su contrato (hash + IP + fecha/hora). | Seguridad | Alta |
| El PDF final no debe poder editarse una vez generado. | Seguridad / Integridad | Alta |
| El sistema debe cumplir con la Ley 1581 de 2012 (habeas data) en el manejo de datos personales. | Cumplimiento legal | Alta |
| El sistema debe soportar que las partes firmen en momentos distintos, sin estar conectadas simultáneamente. | Disponibilidad | Alta |
| El canvas de firma manual debe responder sin lag perceptible tanto en touch como con mouse/touchpad. | Usabilidad / Rendimiento | Alta |
| El PDF debe generarse automáticamente en el servidor en un tiempo razonable tras la última firma (objetivo referencial: menos de 10 segundos). | Rendimiento | Media |
| La fuente cursiva usada en la firma por teclado debe quedar embebida en el PDF para verse igual en cualquier dispositivo. | Compatibilidad / Portabilidad | Media |
| El sistema debe validar el tipo de archivo (jpg/png) y un tamaño máximo en la firma por foto. | Seguridad / Usabilidad | Media |
| El módulo debe soportar distintos tipos de inmueble mediante plantillas de cláusulas, sin requerir cambios estructurales. | Mantenibilidad / Escalabilidad | Media |
| Debe registrarse un log de cada paso del proceso (apertura, lectura, firma, generación de PDF, rechazo). | Trazabilidad / Auditabilidad | Media |
| La interfaz de firma debe ser utilizable por personas sin conocimientos técnicos, en español y en máximo 3 pasos visibles. | Usabilidad | Media |
| El sistema debe permitir escalar a un mayor número de contratos simultáneos sin degradar el tiempo de respuesta. | Escalabilidad | Baja |