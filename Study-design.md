The study design is a bundle of information that is used to define a specific type of investigation. It provides answers to the following questions. What material is suitable for this type of investigation? Which assays are carried out? What kinds of data are collected? Therefore, a detailed study design lies at the heart of every extension.

[[/Networkgraphs_FrDentStat/StudyDesign_FrDentStat.jpg]]

### Protocol
According to the OBI ontology, a protocol is defined as follows:
>“A plan specification which has sufficient level of detail and quantitative information to communicate it between investigation agents, so that different investigation agents will reliably be able to independently reproduce the process.”

In case of FrCranMetr, table 3.3 from Burns 2007 is regarded as protocol since this table contains sufficient information for carrying out measurements on a given material: for 29 of 36 measurements, the relevant landmark points are given in this table. Together with the other information summarized in the study design, researchers should be able to reliably reproduce the data collection process.

### Assay specifications
In the OBI ontology, assays are understood as the smallest units of scientific analysis. Thus, cranial and mandibular measurements are assays. In fact, assays are part of the study design execution and not part of the study design. The study design just contains several instances of the class 'Investigation assay specification’.
 
While the protocol contains information on what landmark points are used for a measurement, the assay specifications relate directly to the landmark point classes (in the OBO version of the FMA they are subclasses of _'Anatomical point of skull'_). In the example above, the Glabella and Opisthocranion are necessary for measuring the maximum cranial length (GOL). Additionally, the landmark definitions from Burns 2007 are added as descriptions to the Glabella and Opisthocranion classes, so that FrCranMetr contains exact definitions of all landmarks used.

Unfortunately, for some measurements no landmarks points are given. For example, the angle of the mandible (MAN) or the mid-orbital width (MOW). In these cases, the assay specification does not relate to other classes and the researcher must perform the measurements according to their descriptions alone.

### Specimen collection objectives
In general, a specimen collection objective just advises the researcher to obtain material which is a potential input for the respective assay, i. e. a potential specimen (see [data collection](https://github.com/RDFBones/CranioMetrics/wiki/Data-collection)). Thus, it does not define a specific specimen collection procedure. On the contrary, there may be several different specimen collection procedures which may satisfy the same specimen collection objective.

But what exactly is a "potential specimen"? In case of maximum cranial length (GOL), the Glabella and the Opisthocranion must be present to measure GOL. Since the Glabella is located on the frontal bone and the Opisthocranion on the occipital bone, a set of frontal and occipital bones is required to measure maximum cranial length. Thus, the input of the _SpecimenCollectionProcess.FrCranMetr.GOL_ is restricted to frontal and occipital bones. In this way, the specimen collection process defined in the FrCranMetr ontology fulfills the corresponding specimen collection objective.

Unfortunately, the information contained in the restrictions on the input of the specimen collection process is not always sufficient. Consider the maximum cranial length (GOL): we said that a set of frontal and occipital bones is required. But if you have a complete frontal and a complete occipital bone, you cannot measure GOL since you do not know the concrete position the bones once had within the skull. Hence, the specimen collection objective states additionally that the researcher has to select material which fulfills the skeletal requirements and really allows cranial measurements. See [specimen collection](https://github.com/RDFBones/CranioMetrics/wiki/Specimen-collection) for further information. [The GOL is not really a good example since you cannot even define the Opisthocranion on an isolated occipital bone]

### Skeletal material requirements
While the restrictions on the input of the specimen collection process determine which skeletal elements are potential specimen, for example a set of frontal and occipital bones in the case of GOL, the skeletal material requirements specify in which state the skeletal elements should be preserved. In the [skeletal inventories](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories), two kinds of states of skeletal elements are recorded: completeness in two states and taphonomic state. For example, the _ValueSpecification.FrCranMetr.GOL_ has the label _'complete'_. Hence, the skeletal elements that are potential specimen should be _'complete'_ and not _'partly present'_. See [specimen collection](https://github.com/RDFBones/CranioMetrics/wiki/Specimen-collection) for further information.

### Specification of generated data
In a FrCranMetr investigation, only one type of data is generated: skull measurements. Skull measurements are scalar measurement data of type xsd:NonNegativeInteger because they are given in millimeter and not in centimeter.  
