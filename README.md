# JZ HR Pro

Prototipo local de recursos humanos, Java 17. Incluye siete módulos de registros, panel con barras, acceso de administrador, exportación CSV compatible con Excel, respaldo ZIP y logo. No incluye PDF, cuentas de empleados, notificaciones ni cálculo automático de nómina. No es apto para datos reales ni para publicar en internet sin desarrollo y revisión adicionales.

## Abrir en iMac
Instala JDK 17. Abre esta carpeta en VS Code y en Terminal ejecuta:

```sh
javac -encoding UTF-8 *.java
java Main
```

Abre http://localhost:8080. Usuario de demostración: `admin`. Contraseña de demostración: `JZDemo2026`.

Los registros se guardan en `data/` y las copias en `backups/`. Para detener: Ctrl+C. Ejecuta los comandos desde la carpeta del proyecto. Si el puerto está ocupado, detén la instancia anterior.

La cuenta es fija y solo para demostración. Antes de uso comercial se requieren gestión de cuentas y permisos, protección de datos, validación, pruebas, controles de acceso y revisión legal. Los módulos guardan registros nuevos; no incluyen edición ni eliminación. Nómina es un registro manual. Los documentos guardan referencias, no archivos adjuntos.

Si el puerto 8080 está ocupado, ejecuta `java Main 8024` y abre http://localhost:8024.
