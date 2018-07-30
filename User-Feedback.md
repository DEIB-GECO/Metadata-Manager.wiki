The User-Feedback is a tool to assist the integration designer during the _Enrichment_ procedure.
The _Enricher_ tenatively annotates all values in the GCM from Platform, Technique, Feature, Target, Species, Ethnicity, CellLine,
Tissue, and Disease with ontological terms and their ids.
Often the syntactic match score is too low to make an automatic decision. Thus, the value to be annotated is inserted in a particular table
with a set of suggested annotations which could potentially fit for the purpose.

The _integration designer_ can browse these suggestions and select a preferenc. Alternatively he/she can reject them and provide a manual annotation (this requires a source and code coming from an existing ontology on the [Ontology Lookup Service](https://www.ebi.ac.uk/ols/) system).

The source code of the project is available in [link](https://github.com/AndreaColombo/Metadata-Normalizer)

The implementation is currently ongoing and will be soon available on this repository. **[Work in progress]**