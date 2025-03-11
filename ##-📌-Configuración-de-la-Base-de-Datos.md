## 📌 Configuración de la Base de Datos  

Task Manager utiliza **MariaDB** como base de datos relacional para almacenar las tareas. A continuación, se detallan los pasos para configurarla correctamente.  

---

## 🔹 1. Instalación de MariaDB  

Si aún no tienes **MariaDB** instalado, puedes hacerlo con los siguientes comandos:  

### 🔹 Linux (Ubuntu/Debian)  
```bash
sudo apt update
sudo apt install mariadb-server
sudo systemctl start mariadb
sudo systemctl enable mariadb
