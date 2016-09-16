# Terms
* **Entry:** an entity in the system: artist, album, song, tag, etc.
* **Primary name:** the name that will be shown in the page title and listings for a particular entry. Primary name may be translated into multiple languages and can be used for sorting. An entry must have a primary name in at least one language.
* **Original language:** language in which the entry was originally published. For example, if the song title was originally in Japanese, the original language is Japanese (or non-English). Neutral things such as tags may not have an original language at all. It's also possible that the original name is a mix of multiple languages, so that there's more than one original language.
* **Original name:** primary name in the original language.
* **Content language selection:** language in which the content (entry title or description) is provided. Either non-English, Romanized, English or Unspecified.
* **Content language preference:** user's preferred language selection. 
 * The main difference between content language selection and preference is that some name has to be provided for all content language preferences, but it's not mandatory to provide the primary name in all possible content language selections. The missing names are substituted from the closest match. For example, user requesting to display names in English will be shown English name if possible, secondary Romanized and finally Non-English.
* **Alias:** all names other than the primary name. In addition to alternate names, this may include additional translations of the primary name. Aliases are always optional.
* **Natural language:** language spoken or written by people. For example Japanese or English.

# Current state
Content such as entry titles and descriptions can be translated into 3 options provided by the content language selection: Non-English, Romanized and English. Aliases (including additional translations) use the Unspecified language option and can never be shown as the page title, listings or used for sorting. User can set their content language preference to one of these language options.

For more detailed explanation, see the blog posts: [names and translations on VocaDB](http://blog.vocadb.net/names-and-translations-on-vocadb/) and [VocaDB translations system](http://blog.vocadb.net/vocadb-translations-system/).

# Issues with the current system
* Only one Non-English translation can be added.
* Natural language of the Non-English name is unspecified: it can be Japanese, Chinese, Spanish, etc.
 * Entries with no original language (such as tags) or multiple original languages (when the name is a mix of multiple languages) are especially problematic because there is no fair way of choosing the original language.
* User cannot choose to display only Japanese names or Chinese names (that may be either original or translation).
* It's not possible to differentiate additional translations of the primary name (for example Russian translation) from aliases (for example an alternate Japanese name).

# Goals for the new version
1. Primary name can be translated into any natural language. Romanized name can still be provided as well. For example, if Japanese is the original language, the name could be translated into English, Chinese and Russian. Translations of the primary name would be shown separately from the actual aliases. 

2. Users can choose any natural language (for example Japanese or Chinese) as their content language preference. Translation in user's preferred language would be shown first, then romanized and original names, followed by the list of aliases. Other translations would be hidden by default (user would not see for example the Russian translation unless they set their content language preference to Russian). Additionally, "original" and "Romanized" are supported as possible content language preferences, where "original" is the default. When translation for the user's preferred language is not available it's substituted with the "closest" match (for example, chosen language -> Romanized -> Original).

3. User's language preference is shown in listings and can be used for sorting.

# Requirements and challenges
The new translations system needs to support the new use cases while keeping the simplicity and performance of the current system. Simplicity means that the editor should be asked to enter the information that is necessary, but nothing more. Additionally, the system must be able to guide the editor to avoid mistakes whenever possible.

The main technical challenge for performance is that because the number of possible languages is variable and not fixed, the names can no longer be inlined and need to be joined from the names table. It's not possible to make sure that there will be a match for any arbitrary language, so name substitution will become more difficult.

Related tasks: #199 and #10