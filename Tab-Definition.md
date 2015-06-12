# Tab Definition

## Sections

### [standard]

| Fieldname | Value description                                       |
|-----------|---------------------------------------------------------|
| table     | table name in database                                  |
| pkey      | primary key name from table                             |
| dato[]    | form field configuration (see Form field configuration) |

## Form field configuration

The form field configuration is defined as quoted string and various optinos separated by semicolon. When more fields or button are required in the same line they are separated by pipe.

Example:
```
dato[] = "Label;Fieldname;Fieldsize;Fieldtype|Label;Fieldname;Fieldsize;Fieldtype"
```

| String part | Description                                            | Possible values              |
|-------------|--------------------------------------------------------|------------------------------|
| Label       | Form field label                                       | Free text                    |
| Fieldname   | Fieldname in the database or operation tag for buttons | Possible operation tags are: |
| Fieldsize   | Size of the form field                                 | Integer                      |
| Fieldtype   | Type of the form field                                 | text, button                 |
