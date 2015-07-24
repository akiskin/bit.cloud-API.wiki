#PublicAPI

##Общие сведения
Не требует авторизации

##Методы

#### POST /registration
запрос на регистрацию нового абонента
* method: `post`
* path: `/registration`

#### ANY /activation/{id}
подтверждение регистрации через почту
* method: `any`
* path: `/activation/{id}`

#### ANY /restorepassword/{mail}
запрос на восстановление пароля
* method: `any`
* path: `/restorepassword/{mail}`

#### GET /applications
получить описание доступных приложений
* method: `get`
* path: `/applications`

#### GET /tariffs
получить описание тарифов
* method: `get`
* path: `/tariffs`

#### GET /tariffs/{id}/quote
получить цену тарифа
* method: `get`
* path: `/tariffs/{id}/quote`