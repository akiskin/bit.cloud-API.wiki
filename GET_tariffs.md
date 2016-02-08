# GET /tariffs
получить описание тарифов
* method: `get`
* path: `/tariffs`
* parameters: none

Возвращаемая структура содержит общие данные, массив модулей `modules`, массив опций `options`, массив диапазонов пользовательских лицензий `licenses`.

Расшифровка полей-констант:
* "Periodicity": `Месяц`, `Квартал`, `Год`
* "CostType": `Фиксированная сумма за пользовательскую лицензию`, `Фиксированная сумма`, `Процент от стоимости пользовательских лицензий`

Пример ответа:


	[
	{
	"TariffName": "БИТ.Строительство.Базовая поставка",
	"TariffId": "b3db3272-23bd-11e5-8d4e-0050560106e5",
	"Config": {
	"Name": "БИТ.Строительство",
	"Id": "0f1bd33c-1976-11e5-ad19-0050560106e5"
	},
	"Periodicity": "Месяц",
	"Modules": [
	{
	"Name": "1С:Бухгалтерия",
	"Id": "8340f9bb-23bd-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": true
	},
	{
	"Name": "Подрядчик строительства",
	"Id": "8e670ba2-23bd-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": true
	},
	{
	"Name": "Заказчик строительства",
	"Id": "94db06a1-23bd-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": false
	},
	{
	"Name": "Механизация и автотранспорт",
	"Id": "51da3500-2484-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": false
	},
	{
	"Name": "Снабжение и склад",
	"Id": "5fc33f9a-2484-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": false
	},
	{
	"Name": "Рабочее место прораба",
	"Id": "6d080b41-2484-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": false
	},
	{
	"Name": "MDM (Управление НСИ)",
	"Id": "7b9c78ef-2484-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": false
	},
	{
	"Name": "Продажа помещений",
	"Id": "8b0be536-2484-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": false
	}
	],
	"Options": [
	{
	"Name": "Подключение к Telegram",
	"Id": "d483c757-2bb4-11e5-8d4e-0050560106e5",
	"CostType": "Фиксированная сумма за пользовательскую лицензию",
	"Value": 20
	}
	],
	"Licenses": [
	{
	"RangeFrom": 1,
	"RangeTo": 9,
	"Cost": 500
	},
	{
	"RangeFrom": 10,
	"RangeTo": 49,
	"Cost": 450
	},
	{
	"RangeFrom": 50,
	"RangeTo": 99,
	"Cost": 400
	}
	],
	"MinAmountOfLicenses": 1,
	"MaxAmountOfLicenses": 99,
	"DescriptionURL": "/basestroy3"
	},
	{
	"TariffName": "БИТ.Строительство.Delux",
	"TariffId": "35cc80ca-23c8-11e5-8d4e-0050560106e5",
	"Config": {
	"Name": "БИТ.Строительство",
	"Id": "0f1bd33c-1976-11e5-ad19-0050560106e5"
	},
	"Periodicity": "Год",
	"Modules": [
	{
	"Name": "1С:Бухгалтерия",
	"Id": "8340f9bb-23bd-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": true
	},
	{
	"Name": "Подрядчик строительства",
	"Id": "8e670ba2-23bd-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": true
	},
	{
	"Name": "Заказчик строительства",
	"Id": "94db06a1-23bd-11e5-8d4e-0050560106e5",
	"Cost": 5000,
	"Mandatory": true
	}
	],
	"Options": [],
	"Licenses": [
	{
	"RangeFrom": 1,
	"RangeTo": 50,
	"Cost": 600
	}
	],
	"MinAmountOfLicenses": 1,
	"MaxAmountOfLicenses": 50,
	"DescriptionURL": "/baseacc3"
	}
	]
