# 📂 EnumRsync

Herramienta en Bash para la enumeración de módulos y fuerza bruta en servicios **[Rsync](https://hacktricks.wiki/es/network-services-pentesting/873-pentesting-rsync.html)** mediante diccionarios.

## ✨ ¿Cómo funciona?

El script evalúa un archivo de diccionario y consulta cada término contra el servicio objetivo:

- **Listado remoto:** Ejecuta `rsync --list-only` con un límite de tiempo de 8 segundos por intento.
- **Filtrado:** Omite mensajes típicos de error (`@ERROR`, `Unknown module`, `connection refused`, `timed out`).
- **Resultados:** Imprime en pantalla aquellos módulos válidos junto con su contenido.

## 🚀 Instalación y Uso

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/peseta05/EnumRsync.git
   cd EnumRsync
   ```
2. **Dar permisos de ejecución:**
   ```bash
   chmod +x EnumRsync
   ```
3. **Ejecutar:**
   ```bash
   ./EnumRsync 192.168.1.32 873 /usr/share/seclists/Discovery/Web-Content/common.txt
   ```

Si quieres usar **EnumRsync** desde cualquier parte de tu terminal, sigue estos pasos:

1. **Mueve el archivo a /usr/local/bin con el nombre final**
   ```bash
   cp EnumRsync /usr/local/bin/EnumRsync
   ```

2. **Asegúrate de que tenga permisos de ejecución**
   ```bash
   chmod +x /usr/local/bin/EnumRsync
   ```

3. **¡Listo! Ahora solo escribe el comando**
   ```bash
   EnumRsync 192.168.1.32 873 /usr/share/seclists/Discovery/Web-Content/common.txt
   ```

## 🛠 Requisitos

- Bash, `rsync`, `timeout`, `grep` y un diccionario de palabras (como [SecLists](https://github.com/danielmiessler/SecLists)).

*Desarrollado con fines educativos y de auditoría de seguridad.*
