Recording the dental status of human skeletons is regarded as an [investigation](https://github.com/RDFBones/RDFBones-O/wiki/Investigations) in the framework of RDFBones because this process is carried out to obtain a clearly defined output. Each instance of _Investigation.FrDentStat_ corresponds to the examination of a single human skull. If a research project aims at analysing the dental status data of _n_ skulls, the project comprises _n_ investigations.

Each investigation has four sub-processes:

* [Investigation planning](https://github.com/RDFBones/FrDentStat/wiki/Investigation-Planning)
* [Investigation execution](https://github.com/RDFBones/FrDentStat/wiki/Study-design-execution) (known as study design execution)
* [Drawing a conclusion](https://github.com/RDFBones/FrDentStat/wiki/Conclusion)
* Documenting

[[/Networkgraphs_FrDentStat/GeneralStructure_FrDentStat.jpg]]

### Investigation planning
A FrDentStat investigation always starts with the planning phase. In this phase, researchers agree to carry out a FrDentStat investigation on a human skull. They specify why this skull should be examined. For further information see [investigation planning](https://github.com/RDFBones/FrDentStat/wiki/Investigation-planning).

### Investigation execution
In the next step, the research plan is executed. First, the relevant skeletal material, i.e. a human skull, is screened to search for dental pathologies. Afterwards, the assays are carried out on the selected material. For further information see [investigation execution](https://github.com/RDFBones/FrDentStat/wiki/Study-design-execution).

### Drawing a conclusion
Most investigations end with a conclusion which gives an answer to the formulated research question or refers to the tested hypothesis. But in case of FrDentStat, there is no testable hypothesis and therefore no conclusion. A FrDentStat investigation is carried out just to document the dental status of a human skeleton. Using these data sets to investigate the dental status of a given population requires another (meta-)extension. However, there is a class _Conclusion.FrDentStat_ since the RDFBones software assumes that every investigation has its conclusion. In this way, the GUI (graphical user interface) of the software can adapt generically to each extension. Thus, _Conclusion.FrDentStat_ is just a dummy-class (see [conclusion](https://github.com/RDFBones/FrDentStat/wiki/Conclusion) for a network graph).

### Documenting
The documenting class relates an investigation to published articles or to books or scientific reports about this investigation. For these documents, an instance of one of the subclasses of _bibo:document_ is created which is then referenced by the object property _isMentioned_. See [documents](https://github.com/RDFBones/RDFBones-O/wiki/Documents) for further information.
