

# Class: ProvEntity 


_An entity is a physical, digital, conceptual, or other kind of thing with some fixed aspects; entities may be real or imaginary._





URI: [prov:Entity](http://www.w3.org/ns/prov#Entity)






```mermaid
 classDiagram
    class ProvEntity
    click ProvEntity href "../ProvEntity"
      OwlThing <|-- ProvEntity
        click OwlThing href "../OwlThing"
      

      ProvEntity <|-- SarefProperty
        click SarefProperty href "../SarefProperty"
      ProvEntity <|-- QoQuestionnaire
        click QoQuestionnaire href "../QoQuestionnaire"
      ProvEntity <|-- QoOrderedSection
        click QoOrderedSection href "../QoOrderedSection"
      ProvEntity <|-- QoSection
        click QoSection href "../QoSection"
      ProvEntity <|-- QoOrderedQuestion
        click QoOrderedQuestion href "../QoOrderedQuestion"
      ProvEntity <|-- QoQuestion
        click QoQuestion href "../QoQuestion"
      ProvEntity <|-- QoQuestionnaireResponse
        click QoQuestionnaireResponse href "../QoQuestionnaireResponse"
      ProvEntity <|-- QoAnswer
        click QoAnswer href "../QoAnswer"
      
      
      ProvEntity : dct_created
        
      ProvEntity : dct_creator
        
          
    
        
        
        ProvEntity --> "*" FoafAgent : dct_creator
        click FoafAgent href "../FoafAgent"
    

        
      ProvEntity : dct_hasPart
        
          
    
        
        
        ProvEntity --> "*" OwlThing : dct_hasPart
        click OwlThing href "../OwlThing"
    

        
      ProvEntity : dct_isPartOf
        
          
    
        
        
        ProvEntity --> "*" OwlThing : dct_isPartOf
        click OwlThing href "../OwlThing"
    

        
      ProvEntity : dct_modified
        
      ProvEntity : dct_type
        
      ProvEntity : fhir_status
        
          
    
        
        
        ProvEntity --> "*" SarefPropertyValue : fhir_status
        click SarefPropertyValue href "../SarefPropertyValue"
    

        
      ProvEntity : prov_generatedAtTime
        
      ProvEntity : prov_hadPrimarySource
        
          
    
        
        
        ProvEntity --> "*" ProvEntity : prov_hadPrimarySource
        click ProvEntity href "../ProvEntity"
    

        
      ProvEntity : prov_wasAttributedTo
        
          
    
        
        
        ProvEntity --> "*" FoafAgent : prov_wasAttributedTo
        click FoafAgent href "../FoafAgent"
    

        
      ProvEntity : prov_wasGeneratedBy
        
          
    
        
        
        ProvEntity --> "*" SuloProcess : prov_wasGeneratedBy
        click SuloProcess href "../SuloProcess"
    

        
      ProvEntity : rdfs_comment
        
      ProvEntity : rdfs_label
        
      ProvEntity : saref_hasProperty
        
          
    
        
        
        ProvEntity --> "*" SarefProperty : saref_hasProperty
        click SarefProperty href "../SarefProperty"
    

        
      ProvEntity : saref_hasPropertyValue
        
          
    
        
        
        ProvEntity --> "*" SarefPropertyValue : saref_hasPropertyValue
        click SarefPropertyValue href "../SarefPropertyValue"
    

        
      ProvEntity : saref_hasVersion
        
      
```





## Inheritance
* [OwlThing](OwlThing.md)
    * **ProvEntity**
        * [SarefProperty](SarefProperty.md)
        * [QoQuestionnaire](QoQuestionnaire.md)
        * [QoOrderedSection](QoOrderedSection.md)
        * [QoSection](QoSection.md)
        * [QoOrderedQuestion](QoOrderedQuestion.md)
        * [QoQuestion](QoQuestion.md)
        * [QoQuestionnaireResponse](QoQuestionnaireResponse.md)
        * [QoAnswer](QoAnswer.md)



## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [prov_wasAttributedTo](prov_wasAttributedTo.md) | * <br/> [FoafAgent](FoafAgent.md) | Attribution is the ascribing of an entity to an agent | direct |
| [dct_created](dct_created.md) | 0..1 <br/> [Datetime](Datetime.md) | The date and time when the entity was created | direct |
| [dct_modified](dct_modified.md) | 0..1 <br/> [Datetime](Datetime.md) | The date and time when the entity was last updated | direct |
| [dct_type](dct_type.md) | * <br/> [Uriorcurie](Uriorcurie.md) | The nature or genre of the resource | direct |
| [dct_hasPart](dct_hasPart.md) | * <br/> [OwlThing](OwlThing.md) | A related resource that is included either physically or logically in the des... | direct |
| [dct_isPartOf](dct_isPartOf.md) | * <br/> [OwlThing](OwlThing.md) | A related resource in which the described resource is physically or logically... | direct |
| [prov_generatedAtTime](prov_generatedAtTime.md) | * <br/> [Datetime](Datetime.md) | The time at which an entity was completely created and is available for use | direct |
| [fhir_status](fhir_status.md) | * <br/> [SarefPropertyValue](SarefPropertyValue.md) | A code specifying the state of the observation/procedure/questionnaire | direct |
| [dct_creator](dct_creator.md) | * <br/> [FoafAgent](FoafAgent.md) | An entity responsible for making the resource | direct |
| [saref_hasProperty](saref_hasProperty.md) | * <br/> [SarefProperty](SarefProperty.md) | Links a feature kind or a feature of interest to one of its properties | direct |
| [saref_hasPropertyValue](saref_hasPropertyValue.md) | * <br/> [SarefPropertyValue](SarefPropertyValue.md) | Links a feature kind, a feature of interest, or a property of interest, to a ... | direct |
| [saref_hasVersion](saref_hasVersion.md) | 0..1 <br/> [String](String.md) | Links some entity (e | [OwlThing](OwlThing.md) |
| [rdfs_label](rdfs_label.md) | 1..* <br/> [String](String.md) | human-readable version of a resource's name | [OwlThing](OwlThing.md) |
| [rdfs_comment](rdfs_comment.md) | 1..* <br/> [String](String.md) | A textual comment helps clarify the meaning of RDF classes and properties | [OwlThing](OwlThing.md) |
| [prov_hadPrimarySource](prov_hadPrimarySource.md) | * <br/> [ProvEntity](ProvEntity.md) | A primary source for a topic refers to something produced by some agent with ... | [OwlThing](OwlThing.md) |
| [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | * <br/> [SuloProcess](SuloProcess.md) | Generation is the completion of production of a new entity by an activity | [OwlThing](OwlThing.md) |





## Usages

| used by | used in | type | used |
| ---  | --- | --- | --- |
| [OwlThing](OwlThing.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [FoafAgent](FoafAgent.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [FoafPerson](FoafPerson.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [ProvOrganization](ProvOrganization.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [SuloProcess](SuloProcess.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [S4ehawActivity](S4ehawActivity.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [FhirProcedure](FhirProcedure.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [ProvEntity](ProvEntity.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [ProvEntity](ProvEntity.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [SarefProperty](SarefProperty.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [SarefProperty](SarefProperty.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [SarefPropertyValue](SarefPropertyValue.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoQuestionnaire](QoQuestionnaire.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [QoQuestionnaire](QoQuestionnaire.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoQuestionnaireStatus](QoQuestionnaireStatus.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoOrderedSection](QoOrderedSection.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [QoOrderedSection](QoOrderedSection.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoSection](QoSection.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [QoSection](QoSection.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [QoOrderedQuestion](QoOrderedQuestion.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoQuestion](QoQuestion.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [QoQuestion](QoQuestion.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoQuestionnaireResponseStatus](QoQuestionnaireResponseStatus.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |
| [QoAnswer](QoAnswer.md) | [prov_wasAttributedTo](prov_wasAttributedTo.md) | domain | [ProvEntity](ProvEntity.md) |
| [QoAnswer](QoAnswer.md) | [prov_hadPrimarySource](prov_hadPrimarySource.md) | range | [ProvEntity](ProvEntity.md) |






## Identifier and Mapping Information







### Schema Source


* from schema: https://ns.faqir.org/q-o




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | prov:Entity |
| native | qo:ProvEntity |
| undefined | sulo:Object |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: prov_Entity
description: An entity is a physical, digital, conceptual, or other kind of thing
  with some fixed aspects; entities may be real or imaginary.
from_schema: https://ns.faqir.org/q-o
mappings:
- sulo:Object
is_a: owl_Thing
slots:
- prov_wasAttributedTo
- dct_created
- dct_modified
- dct_type
- dct_hasPart
- dct_isPartOf
- prov_generatedAtTime
- fhir_status
- dct_creator
- saref_hasProperty
- saref_hasPropertyValue
class_uri: prov:Entity

```
</details>

### Induced

<details>
```yaml
name: prov_Entity
description: An entity is a physical, digital, conceptual, or other kind of thing
  with some fixed aspects; entities may be real or imaginary.
from_schema: https://ns.faqir.org/q-o
mappings:
- sulo:Object
is_a: owl_Thing
attributes:
  prov_wasAttributedTo:
    name: prov_wasAttributedTo
    description: Attribution is the ascribing of an entity to an agent.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    domain: prov_Entity
    slot_uri: prov:wasAttributedTo
    alias: prov_wasAttributedTo
    owner: prov_Entity
    domain_of:
    - prov_Entity
    range: foaf_Agent
    required: false
    multivalued: true
  dct_created:
    name: dct_created
    description: The date and time when the entity was created.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: dct:created
    alias: dct_created
    owner: prov_Entity
    domain_of:
    - prov_Entity
    range: datetime
    required: false
  dct_modified:
    name: dct_modified
    description: The date and time when the entity was last updated.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: dct:modified
    alias: dct_modified
    owner: prov_Entity
    domain_of:
    - prov_Entity
    range: datetime
    required: false
  dct_type:
    name: dct_type
    description: The nature or genre of the resource.
    from_schema: https://ns.faqir.org/q-o
    exact_mappings:
    - rdf:type
    - sphn:hasTypeCode
    narrow_mappings:
    - schema:procedureType
    rank: 1000
    slot_uri: dct:type
    alias: dct_type
    owner: prov_Entity
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    range: uriorcurie
    required: false
    multivalued: true
  dct_hasPart:
    name: dct_hasPart
    description: A related resource that is included either physically or logically
      in the described resource.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: dct:hasPart
    alias: dct_hasPart
    owner: prov_Entity
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    inverse: dct_isPartOf
    range: owl_Thing
    required: false
    multivalued: true
  dct_isPartOf:
    name: dct_isPartOf
    description: A related resource in which the described resource is physically
      or logically included.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: dct:isPartOf
    alias: dct_isPartOf
    owner: prov_Entity
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    inverse: dct_hasPart
    range: owl_Thing
    required: false
    multivalued: true
  prov_generatedAtTime:
    name: prov_generatedAtTime
    description: The time at which an entity was completely created and is available
      for use.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: prov:generatedAtTime
    alias: prov_generatedAtTime
    owner: prov_Entity
    domain_of:
    - foaf_Agent
    - prov_Entity
    range: datetime
    required: false
    multivalued: true
  fhir_status:
    name: fhir_status
    description: A code specifying the state of the observation/procedure/questionnaire...
      Generally, this will be the in-progress or completed state.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    is_a: saref_hasPropertyValue
    slot_uri: fhir:resource-status
    alias: fhir_status
    owner: prov_Entity
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    - qo_Section
    range: saref_PropertyValue
    required: false
    multivalued: true
    inlined: true
    inlined_as_list: true
  dct_creator:
    name: dct_creator
    description: An entity responsible for making the resource.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: dct:creator
    alias: dct_creator
    owner: prov_Entity
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    range: foaf_Agent
    required: false
    multivalued: true
  saref_hasProperty:
    name: saref_hasProperty
    description: Links a feature kind or a feature of interest to one of its properties.
    from_schema: https://ns.faqir.org/q-o
    mappings:
    - ssn:hasProperty
    rank: 1000
    slot_uri: saref:hasProperty
    alias: saref_hasProperty
    owner: prov_Entity
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    range: saref_Property
    required: false
    multivalued: true
    inlined: true
    inlined_as_list: true
  saref_hasPropertyValue:
    name: saref_hasPropertyValue
    description: Links a feature kind, a feature of interest, or a property of interest,
      to a property value.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: saref:hasPropertyValue
    alias: saref_hasPropertyValue
    owner: prov_Entity
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    range: saref_PropertyValue
    required: false
    multivalued: true
    inlined: true
    inlined_as_list: true
  saref_hasVersion:
    name: saref_hasVersion
    description: Links some entity (e.g., a device) to its version.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    domain: owl_Thing
    slot_uri: saref:hasVersion
    alias: saref_hasVersion
    owner: prov_Entity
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
    owner: prov_Entity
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
    owner: prov_Entity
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
    owner: prov_Entity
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
    owner: prov_Entity
    domain_of:
    - owl_Thing
    range: sulo_Process
    required: false
    multivalued: true
class_uri: prov:Entity

```
</details>