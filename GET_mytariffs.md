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
	"Id": "46f54715-9351-11e5-9e31-0050560106e5",
	"Name": "New app for unit-tests",
	"Status": "Готовится к использованию",
	"URL": "https://fresh03.bit-live.ru/a/teststroy/68",
	"ConfigVersionId": "8796121a-401e-11e5-903c-0050560106e5",
	"ConfigVersionName": "3.0.1.48",
	"ConfigId": "0f1bd33c-1976-11e5-ad19-0050560106e5",
	"ConfigName": "БИТ.Строительство"
	},
	"Modules": [
	{
	"Id": "8340f9bb-23bd-11e5-8d4e-0050560106e5",
	"Name": "1С:Бухгалтерия"
	},
	{
	"Id": "8e670ba2-23bd-11e5-8d4e-0050560106e5",
	"Name": "Подрядчик строительства"
	}
	],
	"Options": [],
	"Nusers": 2,
	"Blocked": false,
	"Canceled": false,
	"Cost": 11000
	}
	]