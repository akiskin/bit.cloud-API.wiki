# GET /mytariffs/{id}/{appid}/modify
Изменить параметры тарифа
* method: `GET`
* path: `/mytariffs/{id}/{appid}/modify`
* {id} - уникальный идентификатор тарифа
* {appid} - уникальный идентификатор приложения
* parameters: JSON data {modules[{id}], options[{id}], int nusers}


Пример входных параметров: 

`data:{"modules":	["8340f9bb-23bd-11e5-8d4e-0050560106e5","8e670ba2-23bd-11e5-8d4e-0050560106e5","94db06a1-23bd-11e5-8d4e-0050560106e5","51da3500-2484-11e5-8d4e-0050560106e5"],"options":[],"nusers":"1"}`
