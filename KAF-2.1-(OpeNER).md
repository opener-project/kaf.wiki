KAF (adapted to OpeNER)
===

This documentation presents the particular KAF (Kyoto Annotation Framework) to be used within the [OpeNER](http://opener-project.github.io/) project. This version of KAF evolves for the format used in [Kyoto project](http://kyoto-project.eu/xmlgroup.iit.cnr.it/kyoto/index.html).

Rather than a data model, the aim is a layered annotation format, where several processes can add information without losing anything which is produced by any previous process. KAF provides annotation layers for basic natural language processing and is open to extensions with other annotation layers needed by specific applications, which may be standardized later on.
KAF data format has been inspired by standard specifications available in the field of Language Resources. Basic motivations for that were to ensure intra- and inter-operability and portability.

KAF is the internal format that most of the OpeNER modules read as input and generate as output.
This documentation details the structure and purpose of every layer. It may be updated and/or corrected as the project goes on.