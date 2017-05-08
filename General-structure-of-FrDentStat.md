Carrying out measurements on human skulls is regarded as an [investigation](https://github.com/RDFBones/RDFBones-O/wiki/Investigations) in the framework of RDFBones because the measurements are carried out to obtain a clearly defined output, i. e. skull measurements. Each instance of _Investigation.FrCranMetr_ corresponds to the craniometric examination of a single human skull. If a research project aims at analysing the craniometric data of _n_ skulls, the project comprises _n_ investigations.

Each investigation has four sub-processes:

* [Investigation planning](https://github.com/RDFBones/CranioMetrics/wiki/Investigation-Planning)
* [Investigation execution](https://github.com/RDFBones/CranioMetrics/wiki/Study-design-execution) (known as study design execution)
* [Drawing a conclusion](https://github.com/RDFBones/CranioMetrics/wiki/Conclusion)
* Documenting

[[/Graphs_FrCranMetr/GeneralStructure.jpg]]

### Investigation planning
A FrCranMetr investigation always starts with the planning phase. In this phase, researchers agree to carry out a FrCranMetr investigation on a human skull. They specify why this skull should be measured and how exactly the measurements are undertaken. For further information see [investigation planning](https://github.com/RDFBones/CranioMetrics/wiki/Investigation-planning).

### Investigation execution
In the next step, the research plan is executed. First, the relevant skeletal material, i.e. a human skull, is screened to check which measurements are applicable. Afterwards, the assays, i.e. measurements, are carried out on the selected material. For further information see [investigation execution](https://github.com/RDFBones/CranioMetrics/wiki/Study-design-execution).

### Drawing a conclusion
Most investigations end with a conclusion which gives an answer to the formulated research question or refers to the tested hypothesis. But in case of FrCranMetr, there is no testable hypothesis and therefore no conclusion. A FrCranMetr investigation is carried out just to obtain skull measurements. Using these data sets for ancestry estimation with FORDISC, for instance, requires another extension. However, there is a class _Conclusion.FrCranMetr_ since the RDFBones software assumes that every investigation has its conclusion. In this way, the GUI (graphical user interface) of the software can adapt generically to each extension. Thus, _Conclusion.FrCranMetr_ is just a dummy-class (see [conclusion](https://github.com/RDFBones/CranioMetrics/wiki/Conclusion) for a network graph).

### Documenting
The documenting class relates an investigation to published articles or to books or scientific reports about this investigation. For these documents, an instance of one of the subclasses of _bibo:document_ is created which is then referenced by the object property _isMentioned_. See [documents](https://github.com/RDFBones/RDFBones-O/wiki/Documents) for further information. An example documentation may look like that:

[[/Graphs_FrCranMetr/Documenting.jpg]]
