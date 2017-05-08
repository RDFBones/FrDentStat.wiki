During the specimen collection process, the material (on which the assays are performed afterwards) is selected.
Since a FrCranMetr investigation represents the examination of a single human skull, the specimens which are selected during the specimen collection must belong to the same skull.

[[Networkgraphs_FrDentStat/SpecimenCollection_FrDentStat.jpg]]

### Input
The input of the specimen collection process is automatically given by the RDFBones software. For this purpose, the RDFBones software utilises the following elements of the ontology:
+ The restrictions on the object property _'has specified input'_ determine which skeletal elements can be proposed as potential specimen by the software
+ The classes _SkeletalMaterialRequirement_ and _ValueSpecification_ determine that only complete skeletal elements, i. e. elements which possess the _'Label for completeness in  two states' 'complete'_ (see [skeletal inventories](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories)), are potential specimen

Querying the ontology along these lines, the software automatically pre-screens the skeletal inventories for potential specimen.

In case of the measurement GOL, only complete frontal and occipital bones are potential specimen. All instances within the range of the skeletal material specification which satisfy the criteria given above are automatically given as input.
The restrictions on the _'has specified input'_ property and the skeletal material requirement ensure that the specimen collection process fulfils the corresponding specimen collection objective.

### Output
While the input of the specimen collection process is determined by the RDFBones software, the researcher determines the output of the specimen collection process by examining the suggested input. Only for the material that the researcher finds suitable, instances of _Specimen.GOL_, for instance, are created. The exact requirements for selecting specimens may be specified in the research plan (see [investigation planning](https://github.com/RDFBones/CranioMetrics/wiki/Investigation-planning)).

The researcher's expert judgement is required since the input of the specimen collection process is formulated on bone level. Consider the maximum cranial length (GOL): according to the restrictions on the _'has specified input'_ property, a set of frontal and occipital bones is required (this is what the software gives you). But if you have a complete frontal and a complete occipital bone, you cannot measure GOL since you do not know which position the bones once had within the skull. Hence, the researcher has to select material which really allows cranial measurements by hand. In fact, for GOL, you need a human skull with a complete frontal and occipital bone which is complete insofar as these bones are still in their original position.

### Skeletal material specification
The _SkeletalMaterialSpecification.FrCranMetr_ which is a part of the plan defines the range within which the RDFBones software searches for potential specimen. As default, _'Skeletal inventory'_ is selected. Thus, the software screens all skeletal inventories, i. e. all the material within a skeletal collection. If a skeletal collection comprises several sub-collections, for example a historic skull collection and a collection with skeletons from archaeological excavations, the researcher may adjust the range individually for each research project or even investigation. For example, if the researcher defines the restriction _SkeletalMaterialSpecification.FrCranMetr 'is about' some SkeletalInventory.SkullCollection_, then the software just pre-screens all material from the skull collection and material from the archaeological collection cannot be selected as potential specimen in the RDFBones software.
[[/Networkgraphs_FrDentStat/SpecimenCollection2_FrDentStat.jpg]]

### Note on specimen collection in the RDFBones software
At the moment, the specimen collection process is implicitly processed in the RDFBones software. If you add a new assay to the study design execution you may select a skeletal element from a drop-down menu as input. The instances suggested in the drop-down menu are the potential specimens pre-screened by the software, but you add them directly as input of an assay - the relevant triples (for specimen collection process, specimen etc.) are generated in the background.
