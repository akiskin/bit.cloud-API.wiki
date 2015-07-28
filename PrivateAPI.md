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
