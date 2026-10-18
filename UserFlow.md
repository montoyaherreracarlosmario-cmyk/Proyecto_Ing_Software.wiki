```mermaid
flowchart TD
    A[Login con Google] --> B{Correo nuevo?}
    B -->|Sí| C[Completar perfil: cédula, teléfono]
    B -->|No| D[Catálogo de inmuebles]
    C --> D
    D --> E[Aplicar filtros: tipo, precio, ubicación, área, etc.]
    E --> F[Ver detalle del inmueble]
    F --> G[Iniciar proceso de compra]
    G --> H[Revisión del contrato]
    H --> I{Leyó / marcó checkbox?}
    I -->|No| H
    I -->|Sí| J[Seleccionar método de firma]
    J --> K[Escribir firma]
    J --> L[Dibujar firma]
    J --> M[Subir foto de firma]
    K --> N[Vista previa de la firma]
    L --> N
    M --> N
    N --> O{Confirmar firma?}
    O -->|No| J
    O -->|Sí| P[Verificación OTP]
    P --> Q{Código válido?}
    Q -->|No| P
    Q -->|Sí| R[Firma registrada]
    R --> S[Dashboard: estado del contrato]
```