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
	"MaxAmountOfLicenses": 99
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
	"MaxAmountOfLicenses": 50
	}
	]


#### GET /tariffs/{id}/quote
получить цену тарифа
* method: `get`
* path: `/tariffs/{id}/quote`
* parameters: JSON data {modules[{id}], options[{id}], int nusers}


Пример входных параметров: 

`data:{"modules":	["8340f9bb-23bd-11e5-8d4e-0050560106e5","8e670ba2-23bd-11e5-8d4e-0050560106e5","94db06a1-23bd-11e5-8d4e-0050560106e5","51da3500-2484-11e5-8d4e-0050560106e5"],"options":[],"nusers":"0"}`


Пример ответа:


	{
	"Cost": 20000,
	"Error": ""
	}
