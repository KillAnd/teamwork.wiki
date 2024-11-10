## Требования для развертывания:

### Необходимые сервисы:
* Java 11
* PostgreSQL
* Telegram Bot API

### Команды для сборки JAR-архива:
./mvnw clean package

### Команды для запуска приложения:
java -jar target/teamwork-0.0.1-SNAPSHOT.jar

### Элементы конфигурации Spring Boot в виде переменных среды:
* SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/teamwork
* SPRING_DATASOURCE_USERNAME=user
* SPRING_DATASOURCE_PASSWORD=password
* TELEGRAM_BOT_TOKEN=your-telegram-bot-token

