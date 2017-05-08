During the specimen collection process, the material (on which the assays are performed afterwards) is selected.
Since a FrDentStat investigation represents the examination of a single human skull, the specimens which are selected during the specimen collection must belong to the same skull.

[[Networkgraphs_FrDentStat/SpecimenCollection_FrDentStat.jpg]]

### Input
The input of the specimen collection process is automatically given by the RDFBones software. For this purpose, the RDFBones software utilizes the following elements of the ontology:
+ The restrictions on the object property _'has specified input'_ determine which skeletal elements can be proposed as potential specimen by the software
+ The classes _SkeletalMaterialRequirement_ and _ValueSpecification_ determine that only skeletal elements which are preserved in a specific state (see [skeletal inventories](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories)), are potential specimen

Querying the ontology along these lines, the software automatically pre-screens the skeletal inventories for potential specimen.

In case of Periodontitis, only complete teeth and corresponding open tooth sockets are potential specimen. All instances within the range of the skeletal material specification which satisfy the criteria given above are automatically given as input.
The restrictions on the _'has specified input'_ property and the skeletal material requirement ensure that the specimen collection process fulfills the corresponding specimen collection objective.

### Output
While the input of the specimen collection process is determined by the RDFBones software, the researcher determines the output of the specimen collection process by examining the suggested input. Only for the material that the researcher finds suitable, instances of _Specimen.Periodontitis_, for instance, are created. The exact requirements for selecting specimens may be specified in the research plan (see [investigation planning](https://github.com/RDFBones/FrDentStat/wiki/Investigation-planning)).

### Skeletal material specification
The _SkeletalMaterialSpecification.FrDentStat_ which is a part of the plan defines the range within which the RDFBones software searches for potential specimen. As default, _'Primary dental inventory for tooth positions'_ is selected. Thus, the software screens all primary dental inventories for potential specimen.
[[/Networkgraphs_FrDentStat/SpecimenCollection2_FrDentStat.jpg]]

### Note on specimen collection in the RDFBones software
At the moment, the specimen collection process is implicitly processed in the RDFBones software. If you add a new assay to the study design execution you may select a skeletal element from a drop-down menu as input. The instances suggested in the drop-down menu are the potential specimens pre-screened by the software, but you add them directly as input of an assay - the relevant triples (for specimen collection process, specimen etc.) are generated in the background.
