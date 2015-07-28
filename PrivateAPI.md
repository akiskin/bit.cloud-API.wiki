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

#### GET /mytariffs/{id}/add
Подписаться на тариф (с добавлением нового приложения)
* method: `GET`
* path: `/mytariffs/{id}/add`
* parameters: JSON data {modules[{id}], options[{id}], int nusers, string title}


Пример входных параметров: 

`data:{"modules":	["8340f9bb-23bd-11e5-8d4e-0050560106e5","8e670ba2-23bd-11e5-8d4e-0050560106e5","94db06a1-23bd-11e5-8d4e-0050560106e5","51da3500-2484-11e5-8d4e-0050560106e5"],"options":[],"nusers":"0", "title":"My new app"}`

#### GET /balance
Получить текущий баланс
* method: `GET`
* path: `/balance`

#### GET /myapplications
Получить список приложений (областей данных)
* method: `GET`
* path: `/myapplications`

#### GET /myapplications
получить описание доступных приложений
* method: `get`
* path: `/myapplications`
* parameters: none

Расшифровка полей-констант:
* "ScopeStatus": `Готово`, `Готовится к использованию`, `Используется`, `Отсутствует`, `Ошибка подготовки`, `Удалено`, `Конвертируется`, `Копируется`, `К удалению`, `Новое`



Пример ответа:


	[
	{
	"ScopeId": "dd6cdee3-1a7e-11e5-ad19-0050560106e5",
	"ScopeName": "БИТ.Строительство",
	"ScopeStatus": "Используется",
	"ScopeURL": "https://fresh03.bit-live.ru/a/teststroy/21"
	}
	]


#### GET /myemployees
Получить список пользователей-сотрудников
* method: `GET`
* path: `/myemployees`
