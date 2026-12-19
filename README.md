# Автосалон

Веб-приложение для управления автосалоном: учёт автомобилей и дилеров, связь
машины с дилером и журналирование всех изменений через RabbitMQ.

## Возможности

- Автомобили и дилеры хранятся в PostgreSQL, редактируются через веб-интерфейс.
- Машину можно закрепить за дилером и отвязать обратно.
- Каждое создание, изменение и удаление отправляет сообщение в очередь RabbitMQ.
- Скрипт `parser.py` загружает начальные данные из `json/cars.json` и
  `json/dilers.json`.

Пятнадцать маршрутов покрывают списки, карточки, создание, редактирование
и удаление для обеих сущностей.

## Требования

- Python 3.10+ и пакеты из `requirements.txt`
- PostgreSQL, запущенный локально
- RabbitMQ, запущенный локально
- Созданная заранее база данных `cars`

## Запуск

```bash
pip install -r requirements.txt
python parser.py     # создаёт таблицы и загружает данные из JSON
python app.py        # поднимает приложение на http://127.0.0.1:5000
```

Настройки подключения лежат в `parser.py` — поправьте имя базы, пользователя
и пароль под своё окружение.

## Тесты

Автоматических тестов нет — задание проверялось вручную по скриншотам ниже.

## Примечания

Приложению нужны файлы `json/cars.json` и `json/dilers.json`. Если таблицы уже
заполнены, `parser.py` завершится ошибкой.

## Скриншоты

### Главная страница
![main](https://github.com/user-attachments/assets/bb921abf-4d7d-4bed-af8c-e57fdd869d2b)

### Список машин
![cars](https://github.com/user-attachments/assets/03069312-0031-48ae-846a-5946ef81c663)

### Список дилеров
![dilers](https://github.com/user-attachments/assets/17853538-c780-4e24-a25a-e9b2032f8b15)

### Добавление машины
![new_car](https://github.com/user-attachments/assets/e8ea415d-7fc8-4121-a5b1-6fdaf595921d)

### Добавление дилера
![diler_add](https://github.com/user-attachments/assets/25e3d931-5661-4baf-a89d-efe8cc347d33)

### Редактирование машины
![car_edit](https://github.com/user-attachments/assets/758af674-f8c2-4074-b845-6ed8efe2f0bd)

### Редактирование дилера
![diler_edit](https://github.com/user-attachments/assets/4fd3f5d8-6250-4228-810a-e37820ff3aa9)

### Закрепление машины за дилером
![add_car](https://github.com/user-attachments/assets/c54a2d22-db07-42b7-acc8-c4a1c20411da)

## RabbitMQ

Сообщения, которые уходят при создании, изменении и удалении:

![CREATE](https://github.com/user-attachments/assets/61098d4f-2d17-4182-beec-0bd77b501df9)
![UPDATE](https://github.com/user-attachments/assets/5e2b4ab2-0bf6-45f9-bccb-16c33967afba)
![DELETE](https://github.com/user-attachments/assets/82a99513-2385-44a8-84ab-5371ec31af29)
