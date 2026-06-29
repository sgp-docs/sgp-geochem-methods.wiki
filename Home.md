This wiki is a living document. It is updated continuously and is not intended to represent a final or complete version at any one time. It is used to keep notes about [SGP](https://sgp.stanford.edu/) geochemical methods as new data is added. The structure is based on the [summaries made for SGP Phase 2](https://github.com/ufarrell/sgp_phase2/wiki/C.-Analyses) (which is static and remains the reference for the [Phase 2 data release](https://sgp-search.io/search)).

Methodolody in SGP is separated into three steps: preparation, experimental and analytical. A brief review of each is given below. This wiki is primarily used to keep track of **experimental methods**. These are grouped - see menu right - according to the categories used on the SGP search website. 

A full list of analytes, whether or not they are included in the Phase 2 website, is available [here](https://github.com/sgp-docs/sgp-geochem-methods/blob/4a7160e4af57be8cbdac26f3af2dfee9a9755518/wiki-files/dic_analyte_code.csv). Analytes not included in the search website usually either have minimal or no data, or have been added since the Phase 2 data freeze. This dictionary was adopted from EarthChem initially, but with many additions and modifications subsequently.

## Preparation Methods

The first step in most geochemical analyses is to crush and powder the rock. This is usually accomplished in several stages:

- Initial reduction into small pieces using a rock saw or hammer. This step often specifically includes the removal of weathered surfaces.
- Further reduction in size (in some cases) using e.g. a jaw crusher.
- Ground to a powder using a either a mill/shatterbox, or by hand with a mortar and pestle.

In some studies a microdrill is used in order to target specific mineral phases, or avoid areas of alteration. In rare cases no crushing is required e.g. XRF on a polished rock surface.

The material used in this process can impact the geochemical measurements. In the SGP database it is usually the final grinding step that is recorded (e.g. Alumina (ceramic) ball mill). In the case of steel, note that it is most often 'hardened' steel of some kind that is used. The exact material is sometimes specified (e.g. chrome, carbon), but most are lumped together simply as steel.

Note that sometimes pieces of the same hand sample are crushed in different ways, and therefore one sample can be associated with multiple preparation types. Samples with a long history associated with multiple studies can be difficult to trace - therefore some samples may be associated with a preparation type for some analyses and have no preparation type for others, if it was not clear whether the same powder was used.

Dictionary terms available [here](https://github.com/ufarrell/sgp-geochem-methods/blob/f9b07e5d8e89a0f96be94ccb2fcf1b404b4dda36/wiki-files/dic_prep_method.csv).

## Experimental Methods

This category describes any experimental methods applied before a sample is analyzed - for example, acid digestion before ICP:MS.

Creating unique, simple, yet informative codes, is particularly challenging in this case. As a result this dictionary has been extensively revised since Phase 1, prompted partly by the addition of new carbonate and metal isotope data, and based on discussions with collaborators most familiar with the data.

Further revision is anticipated as we continue these discussions and add new kinds of data. While we aim to maintain stability in our dictionary terms, improving data quality is the first priority — so users should be aware that this dictionary in particular may not remain static.

The aim is to create codes which summarize essential steps, in particular if there is some debate over the relative strength of one method over another. Creating codes for newer, less established methods is generally the most difficult, as small variations in procedure are tested by different researchers. Where possible method papers, which set out all the key steps in detail, are linked to the code in the database (e.g. Poulton and Canfield, 2005 is linked to SeqA, SeqB and SeqC for iron speciation data).

The codes are designed to be somewhat human-readable, and they are used in a modular way - the same code is used again if it is part of a longer protocol.

Standardized separators are used:

- Sequential steps are separated by an underscore. Example: CB_MA3 (combustion/ashing followed by a three-acid digestion).
- Details about a single step are enclosed in brackets and presented in a fixed order. Example: HCl(0.5N/24h/hot) (acid treatment with hot 0.5N HCl for 24 hours).
- Multiple components of a single step are separated by a slash. Example: HCl/HNO3 (two-acid digestion using HCl and HNO3).

The experimental method dictionary has three columns (based on the schema from the British Geological Survey): the experimental_method_code, experimental_method_translation and experimental_method_desc. Each is slightly more detailed than the last. The code and translation are available on the website.

The sections in this wiki summarise methods based on the categories on the SGP Phase 2 search website. The tables are based around experimental methods, which tend to be most specific to each category (whereas the analytical methods are more likely to be used across different groupings). Analytes and analytical method codes are grouped by category and then by experimental code, and typically ordered by number of results within a given category. This highlights the methods most commonly used. In many cases, there are a few dominant methods and then some rare or unusual variants and/or codes from external databases that had no direct equivalent in SGP - these are included for completeness but not necessarily considered in great detail in the descriptions, and are more likely to either be incorporated into existing codes or re-named in the future as more details emerge.

These summaries are only based on the studies that are included in SGP thus far, and therefore are not intended as a complete review or recommendation of methods, but rather to give a sense of the current dataset.

**Commonly cited papers** are subjectively taken from the methods sections of published papers, where we see the same citation turning up frequently - we note these are based on frequency and do not represent any suggestion/endorsement of a specific methodological approach.

Where SGP **Proxy Primers** are available, they are linked to the relevant section - these provide a detailed review of proxy use.

**Reference standards** for isotopic measurements refer to the standards currently associated with data in the SGP database; note these may not represent all standards used in the broader field.

Current dictionary terms available [here](https://github.com/sgp-docs/sgp-geochem-methods/blob/4a7160e4af57be8cbdac26f3af2dfee9a9755518/wiki-files/dic_exp_method.csv).

## Analytical Methods

The analytical method is the final step of the geochemical analysis - how the measurements were taken. The majority are straightforward well-established methods e.g. ICP-MS, XRF, XRD.

CALC or STOICH includes all calculated data (e.g. TC-TIC for organic carbon), and results calculated by stoichiometry (e.g. Fe-py after CRS). 

Dictionary terms available [here](https://github.com/sgp-docs/sgp-geochem-methods/blob/4a7160e4af57be8cbdac26f3af2dfee9a9755518/wiki-files/dic_ana_method.csv).