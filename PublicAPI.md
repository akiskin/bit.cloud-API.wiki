#PublicAPI

##Общие сведения
Не требует авторизации

##Методы

#### POST /registration
#### registration - запрос на регистрацию нового абонента
* method: `post`
* path: `/registration`

#### ANY /activation/{id}
#### activation - подтверждение регистрации через почту
* method: `any`
* path: `/activation/{id}`

#### ANY /restorepassword/{mail}
#### restorepassword - запрос на восстановление пароля
* method: `any`
* path: `/restorepassword/{mail}`

#### GET /applications
#### applications - получить описание доступных приложений
* method: `get`
* path: `/applications`

#### GET /tariffs
#### tariffs - получить описание тарифов
* method: `get`
* path: `/tariffs`

#### GET /tariffs/{id}/quote
#### tariffs/quote - Получить цену тарифа
* method: `get`
* path: `/tariffs/{id}/quote`