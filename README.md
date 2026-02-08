# Bot de Telegram con Spring Boot 🤖

Proyecto de un bot de Telegram desarrollado con Spring Boot como parte de la materia
**Desarrollo de Aplicaciones Distribuidas**.

## 🚀 Funcionalidad
- Responde automáticamente a mensajes del usuario
- Muestra un mensaje de bienvenida
- Conexión con la API de Telegram

## 🛠 Tecnologías utilizadas
- Java 11
- Spring Boot
- Maven
- Telegram Bots API

## ⚙️ Configuración
Para ejecutar el proyecto es necesario configurar las credenciales del bot
en el archivo:

`src/main/resources/application.properties`

Ejemplo:
```properties
telegram.bot.token=TU_TOKEN_AQUI
telegram.bot.username=TU_USUARIO_BOT
