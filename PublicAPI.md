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
* parameters: none

Пример ответа:


	[
	{
	"ConfigVersionId": "d0467606-1678-11e5-ad19-0050560106e5",
	"ConfigVersionName": "3.0.40.31",
	"ConfigId": "8e716772-1678-11e5-ad19-0050560106e5",
	"ConfigName": "БП 3",
	"PlatformVersionId": "1ecf82cd-14f6-11e5-a1ce-0050560106e5",
	"PlatformVersionName": "8.3.6.1999",
	"AppName": "БП 3",
	"AppDescription": ""
	},
	{
	"ConfigVersionId": "5b5d4863-1976-11e5-ad19-0050560106e5",
	"ConfigVersionName": "3.0.1.41",
	"ConfigId": "0f1bd33c-1976-11e5-ad19-0050560106e5",
	"ConfigName": "БИТ.Строительство",
	"PlatformVersionId": "1ecf82cd-14f6-11e5-a1ce-0050560106e5",
	"PlatformVersionName": "8.3.6.1999",
	"AppName": "БИТ.Строительство",
	"AppDescription": ""
	}
	]

#### GET /tariffs
получить описание тарифов
* method: `get`
* path: `/tariffs`

#### GET /tariffs/{id}/quote
получить цену тарифа
* method: `get`
* path: `/tariffs/{id}/quote`