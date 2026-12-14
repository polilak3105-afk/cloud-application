- **Дата выполнения:** 2026-12-14
- **Версия проекта:** `1cffbc3`
- **Адрес стенда:** `http://172.21.28.70:8080` (контейнеры `deploy-app-1` и `deploy-db-1` запущены; Nginx/TLS на стенде отсутствует)

| Тест / данные | Ожидаемый результат | Фактический результат | Статус | Доказательство |
| :--- | :--- | :--- | :--- | :--- |
| TC-001 | HTTP 200 и корректное тело `/status` | `HTTP/1.1 200 OK`, тело `{"status":"ok"}` | PASS | Обезличенный ответ `GET /status` |
| TC-002 | Успешная проверка TLS без `-k` | Не выполнен: Nginx/HTTPS и сертификат УЦ на стенде отсутствуют | BLOCKED | Проверка `/mnt/c/Users/Administrator/Downloads/cloudapp-lab-ca.crt` и служб |
| TC-003 | Доступность Swagger UI по `/docs` | HTTP 200, интерфейс OpenAPI доступен | PASS | Проверка кода ответа `GET /docs` (`HTTP_CODE:200`) |
| TC-004 | HTTP 200 и совпадение данных записи `service_id=1` | `HTTP/1.1 500 Internal Server Error` (подтверждено при повторном запросе) | FAIL | Обезличенный ответ `GET /services/1` (`BUG-001`) |
| TC-005 / TD-01 | Корректная запись создана (HTTP 201) | `HTTP/1.1 201 Created`, `{"name":"LR47 Test Service 01","type":"monitoring","status":"running"}` | PASS | Обезличенный ответ `POST /services` (`TD-01`) |
| TC-005 / TD-05 | Граничные значения приняты (HTTP 201) | `HTTP/1.1 201 Created`, `{"name":"A","type":"B","status":"ok"}` | PASS | Обезличенный ответ `POST /services` (`TD-05`) |
| TC-006 | HTTP 404 для несуществующего `service_id=999999` | `HTTP/1.1 500 Internal Server Error` | FAIL | Обезличенный ответ `GET /services/999999` (`BUG-002`) |
| TC-007 / TD-03 | Отказ валидации при отсутствии обязательного поля `status` (HTTP 422) | `HTTP/1.1 422 Unprocessable Entity` (`Field required` по пути `["body","status"]`) | PASS | Обезличенный ответ `POST /services` (`TD-03`) |
| TC-007 / TD-04 | Отказ валидации при недопустимом типе `name` (HTTP 422) | `HTTP/1.1 422 Unprocessable Entity` (`Input should be a valid string` по пути `["body","name"]`) | PASS | Обезличенный ответ `POST /services` (`TD-04`) |
| TC-008 | HTTP 401 для `/auth/me` без заголовка аутентификации | `HTTP/1.1 404 Not Found` (`{"detail":"Not Found"}`) — маршрут `/auth/me` отсутствует в версии `1cffbc3` | BLOCKED | Обезличенный ответ `GET /auth/me` и схема `/openapi.json` |

## Итоговая сводка тестирования
- **Всего тестовых случаев:** 8 (`TC-001`–`TC-008`)
- **PASS:** 4 (`TC-001`, `TC-003`, `TC-005`, `TC-007`)
- **FAIL:** 2 (`TC-004`, `TC-006`)
- **BLOCKED:** 2 (`TC-002`, `TC-008`)
- **NOT RUN:** 0
- **Доля успешно пройденных среди завершённых (`PASS / (PASS + FAIL) × 100 %`):** `4 / (4 + 2) × 100 % = 66.67 %`
