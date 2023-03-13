### What is annotation?

Annotation is a feature where users can add comments about some online photos, documents, products, comments, etc.
Annotations can be hosted by same website or by external parties. 

In our study, we will be using Web Annotation Data Model. This model helps developers by providing a framework. With this, annotations can easily be shown in different platforms without loss of functionality, usage easiness and aesthetics.

### What are parts of annotation? (Some resources added)

An annotation links two pieces of information. There is one body, and one target. Body of annotation changes according to the intention of the user. Target is the thing, which you enter an information about. 

Please see the simple drawing taken from W3C web site. 

![image](https://user-images.githubusercontent.com/115422651/224698125-b9ebab07-5218-4242-aa73-ccc1ed09cbc7.png)
 
Resource: https://www.w3.org/TR/annotation-model/#:~:text=An%20Annotation%20is%20a%20rooted,have%201%20or%20more%20Targets.

Also please see the below principles. Those are directly taken from W3C. 

![image](https://user-images.githubusercontent.com/115422651/224698169-b25ba84e-ee2f-482a-b8ac-da8c7a15a4f0.png)
 

There are different annotation libraries.

This page helps to annotate large 3D images online. It is open source. https://webknossos.org/

A javascript library. http://annotatorjs.org/

Source library from W3C. https://www.w3.org/TR/annotation-model/#:~:text=An%20Annotation%20is%20a%20rooted,have%201%20or%20more%20Targets.

Doccano library. https://github.com/doccano/doccano

A very interesting project from MIT. This can show you how annotation can work to collaboratively read a document and enrich your experience and understanding. https://www.annotationstudio.org/

### How to implement?

Good place to start is to understand some terms.

We mentioned about resources that needs to be linked. IRI, International Resource Identifier, is simply a standard to understand if this is a resource or not. 
Resource has 2 types. Web Resource and External Web Resource. WR can be differentiated by IRI. If it is EWR, than you can differentiate it with IRI again. EWR can be a web page, image or video. 
Each resource has properties. Like objects in object oriented programming. And each property has its data type. It can be string or integer, or any other data type.

EXAMPLE: Basic Annotation Model
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```
Taken from: https://www.w3.org/TR/annotation-model/#:~:text=An%20Annotation%20is%20a%20rooted,have%201%20or%20more%20Targets.

During implementation, one needs a data model. This model is outlined with terms, Id, format, language, proccesingLanguague, textDirection, ltr, rtl, and auto. 

Id: The IRI that identifies the Body or Target resource.
Bodies or Targets which are External Web Resources must have exactly 1 id with the value of the resource's IRI.

Format: The format of the Web Resource's content.
The Body or Target should have exactly 1 format associated with it, but may have 0 or more. The value of the property should be the media-type of the format, following the [rfc6838] specification.

language: The language of the Web Resource's content.
The Body or Target should have exactly 1 language associated with it, but may have 0 or more, for example if the language cannot be identified or the resource contains a mix of languages.

processingLanguage: 	The language to use for text processing algorithms such as line breaking, hyphenation, which font to use, and similar.

textDirection: The overall base direction of the text in the resource. It can be left to right like English or Turkish, or right to left like Arabic, or auto. Auto means isolated. 

See the use case to better understand the data types: Beatrice records a long analysis of a patent, and publishes the audio on her website as an mp3. She then creates an Annotation with the mp3 as the body, and the PDF of the patent as the target.

Then comes the classes. It is basically general type of a resource. In our study we will use image and text. 

![image](https://user-images.githubusercontent.com/115422651/224698339-e4221e50-c2cd-4655-b7af-d28bfff9f24b.png)

Resource: https://www.w3.org/TR/annotation-model/#bodies-and-targets

Second thing is if you put a textual context into your annotation. Which you must do generally. 

If nothing is selected, system assumes it is Text class for the body. Textual body will have id, type, TextualBody and value. Other than that language and format should be added as data types as well. 

Next step is to decide the lifecycle of annotation. See the use case: Jane writes a review of a restaurant online, and wishes to be associated with that review so that her friends know that it was her review and can trust it. Her client adds her account's identity, and its own identity, to the Annotation and the appropriate timestamps for when the resources were created.

![image](https://user-images.githubusercontent.com/115422651/224698426-f0f7c99b-1357-41b9-889b-2979a14c8099.png)

In our case, accessibility will have those principles,

•	Annotation can be seen by all read authorized users of the space. 
•	Annotation can be written by all writer authorized users of the space.

Most of the time, one needs to select a part of a text or picture to annotate it. This is selector relationship. The relationship between a Specific Resource and a Selector.
There may be 0 or more selector relationships associated with a Specific Resource. Multiple Selectors should select the same content, however some Selectors will not have the same precision as others. Consuming user agents must pick one of the described segments, if they are different. 

Finally, as a selector, we will be using fragment selector. Also, in document it is advised to use fragment selector. 

The following IRIs are some of the specifications that define the semantics of fragments, and hence may be used with the conformsTo relationship. Other IRIs may also be used.

![image](https://user-images.githubusercontent.com/115422651/224698481-b3006407-b4b7-404c-bf60-b2be1a559243.png)

![image](https://user-images.githubusercontent.com/115422651/224698506-5f993806-9a9a-4336-a83a-2eea1d721c7b.png)

Source: https://www.w3.org/TR/annotation-model/#css-selector

Web resources change by time. So keeping the state of the resource will be helpful, when you made an annotation. Just the selector can be misleading in the case of a changed resource. 

Example Use Case: Britney makes a comment about a web page that changes frequently. Her client records information to allow other clients to hopefully reconstruct the original target of the annotation.

![image](https://user-images.githubusercontent.com/115422651/224698599-bd2c18d7-86bb-4031-a607-7ef8c4c6e9e3.png)

In our case, annotations will be in only one page. No more than one collection. 





