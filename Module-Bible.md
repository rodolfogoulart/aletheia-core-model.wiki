The Bible Module Schema 

  int id;
  String? language;
  String versionName;
  String versionAbrev;
  String? copyright;
  bool? hasStrong;

## Table BibleVersion
| Column| Type| Required| Description
| ------ | ------ | ------ | ------ 
| id| int | yes |
| language| String | no | if not informed, deafalt = "pr-br"
| versionName | String | yes | Version name of the bible
| versionAbrev | String | yes | Version abreviation
| copyright| String | no | copyright informed of the bible
| hasStrong | bool | no | inform if this version has Strong Reference associated

