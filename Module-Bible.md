The Bible Module Schema 

class BibleVersion {
  int id;
  String? language;
  String versionName;
  String versionAbrev;
  String? copyright;
  bool? hasStrong;
}

## Table BibleVersion
| Column| Type| Required| Description| Default Value
| ------ | ------ | ------ | ------ | ------ 
| id| int | yes |
| language| String | no | if not informed, deafalt = "pr-br" |pt-br|
| versionName | String | yes | Version name of the bible|
| versionAbrev | String | yes | Version abreviation|
| copyright| String | no | copyright informed of the bible|
| hasStrong | bool | no | inform if this version has Strong Reference associated | false|


## Table BibleVersionBooks
class BibleVersionBooks {
  int? id;
  int idBook;
  int idBibleVersion;
  int? sequence;
  int? numberChapters;
  String? nameTranslation;
  String? abrevTranslation;
}

| Column| Type| Required| Description|Default Value
| ------ | ------ | ------ | ------ | ------ 
| id| int | yes |
| idBook | int | yes | Id related to book|
| idBibleVersion | int | yes | Id related to the bible version|
| sequence | int | no | sequence of the book, to order when show the books of this version|
| numberChapters | int | no | number of chapter that the book contain|
| nameTranslation | String | no | Name used on translation, normaly the database contain the books of the protestant cannon|
| abrevTranslation| String | no | Abreviation of the book|

## Table Book
class Book {
  //id need to be unique and a constant
  int id;
  //overwrite on [BibleVersionBooks]
  String name;
  //overwrite on [BibleVersionBooks]
  String abrev;
  Division division;

  ///the literary genre of the book
  String literaryGenre;
  String? cannon;
}


| Column| Type| Required| Description|Default Value
| ------ | ------ | ------ | ------ | ------ 
| id| int | yes |
| name | String | yes | Name of the book (English) |
| abrev | String | yes | Abreviation of the book name| 
| division | String | yes | Division of the book [OT -> Old Testament, NT -> new Testament, A -> Apocryphal, O -> Other]|
| literaryGenre| String yes | Litetary Genre of the book | empty value|
| cannon| String no | Cannon of the book| "Protestant"|


***


## Table Verse
abstract class VerseCore {
  int id;
  int idBibleVersion;
  int idBook;

  int numberChapter;
  int numberVerse;

  ///for some type of bible version that has verses jointed
  int? numberVerseEnd;
  List<Content> content;

  String contentWithOutFormat;
}

| Column| Type| Required| Description|Default Value
| ------ | ------ | ------ | ------ | ------ 
| id| int | yes |
|idBibleVersion| int | yes | id of bible version| 
| idBook | int | yes | book id
|numberChapter | int | yes| number of the chapter|
|numberVerse| int |yes | number of the verse
|numberVerseEnd| int | yes | if version contain joined verses, use this to set the number of the verse with is joined|
|content| Json String value| yes | the content of the verse in his format (bold, break line, italic, Jesus words, ...), see **Content** 
|contentWithOutFormat| String | yes| the verse without format

## Content Schema for Json Generation
class Content {
  int seq; //sq

  ///to the text have breakline need to have \n with the text
  String text; //T

  ///aways use
  ///
  ///toMap => result.addAll({'typeContent': typeContent.name});
  ///
  ///fromMap=> typeContent: TypeContent.values.byName(map['typeContent']),
  TypeContent typeContent; //tC
  Map<String, dynamic>? attributes; //at
  List<String>? refLexicos; //rS

  ///case the text has more attributes but refer the same **strong, anottation, comment, reference, etc...**
  ///
  ///each `[subText]` inherits the attributes from the `[text]` abouve, so if the [text] has the attribute `bold = true`, and the [subText] dont has bold, [subText] need to have the attribute `bold = false` to reverse
  List<SubText>? subText; //sT
  String? anottation; //an
  String? comment; // cm
  //can be a list of references
  List<Reference>? reference; //rf
  String? footnote; //fn

  ///tag that represents the beginning of a paragraph
  ///
  ///the first letter will be bold
  bool? paragraph; //pr
}

| Name| Type| Required| Description|Values Description
| ------ | ------ | ------ | ------ | ------ 
| sq| int | yes | sequence of the data|
| T| String | yes | the text. if the text has break line, need to have \n|
| tC| String| yes| type of content| [verse, title]
| at| Json string| yes | the Attributes related to this text| [bold, italic, underline, color (int value), backgroundColor (int value), jesuswords (true or false), fontSize (add to font), highlight (used with the user data, do not include on bible database)]|
|rS| String| no| list of lexico references, flag BibleVersion hasStrong = true| 
|an| String | no| anottation of this text
|cm| String | no | commentary of this text
|rf| List String| no| List of references of this text, see **Reference**
|fn| String| no| footnotes of this text ***Not implemented yet|
|pr| bool| no| use this if is new line and need to Capitalize the first word|

## Attributes object (Json only)
 bold,
  italic,
  underline,
  color,
  backgroundColor,
  jesuswords,
  fontSize,
| Name| Type| Obs
| ------ | ------ | ------
|bold| bool| 
|italic| bool
|underline| bool
|color| int | int value of the color
|backgroundColor| int| int value of the backgound color|
|jesuswords| bool| if true, words will be red
|fontSize| int| plus to font size

## Reference object (Json only)
class Reference {
  int bookNumber;
  int chapterNumber;
  int? verseNumber;
  int? endChapterNumber;
  int? endVerseNumber;
  List<int>? verseNumbers;
}

| Name| Type| Required| Description
| ------ | ------ | ------ | ------ 
|bookNumber| int| yes| id of book| 
| chapterNumber| int | yes| numberof chapter
| verseNumber| int | no| number of verse
|endChapterNumber| int| no| number of chapter reference end
|endVerseNumber| int | no| number of verse reference end
|verseNumbers| List int| no | ***Not implemented yet