# Нереляционная модель

## Графическое представление модели:
<img width="1127" height="1891" alt="nosql_pretty_new" src="https://github.com/user-attachments/assets/ffd6bcc5-34d6-4deb-a603-6b12aa670efa" />


<details>
  <summary>Нажмите, чтобы развернуть JSON-Schema</summary>

  ```json
[
	{
	"collection": "actors",
	"description": "Коллекция актеров",
	"fields": [
		{
			"name": "_id",
			"bsonType": "objectId",
			"description": "Уникальный идентификатор",
			"required": true
		},
		{
			"name": "firstName",
			"bsonType": "string",
			"description": "Имя",
			"required": true
		},
		{
			"name": "lastName",
			"bsonType": "string",
			"description": "Фамилия",
			"required": true
		},
		{
			"name": "middleName",
			"bsonType": "string",
			"description": "Отчество",
			"required": false
		},
		{
			"name": "birthDate",
			"bsonType": "date",
			"description": "Дата рождения",
			"required": false
		},
		{
			"name": "height",
			"bsonType": "int",
			"description": "Рост в сантиметрах",
			"required": false
		},
		{
			"name": "gender",
			"bsonType": "string",
			"enum": ["male", "female", "other"],
			"description": "Пол"
		},
		{
			"name": "hairColor",
			"bsonType": "string",
			"description": "Цвет волос",
			"required": false
		},
		{
			"name": "eyeColor",
			"bsonType": "string",
			"description": "Цвет глаз",
			"required": false
		},
		{
			"name": "bio",
			"bsonType": "string",
			"description": "О себе",
			"required": false
		},
		{
			"name": "education",
			"bsonType": "array",
			"description": "Образование",
			"items": {
				"bsonType": "object",
				"fields": [
					{
						"name": "uniId",
						"bsonType": "objectId",
						"description": "Ссылка на вуз"
					},
					{
						"name": "graduationYear",
						"bsonType": "int",
						"description": "Год выпуска"
					},
					{
						"name": "name",
						"bsonType": "string",
						"description": "Название вуза на момент окончания"
					}
				]
			}
		},
		{
			"name": "films",
			"bsonType": "array",
			"description": "Фильмы",
			"items": {
				"bsonType": "object",
				"fields": [
					{
						"name": "title",
						"bsonType": "string",
						"description": "Название фильма"
					},
					{
						"name": "year",
						"bsonType": "int",
						"description": "Год"
					},
					{
						"name": "role",
						"bsonType": "string",
						"description": "Роль"
					},
					{
						"name": "director",
						"bsonType": "string",
						"description": "Режиссёр"
					}
				]
			}
		},
		{
			"name": "plays",
			"bsonType": "array",
			"description": "Спектакли",
			"items": {
				"bsonType": "object",
				"fields": [
					{
						"name": "title",
						"bsonType": "string",
						"description": "Название спектакля"
					},
					{
						"name": "year",
						"bsonType": "int",
						"description": "Год"
					},
					{
						"name": "role",
						"bsonType": "string",
						"description": "Роль"
					},
					{
						"name": "theatre",
						"bsonType": "string",
						"description": "Театр"
					}
				]
			}
		},
		{
			"name": "photos",
			"bsonType": "array",
			"description": "Фото",
			"items": {
				"bsonType": "object",
				"fields": [
					{
						"name": "url",
						"bsonType": "string",
						"description": "Ссылка на файл"
					},
					{
						"name": "caption",
						"bsonType": "string",
						"description": "Подпись / заголовок"
					},
					{
						"name": "type",
						"bsonType": "string",
						"description": "(фото/видео)"
					}
				]
			}
		},
		{
			"name": "videos",
			"bsonType": "array",
			"description": "Видео",
			"items": {
				"bsonType": "object",
				"fields": [
					{
						"name": "url",
						"bsonType": "string",
						"description": "Ссылка на файл"
					},
					{
						"name": "caption",
						"bsonType": "string",
						"description": "Подпись / заголовок"
					},
					{
						"name": "type",
						"bsonType": "string",
						"description": "(фото/видео)"
					}
				]
			}
		},
		{
			"name": "createdAt",
			"bsonType": "timestamp",
			"required": true,
			"description": "Дата создания записи"
		},
		{
			"name": "updatedAt",
			"bsonType": "timestamp",
			"required": true,
			"description": "Дата обновления записи"
		}
	]
},
{
	"collection": "admins",
	"description": "Администраторы платформы",
	"fields": [
		{
			"name": "_id",
			"bsonType": "objectId",
			"description": "Уникальный идентификатор",
			"required": true
		},
		{
			"name": "email",
			"bsonType": "string",
			"required": true,
			"description": "Уникальный адрес эл. почты"
		},
		{
			"name": "passwordHash",
			"bsonType": "string",
			"required": true,
			"description": "Хэш пароля"
		},
		{
			"name": "createdAt",
			"bsonType": "timestamp",
			"required": true,
			"description": "Дата создания записи"
		}
	]
},
{
	"collection": "universities",
	"description": "Университеты",
	"fields": [
		{
			"name": "_id",
			"bsonType": "objectId",
			"description": "Уникальный идентификатор",
			"required": true
		},
		{
			"name": "name",
			"bsonType": "string",
			"description": "Полное название вуза на текущий момент",
			"required": true
		},
		{
			"name": "shortName",
			"bsonType": "string",
			"description": "Сокращённое название вуза на текущий момент",
			"required": true
		},
		{
			"name": "oldNames",
			"bsonType": "array",
			"description": "Старые названия",
			"items": {
				"bsonType": "object",
				"fields": [
					{
						"name": "oldName",
						"bsonType": "string",
						"description": "Старое название"
					}
				]
			}
		},
		{
			"name": "createdAt",
			"bsonType": "timestamp",
			"required": true,
			"description": "Дата создания записи"
		}
	]
}
]

```
</details>

## Описание назначений коллекций, типов данных и сущностей

В модели описаны три коллекции: actors, admins и universities.
Коллекция **actors** содержит в себе документы с информацией о каждом актёре: 
* уникальный идентификатор (встроенный тип ObjectId, занимает 12 байт),
* ФИО (три поля типа string. Считаем, что каждое занимает не более 255 байт),
* birthDate - дата рождения актёра типа date, занимает 8 байт,
* height - рост актёра - 8 байт, gender - enum (каждое возможное значение занимает не более 6 байт),
* цвет волос и глаз - строковые поля длиной не более 255 байт каждое,
* биография до 1024 байт,
* массив вузов, каждый элемент которого до 84 байт (12 на идентификатор, 8 на год выпуска, 64 на строку с сокращенным названием),
* информация о фильмах и спектаклях, которая занимает от 1546 байт суммарно (по 773 на каждый фильм и спектакль),
* фото и видео по 765 байт каждое (три поля string, каждое до 255 байт),
* атрибуты времени: дата создания и редактирования записи на 16 байт вместе.

Коллекция **admins** хранит информацию об администраторах платформы:
* идентификатор на 12 байт,
* уникальный адрес почты (строка до 255 байт),
* хэш пароля, тоже строка на 255 байт,
* и дата создания записи (8 байт).

Коллекция **universities** хранит информацию о старых названиях университетов (но потенциально легко расширяема):
* идентификатор на 12 байт,
* полное текущее название на 255 байт,
* сокращённое название на 64 байт,
* массив со вложенными структурами на 255 байт.

## Оценка объема информации, хранимой в модели

Наибольшую сложность в оценке представляют данные, хранящиеся в массивах. Они будут рассмотрены далее отдельно.
Базу составляют константные значения - все поля, имеющие фиксированный размер:
```
modelSizeBase = _id(12) + firstName(255) + lastName(255) + middleName(255) + birthDate(8) + height(8) + gender(6) + hairColor(255) + eyeColor(255) + bio(1024) + createdAt(8) + updatedAt(8) = 3373 (bytes).

```

Необходимо добавить следующие данные:

```

sizeEdu = K_uni * 84 bytes;
sizeFilms = K_films * 773 bytes;
sizePlays = K_plays * 773 bytes;
sizePhotos = K_photos * 765 bytes;
sizeVideos = K_videos * 765 bytes;

```

На основе статистических данных были получены следующие константы:

```
K_uni = 1;
K_films = 73;
K_plays = 19;
K_photos = 21;
K_videos = 1;

``` 

Исходя из этого:

```
sizeEdu = 84 bytes;
sizeFilms = 56429 bytes;
sizeFilms = 14687 bytes;
sizePhotos = 16065 bytes;
sizeVideos = 765 bytes;

```

Итого на хранение одного актёра в среднем требуется 91403 байт. Количество вузов можно выразить через количество актёров как:
```
uniCount(N) = N * K_uni / ActPerUni = N / 97 = 0.01 * N;
```
Каждый в среднем менял название два раза. Отсюда добавляется 8.41 * N. Количество администраторов фиксировано и равно 3. Отсюда ещё 1590 байт на коллекцию администраторов.

Итоговая формула зависимости размера модели от количества записей с актёрами:
```
modelSize(x) = 91411.41*x + 1590
```

Зависимость линейная.

## Избыточность модели

В модели существует дублирование названий вузов. Общий коэффициент избыточности вычисляется как отношение фактического объёма модели к "чистому".

```
// for "pure" model
sizeEdu = K_uni * **20** bytes = 20 bytes;
modelSizeBase = 3373 bytes;
sizeFilms = 56429 bytes;
sizeFilms = 14687 bytes;
sizePhotos = 16065 bytes;
sizeVideos = 765 bytes;

sum = 91339 bytes; // for one actor

```

Итоговая "чистая" формула:

```
modelSizePure(x) = 91347.41*x + 1590;
```

Отсюда коэффициент избыточности:

```
modelSize(x)/modelSizePure(x) = (91411.41*x + 1590)/(91347.41*x + 1590) = 1 + 64x/(91347.41*x + 1590)
```

При x = 10000 он будет примерно равен 1,00007.

## Направление роста модели при увеличении количества объектов каждой сущности

При увеличении числа актёров рост будет линейным - O(N). Чем больше актёров, тем больше модель.
При увеличении числа университетов размер модели также будет расти: количество актёров в таком случае не меняется, его можно считать константой. Рост модели будет описан:
```
modelSize(y) = 841*y + 1590 + C
```
Количество администраторов константно.

## Примеры хранения данных в БД для модели

* Для коллекции actors:
```
{
  "_id": ObjectId("1234"),
  "firstName": "Итан",
  "lastName": "Лабубу",
  "middleName": "Шон",
  "birthDate": ISODate("1975-05-15"),
  "height": 176,
  "gender": "male",
  "hairColor": "каштановые",
  "eyeColor": "серый",
  "bio": "Итан родился в маленьком городке в Шотландии. Он очень любит пасти овец, жарить окушков и играть на ионике. Иногда ему кажется, что он наполовину бобёр.",
  "education": [
    {
      "uniId": ObjectId("4321"),
      "graduationYear": 1997,
      "name": "Женевский Империалистический Университет"
    }
  ],
  "films": [
    {
      "title": "Пузатый клоун",
      "year": 1997,
      "role": "Главная роль",
      "director": "Глеб Зевающий"
    }
  ],
  "plays": [],
  "photos": [
    {
      "url": "/photos/ivanov1.jpg",
      "caption": "Спектакль 'Гамлет'",
      "type": "photo"
    }
  ],
  "videos": [],
  "createdAt": ISODate("2026-02-28"),
  "updatedAt": ISODate("2026-03-01")
}
```
* Для коллекции universities
```
{
  "_id": ObjectId("1234"),
  "name": "Московский государственный университет им. Ломоносова",
  "shortName": "МГУ",
  "oldNames": [
    { "oldName": "Московский Императорский Университет" },
    { "oldName": "Московский Государственный Университет" }
  ],
  "createdAt": ISODate("2026-03-01")
}
```

* Для коллекции admins
```
{
  "_id": ObjectId("1234"),
  "email": "admin@admin.ru",
  "passwordHash": "12345AE23",
  "createdAt": ISODate("2026-03-01")
}
```

## Примеры запросов

1. Просмотр лендинга и переход к поиску

Здесь требуется только получить данные для главной страницы
```
db.actors.find(
  {},
  {
    "firstName": 1,
    "lastName": 1,
    "middleName": 1,
    "photos": { $slice: 1 },
    "films": { $size: 1 }
  }
)
.limit(10)
```
Запрос требуется один. При увеличении числа актеров время выполнения не изменится (потому что получается только 10 актёров). Задействована только коллекция "Actors".

2. Поиск профилей

```
db.actors.find({
  $and: [
    { $text: { $search: "Лабубу" } },
    { "gender": "male" },
    { 
      "birthDate": { 
        $gte: new Date("1970-01-01"),
        $lte: new Date("1990-12-31")
      }
    },
    { "height": { $gte: 170 } },
    { 
      "education": {
        $elemMatch: {
          "uniId": ObjectId("1234")
        }
      }
    },
    { "films.director": "Глеб Зевающий" }
  ]
})
.sort({ "lastName": 1, "firstName": 1 })
.limit(20)
```
Запрос один. Коллекция одна - actors. Увеличение количества актёров не приведёт к увеличению числа запросов.

3. Просмотр профиля

```
db.actors.findOne(
  { "_id": ObjectId("5476") },
  {
    "firstName": 1,
    "lastName": 1,
    "middleName": 1,
    "birthDate": 1,
    "height": 1,
    "gender": 1,
    "hairColor": 1,
    "eyeColor": 1,
    "bio": 1,
    "education": 1,
    "films": 1,
    "plays": 1,
    "photos": 1,
    "videos": 1
  }
)
```
Один запрос, одна коллекция, при увеличении количества актёров время поиска несущественно увеличивается в виду индексации и оптимизаций поиска по ObjectID.

# Реляционная модель

## Графическое представление модели
<img width="1405" height="937" alt="ACTORS_SQL" src="https://github.com/user-attachments/assets/f2e45478-16c4-4adf-8301-149c311bdc77" />

