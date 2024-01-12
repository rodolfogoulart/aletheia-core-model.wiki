# The Dictionary Module Schema 
On Windows, the database path is 
```
%AppData%\Roaming\com.i53\Aletheia Bible Study
```
and the file is `dbAletheia-dictionary.sqlite`

## Table Dictionary
> [!IMPORTANT]
> on the database the table is named as `dictionary`

```Dart
class Dictionary {
  int id;
  String name;
  String? description;
  String? htmlStyle;
}
```

```SQL
```

| Column| Type| Required| Description|
| ------ | ------ | ------ | ------ |
| id| int | yes |
| name| String| yes| the name of the dictionary
| description| String| no| some description about the dictionary
| html_style| String| no| As the Dictionary suport some tags of HTML, you can add css style here, and will be parsed to the content. Note that not all style is supported by the plataform.


## Table Dictionary Word
> [!IMPORTANT]
> on the database the table is named as `dictionary_word`

```Dart
enum TypeWord {
  people,
  place,
  other;
}

class DictionaryWord {
  int id;
  int idDictionary;
  String word;
  TypeWord? wordType;
  String description;
  List<Reference>? references;
}
```



```SQL
```

| Column| Type| Required| Description|
| ------ | ------ | ------ | ------ |
| id| int | yes |
| id_dicionary| int| yes| the relationship with [table dictionary](#table-dicionary)
| word| String| yes| the word that you want to display the means
| word_type| String| no| some description about the word, the values can be [people, place, other], this field is stored by the name of the Enum, so store as "people" if the word relate do a person, "place" if the word relate do place or location, "other" for other type.
|description| String| yes| the description of the word, this field accept some HTML, so you can use the HTML sintax, but look the html conversion is possible by external plugin, so not all tags and style are supported, please see the [Package Flutter HTML](https://pub.dev/packages/flutter_html)
|references| list of json of [Reference](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Bible#reference-object)| no| you can store some reference of this word, this need to be stored as JSON format. So see [Reference Format](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Bible#reference-object) to be able to reproduce 


### External Packages use
> [!IMPORTANT]
> Aletheia make use of the external package [Flutter HTML](https://pub.dev/packages/flutter_html), so before add some module, look at the list of Tags and Styles that is supported by the package.