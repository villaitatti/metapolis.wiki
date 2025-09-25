# Metapolis Relations System Documentation

## Overview

Metapolis implements a bidirectional relation system between entities. This documentation explains how relations work between `Person` and `Source` entities, providing both technical details and practical guidance for users who will modify these pages.

## Core Concepts

### 1. Bidirectional Relations
Relations in Metapolis are **bidirectional**, meaning when you create a relation from Entity A to Entity B, the system automatically creates the inverse relation from Entity B to Entity A. This ensures data consistency and allows navigation in both directions. This also means that a Relation is independant from the Entities it connects.

### 2. Relation Entities
Relations are not just simple links - they are **first-class entities** with their own properties:
- **Type**: `http://metapolis.com#Relation`
- **Label**: Descriptive text/notes about the relation
- **Domain**: The source entity of the relation
- **Range**: The target entity of the relation

### 3. Domain and Range Pattern
The system uses a **domain/range** pattern where:
- **Domain** (`has_domain`): The entity that "owns" or initiates the relation
- **Range** (`has_range`): The entity that is the target of the relation
- **Inverse properties**: `is_domain_of` and `is_range_of` maintain bidirectionality

## Relation Architecture

```mermaid
graph LR
    S[Source]
    R[Relation]
    P[Person]
    
    S -->|is_domain_of| R
    R -->|has_domain| S
    R -->|has_range| P
    P -->|is_range_of| R
    
    R -.->|Label/Notes| R
```

## Implementation Details

### Person Form - Incoming Relations from Sources

In the [`Person.html`](data/templates/http%3A%2F%2Fmetapolis.com%2Fforms%2FPerson.html:88) template, the relation is defined as:

```json
{
  "id": "entity_is_range_of_relation_source",
  "label": "entity",
  "range": ["http://metapolis.com#Source"],
  "insertPattern": "INSERT {
    $value metapolis_ontology:is_domain_of $subject.
    $subject metapolis_ontology:has_domain $value.
  } WHERE {}",
  "selectPattern": "SELECT ?value ?label WHERE {
    $subject metapolis_ontology:is_range_of $value.
    $value metapolis_ontology:has_domain ?range.
    ?range a metapolis_ontology:Source.
  }",
  "deletePattern": "DELETE {
    $value metapolis_ontology:is_range_of $subject.
    $subject metapolis_ontology:has_domain $value.
  } WHERE {
    $value metapolis_ontology:is_range_of $subject.
    $subject metapolis_ontology:has_domain $value.
  }"
}
```

### Source Form - Outgoing Relations to Persons

In the [`Source.html`](data/templates/http%3A%2F%2Fmetapolis.com%2Fforms%2FSource.html:84) template, the relation is defined as:

```json
{
  "id": "entity_is_domain_of_relation_person",
  "label": "entity", 
  "range": ["http://metapolis.com#Person"],
  "insertPattern": "INSERT { 
    $subject metapolis_ontology:is_domain_of $value. 
    $value metapolis_ontology:has_domain $subject.
  } WHERE {}",
  "selectPattern": "SELECT ?value ?label WHERE { 
    $subject metapolis_ontology:is_domain_of $value. 
    $value metapolis_ontology:has_range ?range. 
    ?range a metapolis_ontology:Person.
  }",
  "deletePattern": "DELETE {  
    $subject metapolis_ontology:is_domain_of $value. 
    $value metapolis_ontology:has_domain $subject.
  } WHERE {
    $subject metapolis_ontology:is_domain_of $value. 
    $value metapolis_ontology:has_domain $subject.
  }"
}
```

## Relation Flow

The diagram above shows the circular relationship pattern where:
- **Source** is the domain of the relation (`is_domain_of`)
- **Relation** has a domain (Source) and range (Person) (`has_domain`, `has_range`)
- **Person** is the range of the relation (`is_range_of`)
- Each **Relation** entity has its own properties (Label/Notes, Type)

This creates a bidirectional system where relations can be navigated from either direction.

## Key Components

### 1. Semantic Form Composite Input
Both forms use [`semantic-form-composite-input`](data/templates/http%3A%2F%2Fmetapolis.com%2Fforms%2FPerson.html:239) to create complex relation entities:

```html
<semantic-form-composite-input
  label="Incoming relation"
  for="entity_is_range_of_relation_source"
  new-subject-template="https://metapolis.com/resource/relation/{{{{raw}}}}{{UUID}}{{{{/raw}}}}"
  parent-subject="{{subject}}"
  fields='[...]'>
```

### 2. Drag and Drop Interface
Relations are created using [`semantic-form-drag-and-drop-input`](data/templates/http%3A%2F%2Fmetapolis.com%2Fforms%2FPerson.html:307):

```html
<semantic-form-drag-and-drop-input
  for='relation_has_domain_source'
  nested-form-template='{{{{raw}}}}{{> metapolis_forms:Source nested=true editable=true mode="new" }}{{{{/raw}}}}'
  label="Source">
```

### 3. Nested Form Templates
When creating new related entities, the system uses nested form templates that allow creating new entities inline.

## SPARQL Pattern Analysis

### Insert Patterns
- Create bidirectional links between entities
- Establish both `has_domain`/`is_domain_of` and `has_range`/`is_range_of` relationships
- Ensure data consistency through symmetric property assertions

### Select Patterns  
- Query for existing relations using the appropriate direction
- Filter by entity type to ensure type safety
- Return both the related entity and its label for display

### Delete Patterns
- Remove all bidirectional triples when a relation is deleted
- Maintain referential integrity by cleaning up inverse properties

## User Guide for Modifying Relations

### Adding a New Entity Type to Relations

1. **Define the relation field** in the target entity's form:
```json
{
  "id": "entity_is_range_of_relation_newtype",
  "range": ["http://metapolis.com#NewType"],
  "insertPattern": "INSERT { $value metapolis_ontology:is_domain_of $subject. $subject metapolis_ontology:has_domain $value. } WHERE {}",
  // ... other patterns
}
```

2. **Add the corresponding inverse relation** in the new entity type's form:
```json
{
  "id": "entity_is_domain_of_relation_targettype", 
  "range": ["http://metapolis.com#TargetType"],
  // ... symmetric patterns
}
```

3. **Create the UI components** using the same pattern as existing relations.

### Modifying Relation Properties

To add new properties to relations, modify the `fields` array in the [`semantic-form-composite-input`](data/templates/http%3A%2F%2Fmetapolis.com%2Fforms%2FPerson.html:245):

```json
{
  "iri": "http://metapolis.com/ontology/new_property",
  "id": "new_property",
  "label": "New Property",
  "insertPattern": "INSERT { $subject <http://metapolis.com/ontology/new_property> $value } WHERE {}",
  "selectPattern": "SELECT $value WHERE { $subject <http://metapolis.com/ontology/new_property> $value }",
  "deletePattern": "DELETE { $subject <http://metapolis.com/ontology/new_property> $value } WHERE { $subject <http://metapolis.com/ontology/new_property> $value }"
}
```

### Best Practices

1. **Always maintain bidirectionality** - Every relation should be queryable from both directions
2. **Use consistent naming** - Follow the `entity_is_[domain|range]_of_relation_[targettype]` pattern
3. **Include proper type checking** - Use type filters in select patterns for data integrity
4. **Test both directions** - Verify that relations appear correctly in both entity forms
5. **Use meaningful labels** - Provide clear descriptions for relation types and notes fields

## Troubleshooting

### Common Issues

1. **Relations not appearing**: Check that both insert and select patterns are correctly defined
2. **Bidirectionality broken**: Ensure inverse properties are properly maintained in SPARQL patterns
3. **Type mismatches**: Verify that range restrictions match the actual entity types
4. **UI not updating**: Check that the form field IDs match between the field definition and UI components

### Debugging Relations

Use SPARQL queries to inspect the relation structure:

```sparql
# Find all relations for a specific entity
SELECT ?relation ?domain ?range ?label WHERE {
  ?relation a <http://metapolis.com#Relation> .
  ?relation <http://metapolis.com#has_domain> ?domain .
  ?relation <http://metapolis.com#has_range> ?range .
  OPTIONAL { ?relation <http://www.w3.org/2000/01/rdf-schema#label> ?label }
  FILTER(?domain = <your-entity-uri> || ?range = <your-entity-uri>)
}
```

## Conclusion

The Metapolis relation system provides a robust, bidirectional way to connect entities while maintaining data integrity and providing intuitive user interfaces. By following the patterns established in the Person and Source forms, you can extend this system to support relations between any entity types in your domain model.