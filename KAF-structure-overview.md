#KAF structure
KAF is structured by layers. Each layer is usually the result of a particular analysis module of the chain.
Some layers has pointers to other layers' elements through the elements' ids, which is done using "span" elements. Also some layers (the more basic ones) are a prerrequisite for the processes that produce some other layers (the more advanced ones).

The remarkable layers and elements are the following:

1. [KAF root element](#root)
2. [KAF Header](#kaf-header)
3. [WordForms](#wordforms)
4. [Terms](#terms)
5. [Dependencies](#dependencies)
6. [Chunks](#chunks)
7. [Named entities](#nerc)
8. [Coreference](#coref)
9. [Features of sentiments] (#features)
10. [Relations](#relations)
11. [Opinions] (#opinions)


# Kaf root element <span id="root"></span>

All KAF documents have a root element <KAF> which has the following attributes: 
* xml:lang: language identifier .
* version: the version of KAF. For opener, we will use version “v1.opener”

Example:

>     <KAF xml:lang="en" version=”v1.opener”>
>      <!--- ... --->
>     </KAF> 


# KAF Header <span id="kaf-header"></span>

KAF documents may have a header for describing information about the document, such as its original name, URI or a list of the linguistic processors which generated the KAF document. The KAF header is represented within the <kafHeader> element, which is optional but highly recommended. The header element has three sub-elements:

## fileDesc element

<fileDesc> is an empty element containing information about the computer document itself. It has the following attributes:
title: the title of the document (optional).
* author (optional): the author of the document.
* title (optional): the title of the document
* creationtime (optional): when the document was created, in ISO 8601.
* filename (optional): the original file name.
* filetype (optional): the original format (PDF, HTML, DOC, etc).
* pages (optional): number of pages of the original document.

Example:
>     <fileDesc title="3.2012" author="casa400" filename="residence_hostal" filetype="PDF" pages="19" />

## public element
<public> is an empty element which stores public information about the document, such as its URI. It has the following attributes:

* publicId: a public identifier (for instance, the number inserted by the capture server) (optional). 
* uri (optional): a public URI of the document.

Example:

>     <public publicId="3.3012" uri="http://casa400.com/docs/residence.pdf" />

## Linguistic Processors

The header also stores the information about which linguistic processors produced the KAF document, described under <linguisticProcessors> elements. There can be several <linguisticProcessors> elements, one per KAF layer. KAF layers correspond to the top-level elements of the documents, such as “text”, “terms”, “deps” etc.
Each <linguisticProcessors> element contains one or several <lp> elements, each one describing one specific linguistic processor. <lp> elements have the following attributes:

* name: the name of the processor 
* version: processor’s version 
* timestamp: a timestamp, denoting the date/time at which the processor was launched. The timestamp follows the XML Schema xs:dateTime type . 

Example:

>      <linguisticProcessors layer="text">
>        <lp name="Freeling" version="2.1" timestamp="2012-06-25T10:05:00Z"/>
>      </linguisticProcessors>
>      <linguisticProcessors layer="terms">
>       <lp name="Freeling" version="2.1" timestamp="2012-06-25T10:10:19Z"/>
>       <lp name="ukb" version="0.1.2" timestamp="2012-06-25T16:10:19Z"/>
>     </linguisticProcessors>
>     <linguisticProcessors layer="namedEntities">
>       <lp name="Standfort_NE" version="0.1" timestamp="200120626_00:10:19Z"/>
>       <lp name="kybot_NE" version="0.1" timestamp="200120626_00:10:19Z"/>
>     </linguisticProcessors>

## Header example
Full example of a KAF header:

>     <kafHeader>
>       <fileDesc title="3.3012" author="casa400" filename="residence_hostal" filetype="PDF" pages="19"/>
>       <public publicId="3.3012"
>               uri="http://casa400.com/docs/residence.pdf" />
>       <linguisticProcessors layer="text">
>         <lp name="Freeling" version="2.1" timestamp="2012-06-25T10:05:00Z"/> 
>        </linguisticProcessors>
>        <linguisticProcessors layer="terms"> 
>          <lp name="Freeling" version="2.1" timestamp="2009-06-25T10:10:19Z"/> 
>          <lp name="ukb" version="0.1.2" timestamp="2012-06-25T16:10:19Z"/>
>        </linguisticProcessors> 
>        <linguisticProcessors layer="namedEntities">
>          <lp name="kybot_NE" version="0.1" timestamp="2012-06-26T00:10:19Z"/>       
>        </linguisticProcessors> 
>     </kafHeader> 


# Wordforms <span id="wordforms"></span>
Wordform layer

# Terms <span id="terms"></span>
Term layer
