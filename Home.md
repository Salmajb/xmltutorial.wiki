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

An XML element is everything from the element start tag to element end tag.

    < price> 29.99 </price>

An element can contain:

* text 

* attribute

* other element 

* or a mix of the above

example:

<bookstore>
   <book category="children">
      <title> HarryPotter</title>
      <author> J.K.Rowling</author>
      <year> 2005 </year>
      <price> 29.99 </price>
   </book>
   <book category="Web">
      <title> Spiderweb </title>
      <author> Erik J Ray </author>
      <year> 2003 </year>
      <price> 35.95 </price>   
   </book>
</bookstore>

In the above example:

<title>, <author>, year> and <price> text content because they contain text like 29.99

<bookstore> and <book> have element contents because they contain elements <book> has an attributes ( category="Children" )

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

Even though there are only 5 declared entities, more can be added using the document "Document Type definition". for example:, to create a new & warning: entity, you can do this :


You can also use numeric character reference to specify special characters, for example: , & # X A 9is the @ symbol.

## Displaying XML:

XML is usually used to description purposes, but there are ways to display XML data. If you dont define a specific way for the XML to be rendered, the rax XML is displayed in the browser.

One way to style XML output is to specify CSS to apply to the document using the XML- stylesheet processing instruction.

pic

There is also another more powerful way to display XML: the Extensible stylesheet language transformation(XSLT) which can be used to transform XML into other language such as HTML. This makes XML incredibily versatile.

PIC

XML Namespaces: 

XML namespace is a collection of names that can be used as element or attribute names in a XML document. The namespace qualifies element names uniquely on the web in order to avoid conflicts elements and the same name . The namespace declaration has the following syntax:

xmlns: prefix="URI"

XML schema:

It is commonly known as XML schema definition(XSD). It is used to describe and validate the structure and the content of XML data. XML schema defines the elements, attributes and data type. It is like DTD but provides more control on XML structure. As there is a confusion created between the XML standard schema W3C and the usage of the same term to describe the general language, a part of the programmers use the term  XSD to define the scheme.

## Conclusion

XML simplifies data sharing, data transport, platform changes, data availability. With XML, data can be available to all kinds of "reading machines" like people, computers, voice machines, news feeds, etc.







