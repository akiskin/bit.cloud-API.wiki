# GET /mytariffs
получить описание доступных приложений
* method: `get`
* path: `/mytariffs`
* parameters: anytype active (необязательный) - получить только действующие тарифы

Расшифровка полей-констант:
* "Periodicity": `Месяц`, `Квартал`, `Год`



Пример ответа:


	[
	{
	"Tariff": {
		"Name": "БИТ.Строительство.Базовая поставка",
		"Id": "b3db3272-23bd-11e5-8d4e-0050560106e5",
		"Periodicity": "Месяц"
	},
	"App": {
		"ScopeId": "dd6cdee3-1a7e-11e5-ad19-0050560106e5",
		"ScopeName": "БИТ.Строительство",
		"ScopeStatus": "Используется",
		"ScopeURL": "https://fresh03.bit-live.ru/a/teststroy/21"
	},
	"Modules": [
	{
		"Id": "8340f9bb-23bd-11e5-8d4e-0050560106e5",
		"Name": "1С:Бухгалтерия"
	},
	{
	"Id": "8e670ba2-23bd-11e5-8d4e-0050560106e5",
	"Name": "Подрядчик строительства"
	},
	{
		"Id": "94db06a1-23bd-11e5-8d4e-0050560106e5",
		"Name": "Заказчик строительства"
	}
	],
	"Options": [],
	"Nusers": 2,
	"Blocked": false,
	"Canceled": false,
	"Cost": 16000
	}
	]