# Welcome to the Aletheia Bible Documentation wiki!

This Wiki describe the database of Aletheia Bible. 
You can use this to create modules. By WebScrapper or by database conversion, see [mybible.zone documentation](https://mybible.zone/en/doers/) or [this repository of mybible database](https://www.ph4.org/b4_1.php?l=pt)

Aletheia Bible developed using Flutter and uses [_**SQLITE**_](https://pub.dev/packages/sqflite) as database. So you can create modules direct using SQLITE with the proper squema.

# You can find the path of the database on:

* Windows
  ```
  %AppData%\Roaming\com.i53\Aletheia Bible Study
  ```
or
* Windows (Install from Microsoft Store)
  ```
  %userprofile%\AppData\Local\Packages
  ```
  * Look to a file that contain the name "15732i53Project.BibleAletheia_", enter the folder, inside look for "AppData\Roaming\com.i53\Aletheia Bible Study"
    * In case you not see the directory, look at this [tutorial](https://www.lifewire.com/find-and-use-the-appdata-folder-in-windows-4771752)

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

***


## CHAT-GPT Feactures
* The app has a feacture that make use of OpenAI
  * You can use to get the **Context** of some word selected
  * You can use to get the **Exegesis** of the verse selected
> [!IMPORTANT]
> The CHAT-GPT is a external service, so you need to signup on [OpenAI](https://platform.openai.com/) and add a [Key](https://platform.openai.com/api-keys), after this you can go to **Configure** on the app and add the Key.

## Google Cloud Natural Language Features
* The app has a feacture that make use of *Google Cloud Services*, more precise the [Cloud Natural Language](https://cloud.google.com/natural-language)
> [!IMPORTANT]
> You need to signup on [Google Cloud Services](https://console.cloud.google.com/apis/dashboard), add a [billing](https://console.cloud.google.com/billing/) to your account, and enable [Cloud Natural Language](https://console.cloud.google.com/apis/api/language.googleapis.com), add [credential](https://console.cloud.google.com/apis/credentials), export the json Key and go to the app on **Configure* and add the Json credencial to Google Cloud Service

*Look at this steps from Google Tutorial*

> To get metadata for a service account key:
> In the Google Cloud console, go to the Service accounts page.
> [Go to Service accounts](https://console.cloud.google.com/iam-admin/serviceaccounts)
> Select a project. Show me.
> On the Service accounts page, click the email address of the service account whose keys you want to list.
> Click Keys. The Google Cloud console displays a list of keys for the service account, including metadata for each key.