Практическая работа 3

## Доработать фронтенд
Фронтенд работы сделан на React

На данном фото вид изначальной страницы проекта:
![photo_2025-12-05_14-15-49](https://github.com/user-attachments/assets/01221ba1-972e-4863-9e92-b02d82cd967f)

Рисунок 1. Изначальная страница проекта





1. Убрать все лишние модули, мешающие работе;

Изначально в проекте были лишние блоки в виде CMS, которые не имели функционал, поэтому они были убраны.

2. Добавить анимацию;

Добавлена анимация блика, который движется по карточке

<img width="936" height="154" alt="image" src="https://github.com/user-attachments/assets/8f7c4b7a-f3b2-4da6-94e5-ac0838453792" />

Рисунок 2. Карточка до старта анимации.

<img width="938" height="175" alt="image" src="https://github.com/user-attachments/assets/ecc58ea1-9dbc-477e-9b8f-59c2e8946f3b" />

Рисунок 3. Анимация на карточке.

3. Разделили логику на контексты - каждой бизнес-функции должна быть отдельная
страница;
На фото показано разделение бизнес-функций на отдельные страницы, переключение осуществляется вверху страницы
<img width="479" height="100" alt="image" src="https://github.com/user-attachments/assets/a3fde86f-e98a-4f22-94ce-b41b055015d7" />

Рисунок 4. Вкладки страниц.

4. Добавить CSS-визуализацию;

Все страницы 

Dashboard:

<img width="946" height="810" alt="image" src="https://github.com/user-attachments/assets/60eecb83-b9ff-4fa6-bf5d-1f8b51a547bc" />

Рисунок 5. Dashboard

ISS

<img width="938" height="702" alt="image" src="https://github.com/user-attachments/assets/88ddba67-cc44-4be0-a8dd-b8127bbf41e1" />

Рисунок 6. ISS

ДОПОЛНЕНИЕ!!!

API для ISS были взяты с сайта http://api.open-notify.org/ 

(Указаны широта и долгота)

<img width="903" height="218" alt="image" src="https://github.com/user-attachments/assets/4a468e51-84ac-415f-b693-56bf42f86a04" />

Рисунок 7. Данные api для ISS

JWST

<img width="930" height="508" alt="image" src="https://github.com/user-attachments/assets/dcb545fc-cb9c-43ac-af1d-d4caadb05576" />

Рисунок 8. JWST

OSDR

<img width="899" height="582" alt="image" src="https://github.com/user-attachments/assets/ad67d5a7-b4e4-4bfd-845b-72e9c53860fd" />

Рисунок 9. OSDR

Астрономические события

<img width="1604" height="636" alt="image" src="https://github.com/user-attachments/assets/cd82b4f1-727b-4e28-8f8b-d783b8e40245" />

Рисунок 10. Астрономические события


5. Добавить гибкие дашборды с фильтрацией данных:

На фото показан фильтр с выбором количества карточек.

<img width="903" height="495" alt="image" src="https://github.com/user-attachments/assets/e911e3cc-cc92-41c2-9c93-2c7d0fab70fd" />

Рисунок 11. Фильтр

6. Добавить поиск по ключевым словам;

На фото показан поиск по ключевым словам
<img width="884" height="656" alt="image" src="https://github.com/user-attachments/assets/1fd19245-5af2-4c7b-b823-3daace1c6094" />

Рисунок 12. Поиск


***

## 2. Доработать Pascal-Legacy:

Была произведена переработка генерации csv файлов на языке python.

Переписана генерация CSV файла в следующий вид:

> 1. Время и даты timestamp;
> 2. Логические блоки: ИСТИНА и ЛОЖЬ;
> 3. Числа - числовой формат;
> 4. Строки - текст;

```python
from datetime import datetime

def to_ts(iso: str) -> int:
    return int(datetime.fromisoformat(iso.replace("Z", "+00:00")).timestamp())

def bool_ru(v: bool) -> str:
    return "ИСТИНА" if v else "ЛОЖЬ"

def normalize_event(e: dict):
    return {
        "event_id": e["id"],
        "event_type": e["type"],
        "start_ts": to_ts(e["start"]),
        "end_ts": to_ts(e["end"]) if e.get("end") else "",
        "visible": bool_ru(e["visible"]),
        "magnitude": e.get("magnitude", "")
    }
```

2. Визуализация CSV в виде полноценной таблицы;
3. Реализация алгоритма в формат *.xlsx с подстановкой значений (дата и время);

<img width="824" height="715" alt="image" src="https://github.com/user-attachments/assets/00d67986-8d28-4cfa-88dc-482cab90ede4" />

Рисунок 13. Визуализация csv файла формата .xlsx

***

## 3. Доработка бэкенд-части в Docker:
Бэкенд часть была написана на TypeScript
1. Добавить Rate-Limit;

```
import rateLimit from "express-rate-limit";

export const globalRateLimit = rateLimit({
  windowMs: 60 * 1000, // 1 минута
  max: 300,            // 300 запросов в минуту на каждого клиента
  standardHeaders: true,
  legacyHeaders: false
});
```
2. Добавить в распределенный монолит;
<img width="334" height="577" alt="image" src="https://github.com/user-attachments/assets/7b90dade-80ba-45d2-936b-718a0b71dd3d" />

Рисунок 14. распределенный монолит.

3. Добавить валидацию данных в виде отдельных классов (для удобства проверки);

Создан файл validate.ts
* превращает req.query в объект DTO-класса
* запускает валидацию class-validator
* возвращает список ошибок, если данные неверные
* возвращает null, если валидация прошла успешно
```
import { plainToInstance } from "class-transformer";
import { validate } from "class-validator";

export async function validateDto(dtoClass: any, obj: any) {
  const dto = plainToInstance(dtoClass, obj);
  const errors = await validate(dto);

  if (errors.length > 0) {
    return errors.map(e => Object.values(e.constraints || {})).flat();
  }

  return null;
}
```
Так же созданы DTO для каждого модуля. 
* Описывает входные данные, которые должен получить handler
* Проверяет их корректность через декораторы (@IsInt(), @IsISO8601(), @Min() и т. д.)

Пример с ISS:
```
import { IsISO8601 } from "class-validator";

export class IssHistoryQuery {
  @IsISO8601()
  from!: string;

  @IsISO8601()
  to!: string;
}
```
