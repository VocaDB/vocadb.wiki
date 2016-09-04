**Note**: The tags 2.0 feature is done, but I'm keeping the documentation here for archival purposes.

# Current status of tags
* Tag names are alphanumeric with some special characters (underscore and dash).
* Tag name is the primary key in database - most associations are done based on the tag name.
* Tags also have a surrogate identity (ID) integer key which is unique. Some associations are done based on this key.
* Tags can be references by either the tag name or surrogate ID. 
 * /Tag/Details/[tagName] or /Tag/DetailsById/[tagId].
* Because tag name is the primary key, it's not easy to change because all associations would need to be changed as well and not all of these can be handled with automatic database cascades. Generally, ORMs like NHibernate don't support changing the primary key - it's assumed to be immutable.

![](http://i.imgur.com/vZ5LmIz.png)

# Future planning: suggestion
* Add localized name fields for all tags: English, Romanized and Japanese name.
 * There should be no restrictions for characters used in these names.
* Add "URL name" for tags. This is a SEO-friendly name based on the English/Romanized name. We already have code for this in UrlFriendlyNameFactory.
* For new tags, tag name (primary key) is generated, and it will never change.
* Change all references to ID + URL name combination, where ID is constant.
 * For example, /T/123/power-metal, where tag ID is 123 and URL name is power-metal (based on the English name "power metal").
* Original tag name will still be used for database references, but will not be shown externally in any way.

# Open issues
* Should localized name be unique? Even if there is no technical requirement to make them unique, there should be no need for duplicate tag names, this would only make things complicated.
* How to generate tag name for new tags? Maybe this could be just a GUID (one problem with this: currently tag name is limited to 30 characters while a GUID is at least 32)? Or something like "generated-[ID]", where [ID] is tag ID.