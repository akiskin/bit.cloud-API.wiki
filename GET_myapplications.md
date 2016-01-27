# GET /myapplications
получить описание доступных приложений
* method: `get`
* path: `/myapplications`
* parameters: none

Расшифровка полей-констант:
* "ScopeStatus": `Готово`, `Готовится к использованию`, `Используется`, `Отсутствует`, `Ошибка подготовки`, `Удалено`, `Конвертируется`, `Копируется`, `К удалению`, `Новое`



Пример ответа:


	[
	{
	"Id": "b6be4a18-3aa0-11e5-9848-0050560106e5",
	"Name": "БИТ.Строительство 2",
	"Status": "К удалению",
	"URL": "https://fresh03.bit-live.ru/a/teststroy/25",
	"ConfigVersionId": "8796121a-401e-11e5-903c-0050560106e5",
	"ConfigVersionName": "3.0.1.48",
	"ConfigId": "0f1bd33c-1976-11e5-ad19-0050560106e5",
	"ConfigName": "БИТ.Строительство"
	},
	{
	"Id": "a7375d6a-615d-11e5-9e31-0050560106e5",
	"Name": "БП",
	"Status": "Используется",
	"URL": "https://fresh03.bit-live.ru/a/testacc/44",
	"ConfigVersionId": "dae6a3ac-ac08-11e5-9e31-0050560106e5",
	"ConfigVersionName": "3.0.43.32",
	"ConfigId": "8e716772-1678-11e5-ad19-0050560106e5",
	"ConfigName": "БП 3"
	},
	{
	"Id": "46f54715-9351-11e5-9e31-0050560106e5",
	"Name": "New app for unit-tests",
	"Status": "Готовится к использованию",
	"URL": "https://fresh03.bit-live.ru/a/teststroy/68",
	"ConfigVersionId": "8796121a-401e-11e5-903c-0050560106e5",
	"ConfigVersionName": "3.0.1.48",
	"ConfigId": "0f1bd33c-1976-11e5-ad19-0050560106e5",
	"ConfigName": "БИТ.Строительство"
	},
	{
	"Id": "dd6cdee3-1a7e-11e5-ad19-0050560106e5",
	"Name": "БИТ.Строительство",
	"Status": "К удалению",
	"URL": "https://fresh03.bit-live.ru/a/teststroy/21",
	"ConfigVersionId": "8796121a-401e-11e5-903c-0050560106e5",
	"ConfigVersionName": "3.0.1.48",
	"ConfigId": "0f1bd33c-1976-11e5-ad19-0050560106e5",
	"ConfigName": "БИТ.Строительство"
	}
	]