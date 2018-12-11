This function uses Azure Cognitive Services to translate text into the language given as query argument "to". Use "en", "fr", "es" etc.
HTML structure/tags are preserved. The text must be given as Json document:
```
{
	"text": '<p>Text do be translated</p>'
}
```
The key for consuming Azure Cognitive Services must be provided as AppSetting "TranslatorApiKey"