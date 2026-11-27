# 📂 Rsync-Enum

Herramienta en Bash para la enumeración de módulos y fuerza bruta en servicios **Rsync** mediante diccionarios.

## ✨ ¿Cómo funciona?

El script evalúa un archivo de diccionario y consulta cada término contra el servicio objetivo:

- **Listado remoto:** Ejecuta `rsync --list-only` con un límite de tiempo de 8 segundos por intento.
- **Filtrado:** Omite mensajes típicos de error (`@ERROR`, `Unknown module`, `connection refused`, `timed out`).
- **Resultados:** Imprime en pantalla aquellos módulos válidos junto con su contenido.

## 🚀 Instalación y Uso

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com
   cd TU-REPOSITORIO
   ```
2. **Dar permisos y ejecutar:**
   ```bash
   chmod +x rsync-enum
   ./rsync-enum 192.168.1.32 873 /usr/share/seclists/Discovery/Web-Content/common.txt
   ```

Para usarlo globalmente en el sistema:
```bash
sudo cp rsync-enum /usr/local/bin/rsync-enum
sudo chmod +x /usr/local/bin/rsync-enum
rsync-enum 192.168.1.32 873 /usr/share/seclists/Discovery/Web-Content/common.txt
```

## 🛠 Requisitos

- Bash, `rsync`, `timeout`, `grep` y un diccionario de palabras (como SecLists).

*Desarrollado con fines educativos y de auditoría de seguridad.*
