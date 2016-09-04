# Definitions
* Primary name: the name that will be shown in the page title and listings for a particular entry. Primary name may be translated into multiple languages and can be used for sorting. An entry must have a primary name in at least one language.
* Original language: language in which the entry was originally published. For example, if the song title was originally in Japanese, the original language is Japanese (or non-English). Neutral things such as tags may not have an original language at all.
* Original name: primary name in the original language.
* Content language selection: language in which the content (entry title or description) is provided. Either non-English, Romanized, English or Unspecified.
* Content language preference: user's preferred language selection. 
 * The main difference between content language selection and preference is that it's not mandatory to provide the primary name in all possible content language selections. The missing names are substituted from the closest match. For example, user requesting to display names in English will be shown English name if possible, secondary Romanized and finally Non-English.
* Alias: all names other than the primary name. In addition to alternate names, this may include additional translations of the primary name. Aliases are always optional.

# Current state
Content such as entry titles and descriptions can be translated into the 3 options provided by the content language selection: Non-English, Romanized and English. Aliases (including additional translations) use the Unspecified language option and can never be shown as the page title or in listings. 

For more detailed explanation, see the blog posts: [names and translations on VocaDB](http://blog.vocadb.net/names-and-translations-on-vocadb/) and [http://blog.vocadb.net/vocadb-translations-system/](VocaDB translations system).

# Issues
* Only one Non-English translation can be added.
* Non-English can be any language other than English: Japanese, Chinese, Spanish, etc. User cannot choose to display only Japanese names or Chinese names (that may be either original or translation).
* It's not possible to differentiate additional translations of the primary name (for example Russian translation) from aliases (for example an alternate Japanese name).

# Goals for the new version
Users should be able to choose any natural language as their content language preference.

# Requirements