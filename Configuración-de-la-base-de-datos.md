📌 Configuración de la Base de Datos
Task Manager utiliza MariaDB como base de datos relacional para almacenar las tareas. A continuación, se detallan los pasos para configurarla correctamente.

🔹 1. Instalación de MariaDB
Si aún no tienes MariaDB instalado, puedes hacerlo con los siguientes comandos:

🔹 Linux (Ubuntu/Debian):

bash
Copiar
Editar
sudo apt update
sudo apt install mariadb-server
sudo systemctl start mariadb
sudo systemctl enable mariadb
🔹 Windows:

Descarga el instalador desde MariaDB Oficial.
Sigue las instrucciones del asistente de instalación.
Configura una contraseña para el usuario root.
🔹 Mac (Homebrew):

bash
Copiar
Editar
brew install mariadb
brew services start mariadb
🔹 2. Crear la Base de Datos y el Usuario
Abre MariaDB en la terminal:

bash
Copiar
Editar
mysql -u root -p
Luego, ejecuta estos comandos SQL para crear la base de datos y un usuario específico para la aplicación:

sql
Copiar
Editar
CREATE DATABASE task_manager_db;
CREATE USER 'taskuser'@'localhost' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON task_manager_db.* TO 'taskuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
⚠️ Importante: Cambia 'password123' por una contraseña segura.

🔹 3. Configuración en application.properties
Dentro del proyecto Spring Boot, abre el archivo src/main/resources/application.properties y agrega:

properties
Copiar
Editar
# Configuración de la base de datos
spring.datasource.url=jdbc:mariadb://localhost:3306/task_manager_db
spring.datasource.username=taskuser
spring.datasource.password=password123

# Driver de MariaDB
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver

# Configuración de Hibernate (ORM)
spring.jpa.database-platform=org.hibernate.dialect.MariaDBDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
🔹 4. Verificar la conexión
Ejecuta la aplicación con:

bash
Copiar
Editar
./mvnw spring-boot:run
Si todo está bien, deberías ver en la consola que la conexión a la base de datos fue exitosa.

🎯 Conclusión
Con esta configuración, Task Manager puede conectarse a MariaDB correctamente. Si tienes problemas, revisa los siguientes puntos:
✅ ¿MariaDB está ejecutándose? (systemctl status mariadb en Linux).
✅ ¿El usuario y contraseña son correctos? (SELECT user, host FROM mysql.user;).
✅ ¿El puerto 3306 está abierto? (netstat -tlnp | grep 3306).

🛠 Solución de Problemas Comunes
❌ Error: "Access denied for user 'taskuser'@'localhost'"
🔹 Solución: Verifica que el usuario tiene permisos (SHOW GRANTS FOR 'taskuser'@'localhost';).

❌ Error: "Cannot create PoolableConnectionFactory"
🔹 Solución: Revisa que MariaDB está en ejecución y que los datos en application.properties son correctos.