# The Lexico Module Schema 
On Windows, the database path is 
```
%AppData%\Roaming\com.i53\Aletheia Bible Study
```
and the file is `dbAletheia-lexico.sqlite`

## Table Lexico Version
> [!IMPORTANT]
> On the database the table is named as `lexico_version`

```Dart
class LexicoVersion {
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
| id| int | yes |unique field
| name| String| yes| Name of the commentary
| description| String| no| Some description for the commentary
| author| String| no| the author of the commentary
| html_style| String| no| As the Lexico suport some tags of HTML, you can add css style here, and will be parsed to the content. Note that not all style is supported by the plataform.

## Table Lexico Dicionary
> [!IMPORTANT]
> On database table is rename to `lexico_dictionary`

```Dart
class Lexico {
  int id;
  int idLexicoVersion;
  String idRef;
  String? originalWord;
  String? translatedPronunciation;
  String? pronunciation;
  String? title;
  String? description;
  String? partOfSpeech;

  ///cognate is the list of other words that is similar or related to this word
  List<String>? cognate;
}
```

| Column| Type| Required| Description| 
| ------ | ------ | ------ | ------ |
| id| int | yes |unique field
| id_lexico_version| int| yes| the relationship with [table lexico version](#lexico-version)
| id_ref| int| yes| the lexico reference id, this field will be used on [table verse content](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Bible#example-of-content-with-lexico-reference) to connect to this lexico. On Strong Lexico Dictionary the idRef is used as H[number] for hebrew words and G[number] for greek words. ***THIS FIELD IS IMPORTANT*** as the app dont look to Id, but to this field to search
| original_word| String| no| this field describe the original word
| translated_pronunciation| String| no| this field describe the pronunciation of the word
| pronunciation| String| no| this field describe the pronunciation of the word on the original voice.
| title| String| no| the title of the description of this lexico
| description| String| no| this is the description of the word. This field support HTML sintax, but not all tags and styles are suported, so before use the content as HTML look at the external package [Flutter HTML](https://pub.dev/packages/flutter_html)
| part_of_speech| String| no| this is used to describe the grammar sintax of the word
| cognate| List String| no| this is a list of words that is related to this word, can be used to show the original word and others words that came from this word,this field is stored as list of **idRef**


### External Packages use
> [!IMPORTANT]
> Aletheia make use of the external package [Flutter HTML](https://pub.dev/packages/flutter_html), so before add some module, look at the list of Tags and Styles that is supported by the package.