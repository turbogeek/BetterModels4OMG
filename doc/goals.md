# Goals for UML and SysMLv2 Constraints

I have researched the key OMG documents for UML, SysML v2, and related standards (e.g., UML 2.5.1, KerML 1.0 Beta, SysML 2.0 Beta), I've created a concise summary in focusing on well-formedness rules, profiles, and validation criteria to ensure models are sufficient for standards submission. This includes requirements for structural integrity, semantic consistency, and compliance with OMG metamodels and interchange formats.

Additionally, all elements should have documentation about the element. For example: class, stereotypes, properties, methods, arguments, etc. should have the document element set with the same text found in the specification in which the element is defined.

The model shall be free of elements unrelated to the specification. In other words, any examples or scratchpad parts of the model should be removed. In some cases this is necessary, but it should be clear that these are non-normative parts of the model.

Diagrams should not have excessive white space so that diagrams when used in spec can be as readable as possible.

We also need stereotypes for UML-related models and metadata for SysMLv2 to distinguish between diagrams or packages that are normative, informational, or non-normative. By default, elements are considered normative, and only top-level packages or profiles need to be marked as normative. This should also be used in constraints (OCL and v2 constraints) to ensure that the parts of the model are not improperly mixed.