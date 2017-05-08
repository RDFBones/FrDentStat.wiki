During the data collection phase, the material that the researcher selected before is screened for dental pathologies and the observations are stored as categorical measurement data of the type _DentalStatusScore_. Although FrDentStat comprises six different dental pathologies, not all of them must be performed during an investigation - the completeness or taphonomic state of a skull may impede some observations.

[[/Networkgraphs_FrDentStat/DataCollection_FrDentStat.jpg]]

The data collection process basically starts with a specimen which was selected by the researcher during the [specimen collection process](https://github.com/RDFBones/FrDentStat/wiki/Specimen-collection). Due to restrictions on the 'has specified input' property, only a _Specimen.Periodontitis_ can be input of _Assay.Periodontitis_. This ensures that the assays are always performed on suitable material.

According to the OBI ontology, an assay is:
> A planned process with the objective to produce information about the material entity that is the evaluant, by physically examining it or its proxies.

In case of FrDentStat, the search for dental pathologies on human teeth is regarded as assay and the evaluant is always an instance of the respective specimen class. Thus, FrDentStat has in total six assays. Each assay has always exactly one specimen as input and exactly one dental status score as output.
The assay specifications contain detailed information on how the assays should be performed. See [study design](https://github.com/RDFBones/FrDentStat/wiki/Study-design) for further information.

Both the assays and specimens of FrDentStat are linked to _Paleopathology_, an instance of the class _'Evaluant role'_. Basically, the evaluant role defines the aim or purpose of an investigation. This purpose could be realized by another investigation as well. For example, another extension which uses different pathologies or just a subset of the pathologies considered in FrDentStat would also realize _Paleopathology_. Thus, the evaluant roles can be used to classify investigations by querying the ontology.

The collected data are stored as _DentalStatusScores_, which are all subclasses of _'Categorical measurement datum'_. The instance of _DentalStatusScore.Periodontitis_ which is created if the researcher detects periodontitis is related to exactly one instance of _LabelForDegreeOfDentalPathology_ via the object property _'has category label'_. The instance of _LabelForDegreeOfDentalPathology_ that the researcher selects expresses the degree of periodontitis observed on the skeletal material. There are different subclasses of _'Categorical label'_ for the different assays of FrDentStat.

