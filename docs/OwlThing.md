

# Class: OwlThing 


_This defines IOT as the set of OWL individuals._





URI: [owl:Thing](http://www.w3.org/2002/07/owl#Thing)






```mermaid
 classDiagram
    class OwlThing
    click OwlThing href "../OwlThing"
      OwlThing <|-- FoafAgent
        click FoafAgent href "../FoafAgent"
      OwlThing <|-- SuloProcess
        click SuloProcess href "../SuloProcess"
      OwlThing <|-- ProvEntity
        click ProvEntity href "../ProvEntity"
      OwlThing <|-- SarefPropertyValue
        click SarefPropertyValue href "../SarefPropertyValue"
      
      OwlThing : prov_hadPrimarySource
        
          
    
        
        
        OwlThing --> "*" ProvEntity : prov_hadPrimarySource
        click ProvEntity href "../ProvEntity"
    

        
      OwlThing : prov_wasGeneratedBy
        
          
    
        
        
        OwlThing --> "*" SuloProcess : prov_wasGeneratedBy
        click SuloProcess href "../SuloProcess"
    

        
      OwlThing : rdfs_comment
        
      OwlThing : rdfs_label
        
      OwlThing : saref_hasVersion
        
      
```





## Inheritance
* **OwlThing**
    * [FoafAgent](FoafAgent.md)
    * [SuloProcess](SuloProcess.md)
    * [ProvEntity](ProvEntity.md)
    * [SarefPropertyValue](SarefPropertyValue.md)



## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [saref_hasVersion](saref_hasVersion.md) | 0..1 <br/> [String](String.md) | Links some entity (e | direct |
| [rdfs_label](rdfs_label.md) | 1..* <br/> [String](String.md) | human-readable version of a resource's name | direct |
| [rdfs_comment](rdfs_comment.md) | 1..* <br/> [String](String.md) | A textual comment helps clarify the meaning of RDF classes and properties | direct |
| [prov_hadPrimarySource](prov_hadPrimarySource.md) | * <br/> [ProvEntity](ProvEntity.md) | A primary source for a topic refers to something produced by some agent with ... | direct |
| [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | * <br/> [SuloProcess](SuloProcess.md) | Generation is the completion of production of a new entity by an activity | direct |





## Usages

| used by | used in | type | used |
| ---  | --- | --- | --- |
| [OwlThing](OwlThing.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [OwlThing](OwlThing.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [OwlThing](OwlThing.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [OwlThing](OwlThing.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [OwlThing](OwlThing.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [FoafAgent](FoafAgent.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [FoafAgent](FoafAgent.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [FoafAgent](FoafAgent.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [FoafAgent](FoafAgent.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [FoafAgent](FoafAgent.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [FoafAgent](FoafAgent.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [FoafAgent](FoafAgent.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [FoafPerson](FoafPerson.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [FoafPerson](FoafPerson.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [FoafPerson](FoafPerson.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [FoafPerson](FoafPerson.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [FoafPerson](FoafPerson.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [FoafPerson](FoafPerson.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [FoafPerson](FoafPerson.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [ProvOrganization](ProvOrganization.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [ProvOrganization](ProvOrganization.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [ProvOrganization](ProvOrganization.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [ProvOrganization](ProvOrganization.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [ProvOrganization](ProvOrganization.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [ProvOrganization](ProvOrganization.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [ProvOrganization](ProvOrganization.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [SuloProcess](SuloProcess.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [SuloProcess](SuloProcess.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [SuloProcess](SuloProcess.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [SuloProcess](SuloProcess.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [SuloProcess](SuloProcess.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [SuloProcess](SuloProcess.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [SuloProcess](SuloProcess.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [S4ehawActivity](S4ehawActivity.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [S4ehawActivity](S4ehawActivity.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [S4ehawActivity](S4ehawActivity.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [S4ehawActivity](S4ehawActivity.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [S4ehawActivity](S4ehawActivity.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [S4ehawActivity](S4ehawActivity.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [S4ehawActivity](S4ehawActivity.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [FhirProcedure](FhirProcedure.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [FhirProcedure](FhirProcedure.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [FhirProcedure](FhirProcedure.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [FhirProcedure](FhirProcedure.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [FhirProcedure](FhirProcedure.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [FhirProcedure](FhirProcedure.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [FhirProcedure](FhirProcedure.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [ProvEntity](ProvEntity.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [ProvEntity](ProvEntity.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [ProvEntity](ProvEntity.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [ProvEntity](ProvEntity.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [ProvEntity](ProvEntity.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [ProvEntity](ProvEntity.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [ProvEntity](ProvEntity.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [SarefProperty](SarefProperty.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [SarefProperty](SarefProperty.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [SarefProperty](SarefProperty.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [SarefProperty](SarefProperty.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [SarefProperty](SarefProperty.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [SarefProperty](SarefProperty.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [SarefProperty](SarefProperty.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [SarefPropertyValue](SarefPropertyValue.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [SarefPropertyValue](SarefPropertyValue.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [SarefPropertyValue](SarefPropertyValue.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [SarefPropertyValue](SarefPropertyValue.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [SarefPropertyValue](SarefPropertyValue.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaire](QoQuestionnaire.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [QoQuestionnaire](QoQuestionnaire.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaire](QoQuestionnaire.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaire](QoQuestionnaire.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaire](QoQuestionnaire.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaire](QoQuestionnaire.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireStatus](QoQuestionnaireStatus.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireStatus](QoQuestionnaireStatus.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireStatus](QoQuestionnaireStatus.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireStatus](QoQuestionnaireStatus.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireStatus](QoQuestionnaireStatus.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedSection](QoOrderedSection.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [QoOrderedSection](QoOrderedSection.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [QoOrderedSection](QoOrderedSection.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedSection](QoOrderedSection.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedSection](QoOrderedSection.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedSection](QoOrderedSection.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedSection](QoOrderedSection.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoSection](QoSection.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [QoSection](QoSection.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [QoSection](QoSection.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoSection](QoSection.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoSection](QoSection.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoSection](QoSection.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoSection](QoSection.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestion](QoQuestion.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [QoQuestion](QoQuestion.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [QoQuestion](QoQuestion.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestion](QoQuestion.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestion](QoQuestion.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestion](QoQuestion.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestion](QoQuestion.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponseStatus](QoQuestionnaireResponseStatus.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponseStatus](QoQuestionnaireResponseStatus.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponseStatus](QoQuestionnaireResponseStatus.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponseStatus](QoQuestionnaireResponseStatus.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoQuestionnaireResponseStatus](QoQuestionnaireResponseStatus.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |
| [QoAnswer](QoAnswer.md) | [dct_hasPart](dct_hasPart.md) | range | [OwlThing](OwlThing.md) |
| [QoAnswer](QoAnswer.md) | [dct_isPartOf](dct_isPartOf.md) | range | [OwlThing](OwlThing.md) |
| [QoAnswer](QoAnswer.md) | [saref_hasVersion](saref_hasVersion.md) | domain | [OwlThing](OwlThing.md) |
| [QoAnswer](QoAnswer.md) | [rdfs_label](rdfs_label.md) | domain | [OwlThing](OwlThing.md) |
| [QoAnswer](QoAnswer.md) | [rdfs_comment](rdfs_comment.md) | domain | [OwlThing](OwlThing.md) |
| [QoAnswer](QoAnswer.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | domain | [OwlThing](OwlThing.md) |
| [QoAnswer](QoAnswer.md) | [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | domain | [OwlThing](OwlThing.md) |






## Identifier and Mapping Information







### Schema Source


* from schema: https://ns.faqir.org/q-o


* imported from: owl



## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | owl:Thing |
| native | qo:OwlThing |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: owl_Thing
description: This defines IOT as the set of OWL individuals.
from_schema: https://ns.faqir.org/q-o
imported_from: owl
slots:
- saref_hasVersion
- rdfs_label
- rdfs_comment
- prov_hadPrimarySource
- prov_wasGeneratedBy
class_uri: owl:Thing

```
</details>

### Induced

<details>
```yaml
name: owl_Thing
description: This defines IOT as the set of OWL individuals.
from_schema: https://ns.faqir.org/q-o
imported_from: owl
attributes:
  saref_hasVersion:
    name: saref_hasVersion
    description: Links some entity (e.g., a device) to its version.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    domain: owl_Thing
    slot_uri: saref:hasVersion
    alias: saref_hasVersion
    owner: owl_Thing
    domain_of:
    - owl_Thing
    range: string
    required: false
    multivalued: false
  rdfs_label:
    name: rdfs_label
    description: human-readable version of a resource's name. Multilingual labels
      are supported using the language tagging facility of RDF literals.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    domain: owl_Thing
    slot_uri: rdfs:label
    alias: rdfs_label
    owner: owl_Thing
    domain_of:
    - owl_Thing
    range: string
    required: true
    multivalued: true
  rdfs_comment:
    name: rdfs_comment
    description: A textual comment helps clarify the meaning of RDF classes and properties.
      Such in-line documentation complements the use of both formal techniques (Ontology
      and rule languages) and informal (prose documentation, examples, test cases).
      A variety of documentation forms can be combined to indicate the intended meaning
      of the classes and properties described in an RDF vocabulary. Since RDF vocabularies
      are expressed as RDF graphs, vocabularies defined in other namespaces may be
      used to provide richer documentation.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    domain: owl_Thing
    slot_uri: rdfs:comment
    alias: rdfs_comment
    owner: owl_Thing
    domain_of:
    - owl_Thing
    range: string
    required: true
    multivalued: true
  prov_hadPrimarySource:
    name: prov_hadPrimarySource
    description: A primary source for a topic refers to something produced by some
      agent with direct experience and knowledge about the topic, at the time of the
      topic's study, without benefit from hindsight. Because of the directness of
      primary sources, they 'speak for themselves' in ways that cannot be captured
      through the filter of secondary sources. As such, it is important for secondary
      sources to reference those primary sources from which they were derived, so
      that their reliability can be investigated. A primary source relation is a particular
      case of derivation of secondary materials from their primary sources. It is
      recognized that the determination of primary sources can be up to interpretation,
      and should be done according to conventions accepted within the application's
      domain.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    domain: owl_Thing
    slot_uri: prov:hadPrimarySource
    alias: prov_hadPrimarySource
    owner: owl_Thing
    domain_of:
    - owl_Thing
    range: prov_Entity
    required: false
    multivalued: true
  prov_wasGeneratedBy:
    name: prov_wasGeneratedBy
    description: Generation is the completion of production of a new entity by an
      activity. This entity did not exist before generation and becomes available
      for usage after this generation.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    domain: owl_Thing
    slot_uri: prov:wasGeneratedBy
    alias: prov_wasGeneratedBy
    owner: owl_Thing
    domain_of:
    - owl_Thing
    range: sulo_Process
    required: false
    multivalued: true
class_uri: owl:Thing

```
</details>