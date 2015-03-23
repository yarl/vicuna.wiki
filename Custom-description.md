### Create file
In order to use custom test as description you need to create new `.txt` file. Write there text you want to be used as description, eg.

```
{{SomeFancyTemplate
 |description = %DESC%
 |date = %DATE%
}}
```

> **Caution for Windows users**<br />File needs to be saved using encoding _UTF-8 without [BOM](https://en.wikipedia.org/wiki/Byte_order_mark)_. To do this you can use eg. [Notepad++](http://notepad-plus-plus.org/).

You can use variables that will be replaced by Vicuna. Variables are listed in _List of variables_ section.

### Load description file to Vicuna
1. Go to `Settings`, `Program`, section `Advanced`.
2. Change `File desc. source` to `from external file`.
3. Load saved text file.

You can preview description using buttom below:

![Screen](http://i.imgur.com/QEYVNCA.png)

### List of variables

Variables for each file:

| Variable | Desc |
|----------|------|
| `%DESC%` | Value from `Desc` field |
| `%CATEGORIES%` | All categories from `Categories` field and global categories converted to wikicode |
| `%COOR%` | Coordinates converted to wikicode |
| `%DATE%` | Value from `Date` field |


Variables from Settings:

| Variable | Desc |
|----------|------|
| `%ATTRIB%` | Value from `Attribution` field |
| `%AUTHOR%` | Value from custom `Author` field or `[[user:(name)|(name)]]` if `Own work` selected |
| `%CATEGORIES%` | _See above_ |
| `%EXTRA%` | Value from `Additional text` |
| `%USER%` | User name |
| `%LICENSE%` | Selected license converted to wikicode |
| `%SOURCE%` | Value from custom `Source` field or `own work` if `Author` field is set to `Own work` |

