NOTE: Do not confuse with [content translations](https://github.com/VocaDB/vocadb/wiki/VocaDB-content-translations-2.0)!

If you know multiple languages, you can contribute to VocaDB by translating user interfaces.

## Install GitHub Desktop
See [Installing and authenticating to GitHub Desktop](https://docs.github.com/en/free-pro-team@latest/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop).

## Clone and fork the repository from GitHub
See [Cloning and forking repositories from GitHub Desktop](https://docs.github.com/en/free-pro-team@latest/desktop/contributing-and-collaborating-using-github-desktop/cloning-and-forking-repositories-from-github-desktop).

## Install Visual Studio
You need to install Visual Studio on your PC to edit resources files. If you want to edit resources files without Visual Studio, see [Translating VocaDB](https://wiki.vocadb.net/wiki/10/translating-vocadb).
1. [Download Visual Studio](https://visualstudio.microsoft.com/downloads/). (free Community version is enough).
1. Install the Visual Studio installer.
1. Choose the "ASP.NET and web development" workload.
1. [Set up the development environment](https://github.com/VocaDB/vocadb/wiki/VocaDB-development-environment) (optional).
1. Congratulations! You can now start coding.

## Edit resources files
The translation files are located in [VocaDbWeb.Resources](https://github.com/VocaDB/vocadb/tree/master/VocaDbWeb.Resources).

For example, assuming that you want to translate user interfaces on the venue details page into Japanese. There is a file named `DetailsStrings.resx` in the [VocaDbWeb.Resources/Resources/Views/Venue](https://github.com/VocaDB/vocadb/tree/master/VocaDbWeb.Resources/Resources/Views/Venue) folder, which contains English strings. It is defined as below:

|Name|Value|Comment|
|---|---|---|
|Address|Address||
|Aliases|Aliases||
|Country|Country/Region||
|Venue|Venue||

1. Create a resources file named `DetailsStrings.ja.resx` (e.g. `de` for German, `ja` for Japanese, `ru` for Russian, `zh` for Chinese, etc.) in the same folder as `DetailsStrings.resx`. If you're not sure which language code to use, see the list of [ISO 639.1 Language Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).
1. Open the created file with `Managed Resources Editor`. Just double click the file in Solution Explorer.
1. Add name and value pairs. The name needs to correspond to the one that is specified in `DetailsStrings.resx`.

The outcome looks like this:

|Name|Value|Comment|
|---|---|---|
|Address|住所||
|Aliases|別名||
|Country|国/地域||
|Venue|会場||

## Create a pull request
See [Creating a pull request](https://docs.github.com/en/free-pro-team@latest/desktop/contributing-and-collaborating-using-github-desktop/creating-an-issue-or-pull-request#creating-a-pull-request).

## See also
[Translating VocaDB](https://wiki.vocadb.net/wiki/10/translating-vocadb)