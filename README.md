# Синхронизация каталога запчастей

Этот сервис забирает каталог запчастей из другой системы и сохраняет его в PostgreSQL. Содержимое базы можно выгрузить в CSV.

## Как данные попадают в базу

1. [CmsToDbRoute](src/main/java/com/ilia/routes/CmsToDbRoute.java) по таймеру запрашивает каталог через HTTP. Он читает ответ в JSON и переходит к следующей странице.
2. [SpareSyncService](src/main/java/com/ilia/services/SpareSyncService.java) ищет запчасть в базе по коду. Если запись уже есть, он обновляет её. Если нет, добавляет через Spring Data JPA.
3. [DbToCsvRoute](src/main/java/com/ilia/routes/DbToCsvRoute.java) срабатывает один раз по отдельному таймеру и записывает данные из базы в `output/spares_report.csv`. Поля в файле разделены точкой с запятой.

## Стек и запуск

Сервис использует Java 25, Maven, Spring Boot 3.5.7, Apache Camel 4.4.0, Spring Data JPA и PostgreSQL. Версии и зависимости заданы в [pom.xml](pom.xml).

Для запуска нужны JDK 25, Maven, доступная база PostgreSQL и доступ к HTTP-источнику, указанному в маршруте импорта. Перед запуском задайте параметры подключения через `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` и `SPRING_DATASOURCE_PASSWORD` в окружении процесса.

```sh
mvn spring-boot:run
```
