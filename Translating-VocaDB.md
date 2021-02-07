Taken from: https://wiki.vocadb.net/wiki/10/translating-vocadb

## Note
We are currently not looking for translating VocaDB into additional languages with the exception of Korean. 

Updates to the existing translations, especially Japanese and Chinese are very welcome.

## Overview
Main parts of the VocaDB user interface are translatable. This guide is for you If you wish to help translating the interface into your language.

Sorry, at the moment there's some manual work involved, and you need some technical expertise. Please contact [me](http://vocadb.net/User/Profile/riipah) if you need help.

## Editing the resource files

VocaDB user interface is translated with [.resx resource files](https://msdn.microsoft.com/en-us/library/ekyft91f(v=vs.100).aspx). Most of the resources are under these folders:
[Web\App_GlobalResources](https://github.com/riipah/vocadb/tree/master/VocaDbWeb/App_GlobalResources/), 
[Web\Resources](https://github.com/riipah/vocadb/tree/master/VocaDbWeb/Resources/) and 
[Model\Resources](https://github.com/riipah/vocadb/tree/master/VocaDbModel/Resources/) (including subfolders).

Note that you only need to care about the files ending with ".resx" and no other dots in the name. For example AlbumCollectionStatusNames.resx, you **don't** need AlbumCollectionStatusNames.fi.resx or AlbumCollectionStatusNames.Designer.cs.

To edit these files you'll need a resource file editor such as [ResX Resource Manager](https://github.com/tom-englert/ResXResourceManager/releases) or [Zeta resource editor](http://zetaresourceeditor.codeplex.com/).

Editing the files can be done in one of two possible ways.

### Forking the repository on Github (preferred)

* [Fork](https://help.github.com/articles/fork-a-repo/) the [repository](https://github.com/VocaDB/vocadb) on Github.
* [Clone](https://help.github.com/articles/cloning-a-repository/) the repository to your PC.
* Copy the original resource file and name it with the culture-specific suffix. 
** For example, AlbumCollectionStatusNames.resx for German would be named AlbumCollectionStatusNames.de.resx.
* Commit your changes and send a pull request to the original repository.

### Downloading the repository (if you're not comfortable with version control)
* Download the whole [repository](https://github.com/VocaDB/vocadb/) as a .zip file from Github.
* Copy and rename the resource files as mentioned above, edit the copied files.
* Send [me](http://vocadb.net/User/Profile/riipah) the edited files somehow. I'll check and apply them.