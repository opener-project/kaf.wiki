KAF is structured by layers. Each layer is usually the result of a particular analysis module of the chain.
Some layers has pointers to other layers' elements through the elements' ids, which is done using "span" elements. Also some layers (the more basic ones) are a prerrequisite for the processes that produce some other layers (the more advanced ones).

The remarkable layers and elements are the following:

1. [KAF root element](#root)
2. [KAF Header](#kaf-header)
3. [WordForms](#wordforms)
4. [Terms](#terms)
    1. [Part-of-Speech codes](#pos)
    + [Sentiment features](#senti)
    + [External references](#ext-ref)
    + [Compound terms](#compound)
    + [Multiword terms](#multiword)
    + [Examples of term annotation](#examples-terms)
5. [Dependencies](#dependencies)
6. [Chunks](#chunks)
7. [Named entities](#nerc)
8. [Coreference](#coref)
9. [Features of sentiments] (#features)
10. [Relations](#relations)
11. [Opinions] (#opinions)

![KAF diagram](https://raw.github.com/opener-project/kaf/master/kaf-21.png)
[KAF diagram](https://raw.github.com/opener-project/kaf/master/kaf-21.png)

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
After the tokenization step, all word forms are annotated within the <text> element, and each form is enclosed by a <wf> element. These elements have the following attributes:

* wid: the id for the word form (unique in the file).
* sent (optional): sentence id of the token
* para (optional): paragraph id 
* page (optional): page id
* offset (optional): The offset (in characters) of the original word form
* length (optional): The length (in characters) of the original word form
* xpath (optional): in case of source xml files, the xpath expression identifying the original word form

Examples of word level annotations: 
>     <text>
>       <wf wid="w1" offset="0" length="4" sent="1" para="1">John</wf>
>       <wf wid="w2" offset="5" length="6" sent="1" para="1">taught</wf>
>       <wf wid="w3" offset="12" length="11" sent="1" para="1">mathematics</wf>
>       <wf wid="w4" offset="24" length="2" sent="1" para="1">20</wf>
>       <wf wid="w5" offset="27" length="7" sent="1" para="1">minutes</wf>
>       <wf wid="w6" offset="35" length="5" sent="1" para="1">every</wf>
>       <wf wid="w7" offset="41" length="6" sent="1" para="1">Monday</wf>
>       <wf wid="w8" offset="48" length="2" sent="1" para="1">in</wf>
>       <wf wid="w9" offset="51" length="3" sent="1" para="1">New</wf>
>       <wf wid="w10" offset="55" length="3" sent="1" para="1">York</wf>
>       <wf wid="w11" offset="59" length="1" sent="1" para="1">.</wf>
>     </text>


# Terms <span id="terms"></span>
Terms refer to previous word forms (and groups multi-words) and attach lemma, part of speech, synset and name entity information.
<term> elements have the following attributes:
*	tid: unique identifier, starting with `t´
*	type: type of the term . Currently, 2 values are possible: 
    * 	open: open class word
    *	close: closed class word
* lemma: lemma of the term
* pos: part of speech (Section 3.4.1).
    * common noun (N)
    * proper noun (R)
    * adjective (G)
    * verb (V)
    * preposition (P)
    * adverb (A)
    * conjunction (C)
    * determiner (D)
    * other (O)
* morphofeat (optional): morphosyntactic feature encoded as a single attribute.
* head: if the term is a compound, the id of the head component (Section 3.4.4).
* case (optional): declension case of the term.

`<term>` elements have the following sub-element:
* span: this element spans the target word. Target elements are used to refer to the target word, using word ids (wid). If the term is a multiword, multiple target elements are used.

## Part-of-speech codes <span id="pos"></span>
The pos attribute must consist of one single letter from the following set:
<table>
<tr>
<td> N	</td><td> common noun <td> V </td><td> verb </td>
</tr>
<tr>
<td>R </td><td>	proper noun </td><td>	P </td><td>	preposition</td>
</tr>
<tr>
<td>Q</td><td>	Pronoun	  </td><td>      A</td><td>	adverb</td>
</tr>
<tr>
<td>D	</td><td>Determiner</td><td>	C	</td><td>conjunction</td>
</tr>
<tr>
<td>G</td><td>	Adjective</td><td>	O</td><td>	other</td>
</tr>
</table>


## Sentiment features <span id="senti"></span>

The term layer represents sentiment information which is context-independent and that can be found in a sentiment lexicon. It is related to concepts expressed by words/ terms (e.g. beautiful) or multi-word expressions (e. g. out of order). We provide possibilities to store sentiment information at word level and at sense/synset level. In the latter case, the sentiment information is included in the “external_reference” section and a WSD process may identify the correct sense with its sentiment information. The extension contains the following information categories.

`<sentiment>` elements have the following sub-element:
* Resource: identifier and reference to an external sentiment resource 
* Polarity: Refers to the property of a word to express positive, negative or no sentiment. These values are possible: 
    * Positive
    * Negative
    * Neutral
    * Or numerical value on a numerical scale
* Strength: refers to the strength of the polarity
    * Weak
    * Average
    * Strong
    * Or Numerical value
* Subjectivity: refers to the property of a words to express an opionion (or not)
    * Subjective/Objective
    * Factual/opinionated
* Sentiment_semantic_type: refers to a sentiment-related semantic type
    * Aesthetics_evaluation
    * Moral_judgment
    * Emotion
    * etc
* Sentiment modifier: refers to words which modify  the polarity of another word
    * Intensifier/weakener polarity shifter
* Sentiment_marker: refers to words which themselves do not carry polarity, but are kind of vehicles of it
    * Find, think, in my opinion, according to....
* Sentiment_product_feature: refers to a domain; mainly used in feature-based sentiment analysis
    * Values are related to specific domain. For the tourist domain, for example, staff, cleanliness, beds, bathroom, transportation, location, etc.. 

### Example 

**Beautiful**	
polarity = positive; 
strength=average;
subjectivity=subjective;
sentiment_semantic_type=aesthetics_evaluation;
sentiment_modifier=””;
sentiment_product_feature=general;

**Valley**		
polarity=negative;
strength=average;
subjectivity=factual;
sentiment_semantic_type=””; 
sentiment_modifier=””;
sentiment_product_feature=beds;

**Very**
polarity=””;
strength=””;
subjectivity=””;
sentiment_semantic_type=””;
sentiment_modifier=”intensifier”; 
sentiment_product_feature=””


### KAF Example 

>     <term tid="t2" lemma="nice" pos="G” type="open">
>       <sentiment resource="VUA_polarityLexicon_word" polarity="positive" strength="average" 
>           subjectivity="subjective"
>           sentiment_semanrtic_type="behaviour/trait"
>           sentiment_product_feature="" />
>       <span>
>         <id>w2</id>
>       </span>
>       <externalReferences/>
>     </term>

>     <term tid="t5" lemma="warm" pos="G" type="open">
>       <sentiment/>
>       <span> <id>w5</id></span>
>       <externalReferences>
>         <externalRef resource="WN-ENG" ref="c_1009" conf="0.38">
>           <sentiment resource="VUA_polarityLexicon_synset" polarity="positive" strength="average" 
>              subjectivity="subjective"
>              sentiment_semanrtic_type="behaviour/traitEvaluation" 
>              sentiment_feature="" />
>         </externalRef>
>         <externalRef resource="WN-ENG" ref="c_1008" conf="0.31">
>           <sentiment resource="VUA_polarityLexicon_synset" polarity="positive" strength="average" 
>              subjectivity="objective"
>              sentiment_semanrtic_type="temperature" sentiment_product_feature=""/>
>         </externalRef>
>       </externalReferences>
>     </term>

## External References <span id="ext-ref"></span>
The optional `<externalReferences>` element is used to associate terms to external lexical or semantic resources, such as elements of a Knowledge base: semantic lexicon  (like WordNet) or an ontology. It consists of several <externalRef> elements, one per association.
The `<externalRef>` elements may be nested, meaning that each externalRef refines the relation expressed by the parent element.

<externalRef> elements have the following attributes:

* resource (required): indicates the identifier of the resource referred to with the following format: “resource_language_version”
i.e. wn_en_15, wn_it_30, wn_de_18
* reference (required): code of the referred element. For example, If the element is a synset of some version of WordNet, it follows the pattern:
[0-9]+-[nvars]
i.e. 2345-n, 662345-v, …
which is a string composed by two fields separated by a dash. The two fields are the following: 
* Synset identifier composed by digits. 
* POS character: 
    * n	noun 
    * v	verb 
    * a	adjective 
    * r	adverb 
Examples of valid patterns are: “12345678-n”, “017403-v”, etc.
* reftype (optional): indicates the kind of relation the externalRef is expressing. reftype attribute is dependent on the kind on the external reference. For Wordnet it may have  values like ’sc_DomainOf’, ’sc_SubclassOf’, etc. An empty reftype would indicate a direct relationship.
* status (optional): indicates the status of the relationship.
* source (optional): the name of the process which created the external reference.
* confidence (optional): a floating number between 0 and 1. Indicates the confidence weight of the association.

## Compound Terms <span id="compound"></span>
Compound terms can be represented in KAF by including `<component>` elements within `<term>` elements. For example, the Dutch term landbouwbeleid (English: agriculture policy) would look like this:

>     <term tid="t7" head="t7.1" lemma="landbouwbeleid" pos="N" type="open">
>       <span><target id="w7"/></span>
>       <component id="t7.1" lemma="landbouw" pos="N">
>         <externalReferences>...</externalReferences>
>       </component>
>       <component id="t7.2" lemma="beleid" pos="N">
>         <externalReferences>...</externalReferences>
>       </component>
>       <externalReferences>...</externalReferences>
>     </term>

The `<component>` elements have the following attributes:

* id: unique identifier 
* lemma: lemma of the term 
* pos: part of speech 
* case: declension case (apparently optional) 

Components of compound terms should all have the term identifier of the whole word before the full stop, and an integer after it, increasing in linear order.

## Multiword Terms <span id="multiword"></span>
Multiword terms can be represented in KAF by including more than one `<target>` element within `<term>` elements. As the compound terms, multiwords have `<component>` elements.

For example, two terms “Prime” and “Minister”, before the analysis, are showed below:
Example 
>     <term tid="t5" lemma="Prime" pos="N" type="open">
>       <span>
>        <target id="w5"/>
>       </span>
>       <externalReferences>...</externalReferences>
>     </term>
>     <term tid="t6" lemma="Minister" pos="N" type="open">
>       <span>
>         <target id="w6"/>
>       </span>
>       <externalReferences>...</externalReferences>
>     </term>


After the multiword analysis, they become:

>     <term tid="t5" lemma="Prime_Minister" pos="N" head=”t5.2” type="open">
>       <span>
>         <target id="w5"/>
>         <target id="w6"/>
>       </span>
>       <component id=”t5.1” lemma =”Prime”>
>         <externalReferences>...</externalReferences>
>       </component>
>       <component id=”t5.2” lemma =”Minister”/>
>         <externalReferences>...</externalReferences>
>       </component>
>       <externalReferences>...</externalReferences>
>     </term>


All the layers referring to t4 and t5 will be updated. 

The `<component>` elements have the following attributes:

* id: unique identifier 
* lemma: lemma of the term 
* pos: part of speech 
* case: declension case (apparently optional) 

Components of multiword terms should all have the term identifier of the whole word before the full stop, and an integer after it, increasing in linear order.

## Examples of term annotation <span id="examples-terms"></span>
>     <terms>
>       <term tid="t1" lemma="John" pos="R">
>         <span><target id="w1"/></span>
>       </term>
>  
>       <term tid="t2" type="open"  lemma="teach" pos="V">
>         <span><target id="w2"/></span>
>         <externalReferences>
>           <externalRef resource="WN-1.7" reference="eng-17-00861095-v" confidence="0.80">
>               <externalRef resource="ontology" reference="Teach" reftype="SubClassOf">
>               <externalRef resource="ontology" reference="Human" reftype="agent"/>
>               <externalRef resource="ontology" reference="Human" reftype="patient"/>
>             </externalRef>
>           </externalRef>
>           <externalRef resource="WN-1.7" reference="eng-17-00859568-v" confidence="0.20"/>
>           <externalRef resource="WN-1.7" reference="eng-17-00859568-v" confidence="0.20"/>
>         </externalReferences>
>       </term>

>       <term tid="t3" type="open"  lemma="mathematics" pos="N">
>         <span><target id="w3"/></span>
>         <externalReferences>
>           <externalRef resource="WN-1.7" reference="eng-17-04597590-n" confidence=“0.99”/>
>         </externalReferences>
>       </term>

>       <term tid="t4" lemma="20" pos="N">
>         <span><target id="w4"/></span>
>       </term>
>       <term tid="t5" type="open" lemma="minute" pos="N">
>         <span><target id="w5"/></span>
>       </term>
>  
>       <term tid="t5" type="close" lemma="every" pos="D">
>         <span><target id="w6"/></span>
>       </term>

>       <term tid="t6" lemma="Monday" pos="N">
>         <span><target id="w7"/></span>
>         <externalReferences>
>           <externalRef resource="WN-1.7" reference="eng-17-12557842-n" confidence=“0.99”/>
>         </externalReferences>
>       </term>

>       <term tid="t7" type="close" lemma="in" pos="P">
>         <span><target id="w8"/></span>
>       </term>

>       <term tid="t8" lemma="New_York" pos="R">
>         <span>
>           <target id="w9"/>
>           <target id="w10"/>
>         </span>
>       </term>
>     </terms>

