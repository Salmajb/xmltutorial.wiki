# XML (Extensible Markup Language)

XML is a markup language similar to HTML, but without predefined tags to use. Instead you define your own tags designed specifically for your needs.

## Structure of XML language :

Whole structure XML and XML language built on tags- start and end tags 

XML syntax refers to the rules that determine how an application can be written.

pic1

## XML declaration:

XML declaration is not a tag. It is used for the transmission of the meta data

pic2

XML version ="version-number "encoding = "encoding-declaration" standalone= "stand alone-status "

## Attributes:

**Version**: used version XML in this document.

**Encoding**: used encoding in this document.

**Correct Design rules**: Following code items to be fulfilled

1. Document must be well formed.

1. Document must confirm to all XML syntax rules.

1. Documents must conformto sematic rules which are usually set in an XML schema or a DTD (Document type definition)

eg:

pic

A document that contains an undefined tag is invalid . For example, if we never defined the <warning> tag, the document alone wouldn't be valid.

Most browser offer a debugger that can identity poorly formed XML document.

## Entities:

Like HTML, XML offers method (called Entities) for referring to some special reserved characters (such as a greater than sign which is used for tags)

There are five of these characters that you should know:

Entity | Character | Description
---|---|---
 < | < | less than sign
 < | > | greater than sign
 & | & | Ampersand
 " | " | one double quotation mark
 ' | ' | one apostrophe(or single quotation mark)






