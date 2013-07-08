#KAF structure
KAF is structured by layers. Each layer is usually the result of a particular analysis module of the chain.
Some layers has pointers to other layers' elements through the elements' ids, which is done using "span" elements. Also some layers (the more basic ones) are a prerrequisite for the processes that produce some other layers (the more advanced ones).

The remarkable layers and aspects are the following:
* [KAF Header](#kaf-header)
* [WordForms](#wordforms)
* [Terms](#terms)
* [Dependencies](#dependencies)
* [Chunks](#chunks)
* [Named entities](#nerc)
* [Coreference](#coref)
* [Features of sentiments] (#features)
* [Relations](#relations)
* [Opinions] (#opinions)


# Header <span id="kaf-header"></span>
KAF header

# Wordforms <span id="wordforms"></span>
Wordform layer

# Terms <span id="terms"></span>
Term layer
