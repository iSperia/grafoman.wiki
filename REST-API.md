POST /stories
Создание новой истории
В теле запроса: объект истории для создания
{title:”optional title”,first_sketch:{sketch_object},genre:”default”,max_sketch_len:150}

POST /stories/{id}
Добавление скетча к истории. В теле запроса - JSON скетча.

GET /stories
Заголовки: X-Count, X-Page
Получить список историй в системе, для каждой истории есть топ-скетч

GET /sketches/{id}
Получить скетч по идентификатору. В ответе есть контент скетча плюс список нескольких детей

GET /sketches/{id}
Получить дочерние скетчи от скетча.
Заголовки: X-Count, X-Page

