# Welcome to the Aletheia Bible Documentation wiki!

This Wiki describe the database of Aletheia Bible. 
You can use this to create modules. By WebScrapper or by database conversion, see [mybible.zone documentation](https://mybible.zone/en/doers/) or [this repository of mybible database](https://www.ph4.org/b4_1.php?l=pt)

Aletheia Bible developed using Flutter and uses [_**SQLITE**_](https://pub.dev/packages/sqflite) as database. So you can create modules direct using SQLITE with the proper squema.

You can find the path of the database on:

* Windows
  ```
  %AppData%\Roaming\com.i53\Aletheia Bible Study
  ```

The modules are divided by:
* [Bible](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Bible)
  * `Contain the versions, books and the bible content`
* [Commentary](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Commentary)
  * `Store the commentary for the verse or chapter`
* [Dictionary](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Dictionary)
  * `Store the dictionary for the words, can be bible dictionaries or language`
* [Lexico](https://github.com/rodolfogoulart/aletheia-core-model/wiki/Module-Lexico)
  * `Store the Lexico dictionary`
* NLP 
  * `NLP stands for Natural Language Processing, store the Text Analysis`
* User 
  * `To Store user data, like comments, notes, configuration, ...`