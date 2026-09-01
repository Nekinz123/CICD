# Seguridad de CI/CD y Azure

- No versionar `.env`, contrasenas, tokens, certificados ni cadenas de
  conexion.
- Usar secretos de GitHub Actions y configuracion segura de Azure.
- Otorgar permisos minimos a las identidades de CI/CD.
- Mantener HTTPS en staging y produccion.
- No imprimir variables sensibles en logs.
- Separar credenciales y bases de datos por entorno.
- Revisar dependencias y vulnerabilidades en CI.
- No permitir que un pull request despliegue directamente a produccion sin la
  aprobacion definida para `main`.
