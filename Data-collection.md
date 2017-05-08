During the data collection phase, measurements are performed on the material that the researcher had selected before and the measurements are stored as scalar measurement data of the type _SkullMeasurement_. Although FrCranMetr comprises 36 different cranial and mandibular measurements, not all of them must be performed during an investigation - the completeness or taphonomic state of a skull may impede some measurements.

[[/Networkgraphs_FrDentStat/DataCollection_FrDentStat.jpg]]

The data collection process basically starts with a specimen which was selected by the researcher during the [specimen collection process](https://github.com/RDFBones/CranioMetrics/wiki/Specimen-collection). Due to restrictions on the 'has specified input' property, only a _Specimen.FrCranMetr.GOL_ can be input of _Assay.FrCranMetr.GOL_. This ensures that the measurements are always performed on suitable material.

According to the OBI ontology, an assay is:
> A planned process with the objective to produce information about the material entity that is the evaluant, by physically examining it or its proxies.

In case of FrCranMetr, the measurements performed on the cranium or mandible are regarded as assays and the evaluant is always an instance of the respective specimen class. Thus, FrCranMetr has in total 36 assays. Each assay has always exactly one specimen as input and exactly one skull measurement as output.
The assay specifications contain information on how the assays should be performed, for example what landmark points are used. See [study design](https://github.com/RDFBones/CranioMetrics/wiki/Study-design) for further information.

Both the assays and specimens of FrCranMetr are linked to _Craniometrics_, an instance of the class _'Evaluant role'_. Basically, the evaluant role defines the aim or purpose of an investigation. This purpose could be realized by another investigation as well. For example, another extension which uses different cranial measurements or just a subset of the measurements of FrCranMetr would also realize _Craniometrics_. Thus, the evaluant roles can be used to classify investigations by querying the ontology.

The collected data are stored as SkullMeasurements, which are all subclasses of _'Scalar measurement datum'_. The value of the measurement itself is related to the instance of SkullMeasurement via the data property _'has measurement value'_. The value should be given as decimal number in centimetre since the value is of type xsd:float. For example, xsd:float accepts "14.5" but not "145" and neither "145mm" nor "14.5 cm".

