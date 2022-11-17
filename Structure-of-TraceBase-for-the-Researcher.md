TraceBase consists of three basic types of information: Unique, Standardized, and Calculated.

![image](https://user-images.githubusercontent.com/34348153/202543023-444340ea-0968-457e-9520-8aa4e5b1871e.png)



Unique information consists of identifying sample information.  Individual samples are associated with an Animal, which is itself part of a Study.  A Study is the original collection of Animals as defined by the researcher who uploaded them.  Although samples are organized in this way, data from different studies can be searched, browsed, or downloaded together in TraceBase.

Standardized data refers to Sample and Compound attributes that are kept consistent across datasets in TraceBase.  Examples of these consistent data include compound names, tissue names, researcher names, and key animal attributes including diet, age, sex, and infusion information.  This ensures that data can be compiled and compared across different studies.

Calculated data includes PeakData, PeakGroups, and Fcirc.  Some of these calculations rely on other sample attributes (ie Normalized Labeling uses the enrichment of the tracer compound in the final serums sample for that animal).
