The study design is a bundle of information that is used to define a specific type of investigation. It provides answers to the following questions. What material is suitable for this type of investigation? Which assays are carried out? What kinds of data are collected? Therefore, a detailed study design lies at the heart of every extension.

[[/Networkgraphs_FrDentStat/StudyDesign_FrDentStat.jpg]]

### Protocol
According to the OBI ontology, a protocol is defined as follows:
>“A plan specification which has sufficient level of detail and quantitative information to communicate it between investigation agents, so that different investigation agents will reliably be able to independently reproduce the process.”

In case of FrDentStat, the FreiburgDentalStatusDataEntryForm is regarded as protocol. Together with the other information summarized in the study design, researchers should be able to reliably reproduce the data collection process.

### Assay specifications
In the OBI ontology, assays are understood as the smallest units of scientific analysis. Thus, the documentation of a dental pathology is an assay. In fact, assays are part of the study design execution and not part of the study design. The study design just contains several instances of the class 'Investigation assay specification’. The assay specifications relate to the graphics from Herrmann _et al._ 1990 and Schultz 1988 which describe in greater detail how the dental pathologies should be scored.

### Specimen collection objectives
In general, a specimen collection objective just advises the researcher to obtain material which is a potential input for the respective assay, i. e. a potential specimen (see [data collection](https://github.com/RDFBones/FrDentStat/wiki/Data-collection)). Thus, it does not define a specific specimen collection procedure. On the contrary, there may be several different specimen collection procedures which may satisfy the same specimen collection objective.

But what exactly is a "potential specimen"? In case of Periodontitis and Periodontosis, a human tooth and its respective tooth socket in the jaw must be preserved so that the degree of Periodontitis or Periodontosis is determinable. The input of the specimen collection process is thus restricted to human teeth and corresponding tooth sockets. In this way, the specimen collection process defined in the FrDentStat ontology fulfills the corresponding specimen collection objective. See [specimen collection](https://github.com/RDFBones/FrDentStat/wiki/Specimen-collection) for further information.

### Skeletal material requirements
While the restrictions on the input of the specimen collection process determine which skeletal elements are potential specimen, for example a set of tooth and tooth socket in the case of Periodontosis and Periodontitis, the skeletal material requirements specify in which state the skeletal elements should be preserved. In the [skeletal inventories](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories), two kinds of states of skeletal elements are recorded: completeness in two states and taphonomic state. For example, the _ValueSpecification.Periodontosis_ has the label _'complete'_. Hence, the skeletal elements that are potential specimen should be _'complete'_ and not _'partly present'_. See [specimen collection](https://github.com/RDFBones/FrDentStat/wiki/Specimen-collection) for further information.

This holds true for subclasses of _EntireTooth_ which are complete or partially present, but in the dental inventories which were defined additionally to record basic information on the state of preservation of the human chewing apparatus, two additional properties were defined: _Expressions2States_ relates to tooth positions which can be expressed or not and _Closure2States_ which relates to the closure of tooth sockets (either open or closed). To examine periodontosis or periodontitis, an open tooth socket and a complete tooth at the same tooth position must be preserved. Hence, there are two skeletal material requirements for tooth and tooth socket. For general information on the concept of tooth positions in RDFBones-O, see the (Issues #100 and #46 of RDFBones-O)[https://github.com/RDFBones/RDFBones-O/issues].

### Specification of generated data
In a FrDentStat investigation, only one type of data is generated: _DentalStatusScore_. Dental status scores are categorical data to which labels are assigned in order to document the degree or localization of each pathology.
