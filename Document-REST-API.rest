openapi: 3.0.0
info:
  title: Teamwork API
  version: 1.0.0
paths:
  /recommend:
    get:
      summary: Получить рекомендации
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                type: array
                items:
                  type: string
  /rules:
    post:
      summary: Установить правила
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                rules:
                  type: array
                  items:
                    type: string
      responses:
        '200':
          description: Успешный ответ