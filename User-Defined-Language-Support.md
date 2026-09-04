Since Pineapple Notepad 0.8.2, we introduced the ability to add User Defined Language, or say, custom language highlight support. This Wiki will cover about the related usage and details.

# User Defined Language

## KSyntaxHighlighting-based UDL

Since 0.8.2, we offered the ability to apply any KSyntaxHighlighting-based User Defined Languages. You can browse all existing built-in languages offered by KSyntaxHighlighting by opening the "Select Custom Language Definition" dialog. Either from menu: "Language > Select Language...", or by double-clicking the language name on the status bar. (You'll need to uncheck "Show my custom definitions only" checkbox to show all supported languages if you are using an version older than 1.1.2)

> [!NOTE]
> For version older than 1.1.2, the menu location is "Language > User Defined Language > Apply Custom Language Definition...". You'll need to uncheck "Show my custom definitions only" checkbox to show all supported languages (it's unchecked by default for version equals or newer than 1.1.2).

<img height="600" alt="image" src="https://github.com/user-attachments/assets/561150a6-0083-45cc-84de-ba405987ddb9" />

To add your own custom language definition support, simply place the custom language syntax `.xml` file to the `syntax` folder. You can open the folder by using the "Language > User Defined Language > Open User Definition Folder..." menu. To learn about how to create your own syntax highlighting or language definition file, please read this KDE's documentation: [Working with Syntax Highlighting
](https://docs.kde.org/stable_kf6/en/kate/katepart/highlight.html).

### KSyntaxHighlighting Compatibility

Note that not all KSyntaxHighlighting features are supported for now. At the time of writing, the following KSyntaxHighlighting features are supported:

- `text-color` from theme for `text-styles`
- `bold`
- `italic`
- `underline`
- Region-based folding
- Indentation-based folding (since 1.0.0-beta1)

The following KSyntaxHighlighting features are currently not supported, some of them might be supported in future updates:

- `text-color` for `custom-styles`
- `background-color`
- `selected-text-color`, `selected-background-color`
- `strike-through`
- Spell checking information (preserved but not used, since 0.9.1)

## Lexilla-based UDL

Since version 1.1.2, we also offer the ability to quickly create a user-defined language using an existing Lexilla lexer as a base lexer and customize it. To do so, Go "Language > User Defined Language" and you will notice "New Custom Language..." and "Manage Languages...". The first one will bring up a dialog that allows you create an UDL based the lexer you choose and the details you set, the second one allows you manage all Lexilla-based languages.

Note that beside adding your UDL that way, you can also modify built-in Lexilla-based languages as well, which once saved, will override the original settings. You can always restore it to the default settings.

<img height="600" alt="image" src="https://github.com/user-attachments/assets/35f0bd1a-253b-4e37-9d6d-9054cfd91fe7" />

> [!NOTE]
> Technically KSyntaxHighlighting-based UDL is also Lexilla-based (we created an adaptor lexer for Lexilla to make use of KSyntaxHighlighting), but we won't allow you modify KSyntaxHighlighting-based languages, thus you won't see any KSyntaxHighlighting-based languages in the "Manage Languages..." dialog. For KSyntaxHighlighting-based UDL, please consider the XML files are the only source of trust.