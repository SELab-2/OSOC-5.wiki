# Tally integration

To integrate with [Tally](https://tally.so/) (a platform to build and share forms), our application provides a custom class (`TallyForm`). This class is able to validate forms and transform them to a more suitable object from which other (model) objects can be created (as demonstrated in the `tallyregistration` endpoint). 

To validate and transform [a Tally form](https://tally.so/help/webhooks), a JSON file with rules about the structure of the form is used. We call this the questions file.

## Structure of questions file

```
root
|
|- index
|  |- question
|     |- attributes
|- index
|  |- question
|     |- attributes
|- ...
```

The questions file consists of multiple indexed `question` objects (each with their own unique attributes). `TallyForm` compares these objects  against the questions in the Tally form and transforms them where necessary.

```json
{
  "0": {
    "question": [
      "Are there any responsibilities you might have which could hinder you during the day?"
    ],
    "field": "hinder_work",
    "type": "TEXTAREA",
    "required": false
  },
  "0": {
    "question": [
      "Birth name"
    ],
    "field": "first_name",
    "type": "INPUT_TEXT",
    "required": true
  }
}
```
Example of a questions file with two questions.

### Question object

A question object has different attributes. Some attributes are required and others are optional.

1. Question

A list of questions from the Tally form that need to be mapped to this question object. This attribute is
required.

```json
"question": ["What is your name?", "Wat is uw naam?"]
```

2. Field

Field in the database that corresponds to this question object. This attribute is
required.

```json
"field": "name"
```

3. Type

A string or a list of strings corresponding with the type of the questions from the Tally form. This attribute is
required.

```json
"type": ["TEXTINPUT", "MULTIPLE_CHOICE", "CHECKBOXES"]
```

4. Value

Value to which the question from the Tally form is mapped to. This attribute is optional, if it is not present the
value from the Tally form is used.

```json
"value": true
```

If the type of the question object is `MULTIPLE_CHOICE` or `CHECKBOXES`, `answers` becomes a required attribute. Answers is a list of answer objects.

* answer

An answer object has a required `answer` attribute that corresponds with a choice from the Tally form question. This object can also have a `value` attribute to map the answer to a given value. This value attribute can also be another question with a type. Next to this, the answer object can also have a list of (required) questions that can be skipped if this answer is selected.

```json
"answers": [
      {
        "answer": "A professional Bachelor"
      },
      {
        "answer": "An academic Bachelor",
        "value": "academic bachelor"
      },
      {
        "answer": "An associate degree"
      },
      {
        "answer": "A master's degree"
      },
      {
        "answer": "Doctoral degree"
      },
      {
        "answer": "No diploma, I am self taught",
        "skip": [ 17, 18, 19 ]
      },
      {
        "answer": "Other",
        "value": {
          "question": [ "What kind of diploma are you currently going for?" ],
          "type": "INPUT_TEXT"
        }
      }
]
```

5. Required

A question can be required or optional. If the question is optional, it may have a null value. This attribute is required.

```json
"required": false
```





