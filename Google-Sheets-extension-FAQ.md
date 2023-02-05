* [How to open an online dictionary when clicking **words in bold**?](#how-to-open-online-dictionary)
* [How to open an offline dictionary when clicking **words in bold**?](#how-to-open-offline-dictionary)
* [Data in a spreadsheet was corrupted by the add-on due to a bug](#data-corruption)
* [Can I undo changes made in a spreadsheet by the add-on?](#undo-changes)
* [Can I delete some rows in Vocabulary spreadsheet? Won't it break the algorithm?](#delete-rows)
* [Can a spreadsheet contain some sheets without vocabulary? How to prevent them from being handled by the add-on?](#hide-sheets)
* [I didn't find an answer to my question on this page](#how-to-raise-an-issue)

<a name="how-to-open-online-dictionary"/>

### How to open an online dictionary when clicking **words in bold**?
When repeating your regular email with vocabulary you might forget meanings of some words (especially if this is you first iteration). The extension allows you to open an online dictionary page.
1. Open your Google Sheet with vocabulary.  
2. Right mouse button click on D1 cell (**URL** header) -> Insert note.
3. Insert, for example, _https://dictionary.cambridge.org/dictionary/english/%s_ for Cambridge Dictionary (where **%s** is a placeholder for target word).  
![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/google-sheets-faq-4.jpg)  
4. Now, when you click on word in bold in an email, Cambridge Dictionary will be opened.

Sometimes, you would like to open different words in different dictionaries. For this purpose, you can just fill the value in URL column.  
![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/google-sheets-faq-5.jpg)  
Now if you click on ![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/link-symbol.png) symbol in an email and the link will be opened.

<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/google-sheets-faq-1.jpg" width="400" />
<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/google-sheets-faq-2.jpg" width="400" />

<a name="how-to-open-offline-dictionary"/>

### How to open an offline dictionary when clicking **words in bold**?
Sometimes there might be no Internet on your phone when you decided to repeat your vocabulary.
1. Install [one of these offline dictionaries for Android](https://play.google.com/store/apps/dev?id=7909003501452794484).
2. Set the URL template to _https://en.wiktionary.org/wiki/%s_ (for English).  
![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/google-sheets-faq-4.jpg)  

Now you can click the **word in bold** and it will be opened in [offline English dictionary](https://play.google.com/store/apps/details?id=livio.pack.lang.en_US).

<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/google-sheets-faq-1.jpg" width="400" />
<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/google-sheets-faq-3.jpg" width="400" />

<a name="data-corruption"/>

### Data in a spreadsheet was corrupted by the add-on due to a bug
This is a likely case, since the add-on might contain bugs like any other software. Fortunately, Google Sheets store document's change history. If something has been messed up, [you can restore your data](https://support.google.com/docs/answer/190843?co=GENIE.Platform%3DDesktop&hl=en#zippy=%2Crestore-an-earlier-version). Also please don't forget to [create a new issue](https://bitbucket.org/fertkir/vocabulary-90/issues) for the add-on.

<a name="undo-changes"/>

### Can I undo changes made in a spreadsheet by the add-on?
Like in the previous paragraph: yes, [you can](https://support.google.com/docs/answer/190843?co=GENIE.Platform%3DDesktop&hl=en#zippy=%2Crestore-an-earlier-version).

<a name="delete-rows"/>

### Can I delete some rows in Vocabulary spreadsheet? Won't it break the algorithm?
If you've decided that you don't want some sentences to be sent (if you've added them twice, for instance), you can safely delete them from the spreadsheet. This won't break the algorithm.

<a name="hide-sheets"/>

### Can a spreadsheet contain some sheets without vocabulary? How to prevent them from being handled by the add-on?
You can hide a sheet. Hidden sheets aren't handled by the add-on.

<a name="how-to-raise-an-issue"/>

### I didn't find an answer to my question on this page
Please [create an issue](https://github.com/fertkir/vocabulary90/issues) which describes your problem.