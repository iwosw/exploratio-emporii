# Как я обращалась к М.Видео

Файл фиксирует рабочую схему доступа к данным `mvideo.ru`, которую я использовала при подборе стиральных машин.

## Важное

- Прямой `GET https://www.mvideo.ru/search?...` сначала отдавал циклический `302` с cookie `__hash_`.
- После первого запроса с сохранением cookies часть BFF API стала отвечать JSON.
- Регион в `personalData` определился как Москва: `regionId: 1`, `cityId: CityCZ_975`, `cityName: Москва`.
- При частых запросах `product-details` сайт начал отдавать `403`/страницу ограничения автоматических запросов, поэтому запросы лучше делать медленно и пакетно.
- Не сохраняю IP/ticket из страницы ограничения, чтобы не хранить лишние персональные/сессионные данные.

## Cookie-Прогрев

```powershell
$jar = "C:\Users\oivan\AppData\Local\Temp\opencode\mvideo-cookies.txt"
curl.exe -s -L --max-redirs 5 `
  -c "$jar" -b "$jar" `
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36" `
  "https://www.mvideo.ru/search?q=%D1%81%D1%82%D0%B8%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F%20%D0%BC%D0%B0%D1%88%D0%B8%D0%BD%D0%BA%D0%B0"
```

После этого сайт вернул HTML SPA и установил cookies, с которыми BFF API начал работать.

## Проверка Региона

```powershell
$jar = "C:\Users\oivan\AppData\Local\Temp\opencode\mvideo-cookies.txt"
curl.exe -s -c "$jar" -b "$jar" `
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36" `
  -H "Accept: application/json" `
  "https://www.mvideo.ru/bff/personalData"
```

Ожидаемый признак нужного региона:

```json
{
  "location": {
    "regionId": 1,
    "regionName": "Москва",
    "cityId": "CityCZ_975",
    "cityName": "Москва"
  }
}
```

## Поиск Товаров

Категория стиральных машин: `2447`.

```powershell
$jar = "C:\Users\oivan\AppData\Local\Temp\opencode\mvideo-cookies.txt"
curl.exe -s -c "$jar" -b "$jar" `
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36" `
  -H "Accept: application/json" `
  "https://www.mvideo.ru/bff/products/v2/search?offset=0&limit=24&categoryIds=2447"
```

Поисковый запрос внутри категории:

```powershell
curl.exe -s -c "$jar" -b "$jar" `
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36" `
  -H "Accept: application/json" `
  "https://www.mvideo.ru/bff/products/v2/search?offset=0&limit=24&categoryIds=2447&query=%D1%81%D1%82%D0%B8%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F%20%D0%BC%D0%B0%D1%88%D0%B8%D0%BD%D0%B0%20Haier%208%20%D0%BA%D0%B3"
```

Ответ содержит массив `body.products` с productId.

## Статусы Наличия

Пакетный запрос:

```powershell
curl.exe -s -c "$jar" -b "$jar" `
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36" `
  -H "Accept: application/json" `
  "https://www.mvideo.ru/bff/products/statuses?productIds=20065087,400429140,400473399"
```

Используемые признаки:

- `productStatus: Available` - товар доступен.
- `NotAvailable` + `ProductSoldOut` - распродан.
- `OnlyRetailStores` - только в розничных магазинах.

## Цены

```powershell
curl.exe -s -c "$jar" -b "$jar" `
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36" `
  -H "Accept: application/json" `
  "https://www.mvideo.ru/bff/products/prices?productIds=20065087,400429140,400473399"
```

В ответе использовались:

- `basePrice` - базовая цена.
- `salePrice` - цена со скидкой/акцией.

## Детальная Карточка

```powershell
curl.exe -s -c "$jar" -b "$jar" `
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36" `
  -H "Accept: application/json" `
  "https://www.mvideo.ru/bff/product-details?productId=20065087"
```

Из карточки брались поля:

- `name`, `nameTranslit`, `brandName`.
- `supplier`: если `null`, продавец фактически М.Видео; если объект есть, это маркетплейс-продавец.
- `rating.star`, `rating.count`.
- `properties.all`: загрузка, мотор, габариты, защита от протечек, гарантия, срок службы, страна, шум, отжим, наличие сушки.

Полезные ID характеристик:

- `1424` - максимальная загрузка.
- `586` - мотор.
- `1468` - прямой привод.
- `1420` - скорость отжима.
- `584` - тип защиты от протечек.
- `585` - наименование защиты от протечек.
- `5552` - гарантия.
- `8817` - срок службы.
- `5554` - страна.
- `621910` - габариты.
- `624957` - глубина с учетом выступающих элементов.
- `624976` - шум.
- `30852724` - функция сушки.

## URL Карточки

Ссылка собиралась так:

```text
https://www.mvideo.ru/products/{nameTranslit}-{productId}
```

Пример:

```text
https://www.mvideo.ru/products/stiralnaya-mashina-uzkaya-haier-hw80-bp14979-20065087
```

## Ограничение

Не стоит быстро дергать много `product-details`: после серии запросов М.Видео начал отдавать `403`. Лучше сначала собрать `products`, `statuses`, `prices` пакетно, а детальные карточки открывать точечно с паузами.
