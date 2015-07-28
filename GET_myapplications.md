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
	"ScopeId": "dd6cdee3-1a7e-11e5-ad19-0050560106e5",
	"ScopeName": "БИТ.Строительство",
	"ScopeStatus": "Используется",
	"ScopeURL": "https://fresh03.bit-live.ru/a/teststroy/21"
	}
	]
