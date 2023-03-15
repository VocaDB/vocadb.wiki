Taken from: https://wiki.vocadb.net/wiki/10/translating-vocadb

## Note
We are currently not looking for translating VocaDB into additional languages with the exception of Korean. 

Updates to the existing translations, especially Japanese and Chinese are very welcome.

## Overview
Main parts of the VocaDB user interface are translatable. This guide is for you If you wish to help translating the interface into your language.

Sorry, at the moment there's some manual work involved, and you need some technical expertise.

## Editing the resource files

The VocaDB user interface is translated with [`.resx` resource files](https://msdn.microsoft.com/en-us/library/ekyft91f(v=vs.100).aspx). The files are located in a separate repository, at [vocadb-loc](https://github.com/VocaDB/vocadb-loc).

Note that you only need to care about the files ending with `.resx` and no other dots in the name; for example, `AlbumCollectionStatusNames.resx`, and **not** `AlbumCollectionStatusNames.fi.resx` or `AlbumCollectionStatusNames.Designer.cs`.

To edit these files you'll need a resource file editor such as [ResX Resource Manager](https://github.com/tom-englert/ResXResourceManager/releases) or [Zeta resource editor](http://zetaresourceeditor.codeplex.com/).

Editing the files can be done in one of two possible ways.

### Forking the repository on GitHub (preferred)

* [Fork](https://help.github.com/articles/fork-a-repo/) the [repository](https://github.com/VocaDB/vocadb-loc) on GitHub.
* [Clone](https://help.github.com/articles/cloning-a-repository/) the repository to your PC.
* Copy the original resource file and name it with the culture-specific suffix. 
** For example, AlbumCollectionStatusNames.resx for German would be named AlbumCollectionStatusNames.de.resx.
* Commit your changes and send a pull request to the original repository.

### Downloading the repository (if you're not comfortable with version control)
* Download the whole [repository](https://github.com/VocaDB/vocadb/) as a .zip file from GitHub.
* Copy and rename the resource files as mentioned above, edit the copied files.