#PublicAPI

##Общие сведения
Не требует авторизации

##Методы

#### registration - запрос на регистрацию нового абонента
* method: `post`
* path: `/registration`

#### activation - подтверждение регистрации через почту
* method: `any`
* path: `/activation/{id}`


#### restorepassword - запрос на восстановление пароля
* method: `any`
* path: `/restorepassword/{mail}`


