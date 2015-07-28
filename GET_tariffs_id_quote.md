# GET /tariffs/{id}/quote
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
