
Список пользователей + рейтинг

[{
"user_id":long,
"username":"string",
"ratio":int},
...
]
Инфа о пользователе

{
"user_id":long,
"username":"string",
"first_name":"string",
"last_name":"string",
"data_reg":"string(unix timestamp)",
"ratio":int,
achievements:
[{
"id":"string",
"name":"string",
"cost":int
},
...
]
}

Инфа об ачивке
{
"id":"string",
"name":"string",
"description":"string",
"cost":int,
"author":"string",
"icon":"string_url_link",
"creation_date":"string(unix timestamp)"
}

Список ачивок
{
achievements:[
{
"id":"string",
"name":"string",
"author":"string",
"icon":"string_url_link"
},
...
]
}


