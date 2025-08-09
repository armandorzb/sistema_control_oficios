# Control de Oficios — Ready 0.1.7

Conectado a MySQL en 127.0.0.1:3306 (schema control_oficios) con allowPublicKeyRetrieval.
- JNDI `jdbc/controlOficiosDS` si existe.
- Fallback por URL con driver cargado y credenciales.

Build:
```
mvn -U clean package
```
WAR: `target/control-oficios.war` → copiar a `TOMCAT_HOME/webapps/`.

Acceso:
- /control-oficios
- admin / admin123
