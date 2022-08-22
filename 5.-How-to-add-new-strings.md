1. &nbsp;Create a new JSON file in the `stringtable` folder of the `language` resource.
   - The name of the file should be the same as the name of the resource or something that easily identifiers which resource the file is for.
   - The name must start with `stringtable_`
   - The file extension must be `.json`

2. &nbsp;Copy and paste the following into the file and save it.
   ```json
   {
        "STR_EXAMPLE":
        {
            "en": "Example"
        }
   }
   ```

3. &nbsp;Use the example string as a template for adding new strings.
   - The key of the string is the name of the string, this is what you will use to get the string from the localization system.
     - It's recommended to start all string keys with `STR_` to easily identify them.
     - The key must be unique, the system will throw an error if the key already exists.
     - The key will made uppercase, so `STR_EXAMPLE` and `str_example` are the same key.
   - The return of the string is a table of languages and their translations.
     - By default, the system will attempt to get the language from the player's GTA 5 language settings. If the language specific string is not found in the stringtable the system will fallback to the English string, if the English string is not found the system will return<br>`UNDEFINED KEY: <key>`.
     - Add languages to the table by adding a new key with the language code as the key and the translation as the value.
       - Languages codes:
         - `en` - English
         - `br` - Brazilian
         - `cn` - Chinese (Simplified)
         - `de` - German
         - `es` - Spanish
         - `fr` - French
         - `it` - Italian
         - `jp` - Japanese
         - `kr` - Korean
         - `mx` - Mexican
         - `pl` - Polish
         - `ru` - Russian
         - `tw` - Chinese (Traditional)
       - The language code will made uppercase, so `EN` and `en` will both work.
       - The translation can be any string, but many asian characters will not display correctly for non-asian game clients.
     - The localized strings supprot formatting, see the [**Formatting**](#formatting) section for more information.

4. &nbsp;Continue adding strings to the file until you have all the strings you need.
    - Make sure the file is valid JSON, you can use an [**online JSON validator**](https://jsonlint.com/) to check if the file is valid.
    ```json
   {
        "STR_EXAMPLE":
        {
            "en": "Example"
        },
        "STR_HELLO":
        {
            "en": "Hello",
            "br": "Olá",
            "cn": "你好",
            "de": "Hallo",
            "es": "Hola",
            "fr": "Bonjour",
            "it": "Ciao",
            "jp": "こんにちは",
            "kr": "안녕하세요",
            "mx": "Hola",
            "pl": "Cześć",
            "ru": "Привет",
            "tw": "你好"
        }
   }
   ```