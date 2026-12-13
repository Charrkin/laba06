# Лабораторна робота №6
## Робота з СУБД MongoDB та реалізація операцій

**Виконав:** Чаркін Дмитро Олександрович  
**Група:** ІПЗ-33  
**База даних:** `library_lab6`

## Мета роботи

Навчитися працювати з MongoDB, виконувати CRUD-операції, агрегацію та індексування.

## Хід роботи

### 1. Встановлення та підключення

Встановив MongoDB Community Server та Compass. Підключився до localhost:27017.

![Результат виконання — Встановлення та підключення](screenshots/174302.png)

![Результат виконання — Встановлення та підключення](screenshots/174329.png)

![Результат виконання — Встановлення та підключення](screenshots/174724.png)

![Результат виконання — Встановлення та підключення](screenshots/174834.png)


### 2. Створення бази та колекцій

Використав структуру бібліотеки з попередніх робіт.

```javascript
use library_lab6
for (const name of ["books", "authors", "categories", "readers", "lendings"]) db.createCollection(name)
show collections
show dbs
```

![Результат виконання — Створення бази та колекцій](screenshots/174955.png)

![Результат виконання — Створення бази та колекцій](screenshots/175028.png)


### 3. Заповнення колекцій

Додав 10 авторів, 10 категорій, 12 книг, 10 читачів та 14 записів видачі. З них 7 активних.

```javascript
db.authors.find()
db.categories.find()
db.books.countDocuments()
db.readers.countDocuments()
db.lendings.countDocuments({return_date:null})
```

![Результат виконання — Заповнення колекцій](screenshots/175440.png)

![Результат виконання — Заповнення колекцій](screenshots/175449.png)

![Результат виконання — Заповнення колекцій](screenshots/175501.png)

![Результат виконання — Заповнення колекцій](screenshots/175507.png)

![Результат виконання — Заповнення колекцій](screenshots/175752.png)

![Результат виконання — Заповнення колекцій](screenshots/175829.png)

![Результат виконання — Заповнення колекцій](screenshots/175914.png)


### 4. Додавання та пошук

Додав книгу «Зів’яле листя». Виконав пошук за автором, роком, кількістю примірників та сортування.

```javascript
db.books.insertOne({_id:14, author_id:2, category_id:1, title:"Зів’яле листя", publication_year:1896, total_copies:5})
db.books.find({author_id:1})
db.books.find({publication_year:{$gt:1900}})
db.books.find({total_copies:{$gte:7}})
db.books.find({}, {title:1, publication_year:1, _id:0}).sort({publication_year:1})
```

![Результат виконання — Додавання та пошук](screenshots/175951.png)

![Результат виконання — Додавання та пошук](screenshots/180129.png)

![Результат виконання — Додавання та пошук](screenshots/180135.png)

![Результат виконання — Додавання та пошук](screenshots/180150.png)

![Результат виконання — Додавання та пошук](screenshots/180158.png)

![Результат виконання — Додавання та пошук](screenshots/180207.png)


### 5. Оновлення документів

Змінив кількість примірників доданої книги на 8 та збільшив кількість примірників трьох книг Шевченка на 2.

```javascript
db.books.updateOne({_id:14}, {$set:{total_copies:8}})
db.books.updateMany({author_id:1}, {$inc:{total_copies:2}})
```

![Результат виконання — Оновлення документів](screenshots/180241.png)

![Результат виконання — Оновлення документів](screenshots/180306.png)


### 6. Видалення документів

Видалив додану книгу та два тимчасові документи. Залишилося 12 книг.

```javascript
db.books.deleteOne({_id:14})
db.books.insertMany([{_id:101,title:"Test book 1",temporary:true},{_id:102,title:"Test book 2",temporary:true}])
db.books.deleteMany({temporary:true})
```

![Результат виконання — Видалення документів](screenshots/180418.png)


### 7. Агрегація

Отримав 12 книг, 83 примірники, середнє 6,92. Кобзар видавали 5 разів.

```javascript
db.books.aggregate([{$group:{_id:null,total_books:{$sum:1},total_copies:{$sum:"$total_copies"},average_copies:{$avg:"$total_copies"}}}])
db.lendings.aggregate([{$group:{_id:"$book_id",lending_count:{$sum:1}}},{$sort:{lending_count:-1}}])
```

![Результат виконання — Агрегація](screenshots/180451.png)


### 8. Об’єднання колекцій

Об’єднав книги з категоріями через $lookup.

```javascript
db.books.aggregate([{$lookup:{from:"categories",localField:"category_id",foreignField:"_id",as:"category"}},{$unwind:"$category"},{$project:{_id:0,title:1,category:"$category.name"}}])
```

![Результат виконання — Об’єднання колекцій](screenshots/180513.png)


### 9. Індекси

Створив простий індекс для назви, складений для автора і року та унікальний для email.

```javascript
db.books.createIndex({title:1})
db.books.createIndex({author_id:1,publication_year:1})
db.readers.createIndex({email:1},{unique:true})
db.books.getIndexes()
db.readers.getIndexes()
```

![Результат виконання — Індекси](screenshots/180545.png)


### 10. Аналіз продуктивності

Без індексу переглянуто 12 документів, з простим індексом — 1, зі складеним — 1. Час усіх вимірювань 0 мс. Кількість переглянутих документів при пошуку за назвою зменшилася на 91,67%. Прискорення за часом не встановлено.

```javascript
db.books.find({title:"Кобзар"}).hint({$natural:1}).explain("executionStats").executionStats
db.books.find({title:"Кобзар"}).hint({title:1}).explain("executionStats").executionStats
db.books.find({author_id:1,publication_year:1840}).hint({author_id:1,publication_year:1}).explain("executionStats").executionStats
```

![Результат виконання — Аналіз продуктивності](screenshots/180711.png)


### 11. Статистика

У колекції books 12 документів, 1478 байт даних, 3 індекси загальним розміром 73728 байт. У базі 56 документів.

```javascript
db.stats()
db.books.stats()
printjson({authors:db.authors.countDocuments(),categories:db.categories.countDocuments(),books:db.books.countDocuments(),readers:db.readers.countDocuments(),lendings:db.lendings.countDocuments()})
```

![Результат виконання — Статистика](screenshots/180735.png)

![Результат виконання — Статистика](screenshots/180834.png)

## Порівняння продуктивності

| Показник | Без індексу | Простий індекс | Складений індекс |
|---|---:|---:|---:|
| Час, мс | 0 | 0 | 0 |
| Документи | 12 | 1 | 1 |
| Ключі | 0 | 1 | 1 |

## Контрольні запитання

1. Реляційні БД зберігають дані в таблицях, документні — у документах. Перші зручні для структурованих зв’язків, другі — для гнучкої структури.
2. BSON — бінарний формат документів із додатковими типами даних порівняно з JSON.
3. Денормалізація — дублювання даних для спрощення читання; недолік — складніше оновлення.
4. Pipeline обробляє документи послідовними етапами: $match, $group, $sort, $project.
5. Індекси прискорюють пошук, але займають місце. Є прості, складені, текстові та інші індекси; унікальність задається параметром unique.
6. updateOne змінює один документ, updateMany — багато, replaceOne замінює документ цілком.
7. JSON Schema задає правила перевірки полів документів.
8. Зв’язки реалізують вкладеними документами або посиланнями на ідентифікатори.
9. Текстовий індекс дозволяє шукати слова через $text.
10. Sharding розподіляє дані між серверами, реплікація підтримує копії даних.

## Висновок

Під час роботи я навчився створювати колекції MongoDB, додавати, шукати, змінювати та видаляти документи. Також виконав агрегацію, об’єднання колекцій та перевірив роботу індексів. Індекс зменшив кількість переглянутих документів.

Примітка: звіт описує підтверджені етапи. Текстовий пошук, представлення, резервне копіювання, валідація, вкладені документи та масиви не підтверджені наданими результатами; повне виконання всіх рівнів не заявляється. Команди наведено для пояснення виконаних операцій, а не як єдиний скрипт повторного запуску.
