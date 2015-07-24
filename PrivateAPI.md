#PrivateAPI

##Общие сведения
Требует авторизации при каждом запросе  
Используется Basic Auth

##Методы

#### ANY /authenticate
проверка авторизации
* method: `any`
* path: `/authenticate`

#### GET /mytariffs
Получить список используемых тарифов
* method: `get`
* path: `/mytariffs`

#### POST /mytariffs/{id}
Обновить параметры тарифа
* method: `POST`
* path: `/mytariffs/{id}`

#### GET /balance
Получить текущий баланс
* method: `GET`
* path: `/balance`

#### GET /myapplications
Получить список приложений (областей данных)
* method: `GET`
* path: `/myapplications`

#### GET /myemployees
Получить список пользователей-сотрудников
* method: `GET`
* path: `/myemployees`
