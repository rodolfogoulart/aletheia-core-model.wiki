# The Commentary Module Schema 
On Windows, the database path is 
```
%AppData%\Roaming\com.i53\Aletheia Bible Study
```
and the file is `dbAletheia-commentary.sqlite`

## Table Commentary
```Dart
class Commentary {
  int id;
  String name;
  String? description;
  String? author;
  String? copyright;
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
| copyright| String| no| the copyright of the commentary
| html_style| String| no| As the Commentary suport some tags of HTML, you can add css style here, and will be parsed to the commentary. Note that not all style is supported by the plataform.

## Table Commentary Content
> [!IMPORTANT]
> On database table is rename to `commentary_content`
```Dart
class CommentaryContent {
  int id;
  int idCommentary;
  int idBook;
  int? chapter;
  int? verse;
  int? verseEnd;
  String content;
}
```

```SQL
```

| Column| Type| Required| Description| 
| ------ | ------ | ------ | ------ |
| id| int | yes | unique field
| id_commentary| int| relationship with [Table Commentary](#table-commentary)
| idBook| int| yes| relationship with [Table Books](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Bible/#table-book), see the id of the books, some book has static ID, please see the list provided on [Books Doc](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Bible/#table-book). If provided just the idBook, Aletheia app will handle as a book introduction, showing on Page Commentary for each chapter.
| chapter| int| no| the chapter of this comment, if provided, the commentary will be loaded when the chapter is selected
| verse| int| no| the verse of this comment, if provided need the field chapter, this will be loaded and will follow the user navegation throuth the chapter
| verse_end| int| no| some verses has joined comment, so you can provide with the *verse*
| content| String| yes| **The content of the comment**. you can use as html, but **NOT ALL tags are recognized**. Aletheia make use of [this package](https://pub.dev/packages/flutter_html), so please se the list of **tags** and **styles** that is recognized on.


### External Packages use
> [!IMPORTANT]
> Aletheia make use of the external package [Flutter HTML](https://pub.dev/packages/flutter_html), so before add some module, look at the list of Tags and Styles that is supported by the package.