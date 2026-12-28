

# Class: QoQuestionnaireResponse 


_A completed or partially completed instance containing recorded values collected from a specific execution of a survey instrument._





URI: [qo:QuestionnaireResponse](https://ns.faqir.org/q-o#QuestionnaireResponse)






```mermaid
 classDiagram
    class QoQuestionnaireResponse
    click QoQuestionnaireResponse href "../QoQuestionnaireResponse"
      ProvEntity <|-- QoQuestionnaireResponse
        click ProvEntity href "../ProvEntity"
      
      QoQuestionnaireResponse : dct_created
        
      QoQuestionnaireResponse : dct_creator
        
          
    
        
        
        QoQuestionnaireResponse --> "*" FoafAgent : dct_creator
        click FoafAgent href "../FoafAgent"
    

        
      QoQuestionnaireResponse : dct_hasPart
        
          
    
        
        
        QoQuestionnaireResponse --> "*" OwlThing : dct_hasPart
        click OwlThing href "../OwlThing"
    

        
      QoQuestionnaireResponse : dct_isPartOf
        
          
    
        
        
        QoQuestionnaireResponse --> "*" SuloProcess : dct_isPartOf
        click SuloProcess href "../SuloProcess"
    

        
      QoQuestionnaireResponse : dct_modified
        
      QoQuestionnaireResponse : dct_type
        
      QoQuestionnaireResponse : fhir_status
        
          
    
        
        
        QoQuestionnaireResponse --> "1" QoQuestionnaireResponseStatus : fhir_status
        click QoQuestionnaireResponseStatus href "../QoQuestionnaireResponseStatus"
    

        
      QoQuestionnaireResponse : prov_generatedAtTime
        
      QoQuestionnaireResponse : prov_hadPrimarySource
        
          
    
        
        
        QoQuestionnaireResponse --> "*" ProvEntity : prov_hadPrimarySource
        click ProvEntity href "../ProvEntity"
    

        
      QoQuestionnaireResponse : prov_wasAttributedTo
        
          
    
        
        
        QoQuestionnaireResponse --> "1" FoafPerson : prov_wasAttributedTo
        click FoafPerson href "../FoafPerson"
    

        
      QoQuestionnaireResponse : prov_wasGeneratedBy
        
          
    
        
        
        QoQuestionnaireResponse --> "*" SuloProcess : prov_wasGeneratedBy
        click SuloProcess href "../SuloProcess"
    

        
      QoQuestionnaireResponse : qo_hasAnswer
        
          
    
        
        
        QoQuestionnaireResponse --> "1..*" QoAnswer : qo_hasAnswer
        click QoAnswer href "../QoAnswer"
    

        
      QoQuestionnaireResponse : qo_responds
        
          
    
        
        
        QoQuestionnaireResponse --> "1" QoQuestionnaire : qo_responds
        click QoQuestionnaire href "../QoQuestionnaire"
    

        
      QoQuestionnaireResponse : rdfs_comment
        
      QoQuestionnaireResponse : rdfs_label
        
      QoQuestionnaireResponse : saref_hasProperty
        
          
    
        
        
        QoQuestionnaireResponse --> "*" SarefProperty : saref_hasProperty
        click SarefProperty href "../SarefProperty"
    

        
      QoQuestionnaireResponse : saref_hasPropertyValue
        
          
    
        
        
        QoQuestionnaireResponse --> "*" SarefPropertyValue : saref_hasPropertyValue
        click SarefPropertyValue href "../SarefPropertyValue"
    

        
      QoQuestionnaireResponse : saref_hasVersion
        
      
```





## Inheritance
* [OwlThing](OwlThing.md)
    * [ProvEntity](ProvEntity.md)
        * **QoQuestionnaireResponse**



## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [qo_responds](qo_responds.md) | 1 <br/> [QoQuestionnaire](QoQuestionnaire.md) | Links a record instance back to the underlying survey template it answers | direct |
| [qo_hasAnswer](qo_hasAnswer.md) | 1..* <br/> [QoAnswer](QoAnswer.md) | Associates a recorded instance with its constituent individual response value... | direct |
| [prov_wasAttributedTo](prov_wasAttributedTo.md) | 1 <br/> [FoafPerson](FoafPerson.md) | Attribution is the ascribing of an entity to an agent | [ProvEntity](ProvEntity.md) |
| [dct_created](dct_created.md) | 1 <br/> [Datetime](Datetime.md) | The date and time when the questionnaire response was created (when the quest... | [ProvEntity](ProvEntity.md) |
| [dct_modified](dct_modified.md) | 1 <br/> [Datetime](Datetime.md) | The date and time when the questionnaire response was last updated | [ProvEntity](ProvEntity.md) |
| [dct_type](dct_type.md) | * <br/> [Uriorcurie](Uriorcurie.md) | The nature or genre of the resource | [ProvEntity](ProvEntity.md) |
| [dct_hasPart](dct_hasPart.md) | * <br/> [OwlThing](OwlThing.md) | A related resource that is included either physically or logically in the des... | [ProvEntity](ProvEntity.md) |
| [dct_isPartOf](dct_isPartOf.md) | * <br/> [SuloProcess](SuloProcess.md) | Process this questionnaire response instance is part of | [ProvEntity](ProvEntity.md) |
| [prov_generatedAtTime](prov_generatedAtTime.md) | * <br/> [Datetime](Datetime.md) | The time at which an entity was completely created and is available for use | [ProvEntity](ProvEntity.md) |
| [fhir_status](fhir_status.md) | 1 <br/> [QoQuestionnaireResponseStatus](QoQuestionnaireResponseStatus.md) | A code specifying the state of the observation/procedure/questionnaire | [ProvEntity](ProvEntity.md) |
| [dct_creator](dct_creator.md) | * <br/> [FoafAgent](FoafAgent.md) | An entity responsible for making the resource | [ProvEntity](ProvEntity.md) |
| [saref_hasProperty](saref_hasProperty.md) | * <br/> [SarefProperty](SarefProperty.md) | Links a feature kind or a feature of interest to one of its properties | [ProvEntity](ProvEntity.md) |
| [saref_hasPropertyValue](saref_hasPropertyValue.md) | * <br/> [SarefPropertyValue](SarefPropertyValue.md) | Links a feature kind, a feature of interest, or a property of interest, to a ... | [ProvEntity](ProvEntity.md) |
| [saref_hasVersion](saref_hasVersion.md) | 0..1 <br/> [String](String.md) | Links some entity (e | [OwlThing](OwlThing.md) |
| [rdfs_label](rdfs_label.md) | 1..* <br/> [String](String.md) | human-readable version of a resource's name | [OwlThing](OwlThing.md) |
| [rdfs_comment](rdfs_comment.md) | 1..* <br/> [String](String.md) | A textual comment helps clarify the meaning of RDF classes and properties | [OwlThing](OwlThing.md) |
| [prov_hadPrimarySource](prov_hadPrimarySource.md) | * <br/> [ProvEntity](ProvEntity.md) | A primary source for a topic refers to something produced by some agent with ... | [OwlThing](OwlThing.md) |
| [prov_wasGeneratedBy](prov_wasGeneratedBy.md) | * <br/> [SuloProcess](SuloProcess.md) | Generation is the completion of production of a new entity by an activity | [OwlThing](OwlThing.md) |





## Usages

| used by | used in | type | used |
| ---  | --- | --- | --- |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [qo_responds](qo_responds.md) | domain | [QoQuestionnaireResponse](QoQuestionnaireResponse.md) |
| [QoQuestionnaireResponse](QoQuestionnaireResponse.md) | [qo_hasAnswer](qo_hasAnswer.md) | domain | [QoQuestionnaireResponse](QoQuestionnaireResponse.md) |






## Identifier and Mapping Information







### Schema Source


* from schema: https://ns.faqir.org/q-o




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | qo:QuestionnaireResponse |
| native | qo:QoQuestionnaireResponse |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: qo_QuestionnaireResponse
description: A completed or partially completed instance containing recorded values
  collected from a specific execution of a survey instrument.
from_schema: https://ns.faqir.org/q-o
is_a: prov_Entity
slots:
- qo_responds
- qo_hasAnswer
slot_usage:
  dct_created:
    name: dct_created
    description: The date and time when the questionnaire response was created (when
      the questionnaire starts to be answered, not when it's finished).
    mappings:
    - fhir:QuestionnaireResponse.authored
    required: true
  dct_modified:
    name: dct_modified
    description: The date and time when the questionnaire response was last updated.
    mappings:
    - prov:endedAtTime
    required: true
  dct_isPartOf:
    name: dct_isPartOf
    description: Process this questionnaire response instance is part of.
    range: sulo_Process
    required: false
    multivalued: true
  prov_wasAttributedTo:
    name: prov_wasAttributedTo
    range: foaf_Person
    required: true
    multivalued: false
  fhir_status:
    name: fhir_status
    range: qo_QuestionnaireResponseStatus
    required: true
    multivalued: false
class_uri: qo:QuestionnaireResponse

```
</details>

### Induced

<details>
```yaml
name: qo_QuestionnaireResponse
description: A completed or partially completed instance containing recorded values
  collected from a specific execution of a survey instrument.
from_schema: https://ns.faqir.org/q-o
is_a: prov_Entity
slot_usage:
  dct_created:
    name: dct_created
    description: The date and time when the questionnaire response was created (when
      the questionnaire starts to be answered, not when it's finished).
    mappings:
    - fhir:QuestionnaireResponse.authored
    required: true
  dct_modified:
    name: dct_modified
    description: The date and time when the questionnaire response was last updated.
    mappings:
    - prov:endedAtTime
    required: true
  dct_isPartOf:
    name: dct_isPartOf
    description: Process this questionnaire response instance is part of.
    range: sulo_Process
    required: false
    multivalued: true
  prov_wasAttributedTo:
    name: prov_wasAttributedTo
    range: foaf_Person
    required: true
    multivalued: false
  fhir_status:
    name: fhir_status
    range: qo_QuestionnaireResponseStatus
    required: true
    multivalued: false
attributes:
  qo_responds:
    name: qo_responds
    description: Links a record instance back to the underlying survey template it
      answers.
    from_schema: https://ns.faqir.org/q-o
    narrow_mappings:
    - fhir:QuestionnaireResponse.questionnaire
    rank: 1000
    domain: qo_QuestionnaireResponse
    slot_uri: qo:responds
    alias: qo_responds
    owner: qo_QuestionnaireResponse
    domain_of:
    - qo_QuestionnaireResponse
    range: qo_Questionnaire
    required: true
    multivalued: false
  qo_hasAnswer:
    name: qo_hasAnswer
    description: Associates a recorded instance with its constituent individual response
      values.
    from_schema: https://ns.faqir.org/q-o
    narrow_mappings:
    - fhir:QuestionnaireResponse.item.answer
    rank: 1000
    domain: qo_QuestionnaireResponse
    slot_uri: qo:hasAnswer
    alias: qo_hasAnswer
    owner: qo_QuestionnaireResponse
    domain_of:
    - qo_QuestionnaireResponse
    range: qo_Answer
    required: true
    multivalued: true
  prov_wasAttributedTo:
    name: prov_wasAttributedTo
    description: Attribution is the ascribing of an entity to an agent.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    domain: prov_Entity
    slot_uri: prov:wasAttributedTo
    alias: prov_wasAttributedTo
    owner: qo_QuestionnaireResponse
    domain_of:
    - prov_Entity
    range: foaf_Person
    required: true
    multivalued: false
  dct_created:
    name: dct_created
    description: The date and time when the questionnaire response was created (when
      the questionnaire starts to be answered, not when it's finished).
    from_schema: https://ns.faqir.org/q-o
    mappings:
    - fhir:QuestionnaireResponse.authored
    rank: 1000
    slot_uri: dct:created
    alias: dct_created
    owner: qo_QuestionnaireResponse
    domain_of:
    - prov_Entity
    range: datetime
    required: true
  dct_modified:
    name: dct_modified
    description: The date and time when the questionnaire response was last updated.
    from_schema: https://ns.faqir.org/q-o
    mappings:
    - prov:endedAtTime
    rank: 1000
    slot_uri: dct:modified
    alias: dct_modified
    owner: qo_QuestionnaireResponse
    domain_of:
    - prov_Entity
    range: datetime
    required: true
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
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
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
    description: Process this questionnaire response instance is part of.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: dct:isPartOf
    alias: dct_isPartOf
    owner: qo_QuestionnaireResponse
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    inverse: dct_hasPart
    range: sulo_Process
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
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
    domain_of:
    - foaf_Agent
    - sulo_Process
    - prov_Entity
    - qo_Section
    range: qo_QuestionnaireResponseStatus
    required: true
    multivalued: false
    inlined: true
    inlined_as_list: true
  dct_creator:
    name: dct_creator
    description: An entity responsible for making the resource.
    from_schema: https://ns.faqir.org/q-o
    rank: 1000
    slot_uri: dct:creator
    alias: dct_creator
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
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
    owner: qo_QuestionnaireResponse
    domain_of:
    - owl_Thing
    range: sulo_Process
    required: false
    multivalued: true
class_uri: qo:QuestionnaireResponse

```
</details>