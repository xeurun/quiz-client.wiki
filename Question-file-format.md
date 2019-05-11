Example - [example.json](assets/questions/example.json)

The file contains two blocks, `header` и `questions`

```
{
    "header": {},
    "questions": []
}
```

`header` contains some test information
```
{
    "name": "test name",
    "Number": "test number",
    "Passing Score": "needed scores for pass test",
    "Time Limit": "time limit",
    "File Version": "file verions",
    "describe": "some description",
    "tags": ["supported tags for questions", "..."]
}
```
`questions` contains questions, each question contains next fields
```
{
  "id": question number,
  "text": "question text",
  "answers": ["", ""],
  "variants": [{}, {}],
  "tags": ["question tag", "..."],
  "hintUrl": "Absolute url to question hint",
  "hint": "question "hint
}
```

one question can be the single type, for choice (if filled variants field) or for input (if filled answers field)

field `answers` contains `integer` or `string` описывающие
допустимые варианты ответа на вопрос и используется с вопросами где необходим ввод значения

поле `variants` представляет из себя массив содержащий в себе ассоциативные списки представляющие собой данные варианта
ответа в формате

```
{
    "id": "идентификатор варианта от A до Z",
    "text": "текст варианта ответа",
    "isCorrect": флаг, указывающий что вариант является правильным
}
```