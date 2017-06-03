# Download Translations
You can find some translations under the [DST-Languages Repository](https://github.com/DST-Tools/DSTEd-Languages), feel free to download it.

# Install Translations
Download a Translation-File and insert it in your **/Languages/** Folder, which is located in your DSTEd installation.
You can select/activate installed translations with two options:
1. Change your config.json and add `"language": "de_DE"` in a new line ([Sample Config](https://github.com/DST-Tools/DSTEd/blob/master/Source/example.config.json)).
2. <s>Open DSTEd, go to the Settings and select the installed translation.</s> _(Currently not available)_

# Contribute Translations
If you want to translate DSTEd in your own language, feel free to create it!

### INFORMATION
**Don't pull the languages on the DSTEd-Repository! The translations have an seperate repository: [see HERE](https://github.com/DST-Tools/DSTEd-Languages)**

### File-Names
A Translation has the country codes as a name like `ru_RU.json`, `en_US.json` or `de_DE.json`.
Please use that format, each country can have other languages; For sample:

* Arabic (Iraq) `ar_IQ` and Arabic (Saudi Arabia) `ar_SA`
* Chinese (Hongkong) `zh_HK` or Chinese (Taiwan) `zh_TW`
* and other...

### File-Contents
A File has an header with informations and a Name-Value-Pair like this:

```json
    {
        "__LANGUAGE_INFO": {
            "name":    "NAME OF YOUR LANGUAGE",
            "author":  "THE AUTHOR",
            "version": "1.0.0"
        },

        "NAME": "VALUE"
    }
```

Following simple language File translates the Text `Anyone Here?` to `Hello World!`:
```json
    {
        "__LANGUAGE_INFO": {
            "name":    "Demo",
            "author":  "Admin",
            "version": "1.0.0"
        },

        "Anyone Here?": "Hello World!"
    }
```

A Sample:

 > console.log(I18N.__('Anyone Here?')); // The result is "Hello World!"

### Methods
If you develop DSTEd, please use the translation-methods. As Translation-Editor, you can fetch the actual strings.

```javascript
var result = I18N.__('STRING TO TRANSLATE');

/* Sample */
var original_text = 'Anyone Here?';
var translated_text = I18N.__(original_text);

console.log(original_text, '==', translated_text);
```

### HTML Attributes
```html
<!-- Translate Content of an Element -->
<element data-lang="STRING TO TRANSLATE" />

<!-- Translate Placeholder of an Element (for Input-Elements) -->
<element data-langplaceholder="STRING TO TRANSLATE" />

<!-- Translate ::before content of an Element -->
<element data-langbefore="STRING TO TRANSLATE" />

<!-- Translate ::after content of an Element -->
<element data-langafter="STRING TO TRANSLATE" />

<!-- Translate alt-Attributes of an Element (like Images) -->
<element data-langalt="STRING TO TRANSLATE" />
```

Here is a little example:
```json
<!-- Input with Placeholder -->
<input type="text" name="test" placeholder="This will be translated...." data-langplaceholder="This will be translated...." />

<!-- Image with Alt-Attribute -->
<img src="sample.png" alt="Hello World!" data-langalt="Hello World!" />

<!-- Text -->
<span data-lang="Hello World!">Hello World!</span>
```

`langbefore` and `langafter` is for CSS-Properties like `::before` and `::after`:

```css
div.test:before {
    content: attr(data-before); // The content will be translated
    color: #FF0000;
}
```
```html
<div data-before="Hello World! data-langbefore="Hello World!>
   Some Content
</div>
```

### Getting actual Strings
Only start the `I18N.bat` or `I18N.sh`; The Script will search all source files for localization and put it to an `en_US.json` file to the main folder.