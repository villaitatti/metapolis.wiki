# Metapolis Detailed Setup Guide

This comprehensive guide provides detailed instructions for setting up and configuring Metapolis with ResearchSpace.

## Table of Contents

1. [Step 1: Import Resource Configurations](#step1)
   - [1.1 Navigate to Data Import](#step1-1)
   - [1.2 Download Configuration Files](#step1-2)
   - [1.3 Import Configuration Files](#step1-3)
   - [1.4 Verify Configuration Import](#step1-4)
   - [1.5 Understanding the Configuration](#step1-5)
2. [Step 2: Setup Database](#step2)
   - [2.1 Clone Setup Repository](#step2-1)
   - [2.2 Follow Database Setup Guide](#step2-2)
   - [2.3 Service Configuration](#step2-3)
3. [Step 3: Test Database Queries](#step3)
   - [3.1 Access SPARQL Endpoint](#step3-1)
   - [3.2 Test Query](#step3-2)
   - [3.3 Configure Metapolis with Ephedra](#step3-3)
   - [3.4 Test Federated Query](#step3-4)
4. [Step 4: Explore Metapolis](#step4)
5. [Next Steps](#next-steps)
6. [Troubleshooting](#troubleshooting)

## Step 1: Import Resource Configurations

First, we need to add the resource configurations that define the main Metapolis entity types.

### 1.1 Navigate to Data Import

Go to the Data Import & Export page using one of these methods:
- **Direct URL:** Navigate to `resource/Admin:DataImportExport`
- **Via Settings:** Click the settings button (cog icon) in the top right, then select the second panel "Data Import & Download"

### 1.2 Download Configuration Files

Download the configuration files from the Metapolis setup repository:

> **Configuration Files:** Get the files from `metapolis_setup/configurations` folder in the GitHub repository.

#### Configuration Files Overview

The `configurations/` folder contains two essential files:

##### Metapolis_Entity.trig

This file contains the complete set of Metapolis entity configurations, including:

- **Entity Definitions:** Configurations for all four main Metapolis entities:
  - `Metapolis_Building` - Building entity configuration
  - `Metapolis_Event` - Event entity configuration
  - `Metapolis_Person` - Person entity configuration
  - `Metapolis_Source` - Source entity configuration

- **Form Connections:** Links each entity to its corresponding semantic form:
  - Building → `metapolis_forms:Building`
  - Event → `metapolis_forms:Event`
  - Person → `metapolis_forms:Person`
  - Source → `metapolis_forms:Source`

- **Ontology Mappings:** Connects entities to their ontology classes
- **Navigation Integration:** Configures entities to appear in the ResearchSpace Finder interface
- **Search Configuration:** Sets up list view for entity browsing
- **Metadata Tracking:** Records creation and modification history using CIDOC-CRM

##### Metapolis_Ontology.trig

This file defines the Metapolis ontology structure:

- **Base Entity:** `metapolis_ontology:Metapolis_Entity` - The root class for all Metapolis entities
- **Entity Classes:** Four main entity types that inherit from the base entity:
  - `metapolis_ontology:Building` - Represents physical structures
  - `metapolis_ontology:Event` - Represents historical events
  - `metapolis_ontology:Person` - Represents historical persons
  - `metapolis_ontology:Source` - Represents documentary sources
- **OWL Compliance:** Proper OWL ontology structure with class hierarchies
- **Multilingual Labels:** English labels for all entity types
- **Namespace Definition:** Uses `http://metapolis.com#` as the base namespace

### 1.3 Import Configuration Files

1. On the Data Import & Download page, locate the file upload area
2. **Important:** Check the **"Keep source named graphs"** checkbox to ensure readability in the graph database
3. Upload both configuration files from the `configurations/` folder:
   - **First:** Upload `Metapolis_Ontology.trig` (defines the ontology structure)
   - **Second:** Upload `Metapolis_Entity.trig` (defines entity configurations)
   - You can drag and drop each file into the upload area, or click to select and upload them individually

> **Import Order:** Import the ontology file first, then the entity configurations. This ensures proper dependency resolution.

### 1.4 Verify Configuration Import

After importing the configurations:

1. Go to the home page by clicking the "Home" link in the breadcrumbs (top left)
2. Open the Finder sidebar (top left)
3. You should now see the Metapolis entity types:
   - **Event** - Historical events and activities
   - **Person** - People and actors
   - **Building** - Architectural structures
   - **Source** - Archival sources and documents

> **Success!** You have successfully imported the main Metapolis entity configurations and ontology. The system now includes:
> - Complete entity type definitions with CIDOC-CRM compliance
> - Semantic forms for data entry (Building, Event, Person, Source)
> - Finder navigation integration
> - Ontology-based data validation

### 1.5 Understanding the Configuration

After successful import, the configurations enable:

- **Entity Management:** Create and edit Metapolis entities through semantic forms
- **Data Validation:** Ensure data consistency through ontology constraints
- **Navigation:** Access entities through the Finder interface
- **Relationships:** Link entities together using CIDOC-CRM properties
- **Metadata Tracking:** Automatic creation and modification timestamps

#### Form Field Definitions

Each entity type includes a semantic form with specific field definitions. Here's an example of the **Building** form structure:

##### Building Form Fields

###### building_name
- **Label:** "Name"
- **Type:** Text input
- **Insert Pattern:** `INSERT { $subject <http://metapolis.com/ontology/building_name> $value } WHERE {}`
- **Select Pattern:** `SELECT $value WHERE { $subject <http://metapolis.com/ontology/building_name> $value }`
- **Delete Pattern:** `DELETE { $subject <http://metapolis.com/ontology/building_name> $value } WHERE { $subject <http://metapolis.com/ontology/building_name> $value }`

###### building_function
- **Label:** "Function"
- **Type:** Select dropdown with predefined options (Religious, Government, Cultural, Commercial, Residential, Educational, Military, Industrial, Other)
- **Insert Pattern:** `INSERT { $subject <http://metapolis.com/ontology/building_function> $value } WHERE {}`
- **Select Pattern:** `SELECT $value WHERE { $subject <http://metapolis.com/ontology/building_function> $value }`
- **Delete Pattern:** `DELETE { $subject <http://metapolis.com/ontology/building_function> $value } WHERE { $subject <http://metapolis.com/ontology/building_function> $value }`

###### building_coordinates
- **Label:** "Coordinates"
- **Type:** Text input for geographic coordinates (latitude, longitude)
- **Format:** Decimal degrees (e.g., "43.7731, 11.2560")
- **Insert Pattern:** `INSERT { $subject <http://metapolis.com/ontology/building_coordinates> $value } WHERE {}`
- **Select Pattern:** `SELECT $value WHERE { $subject <http://metapolis.com/ontology/building_coordinates> $value }`
- **Delete Pattern:** `DELETE { $subject <http://metapolis.com/ontology/building_coordinates> $value } WHERE { $subject <http://metapolis.com/ontology/building_coordinates> $value }`

###### building_description
- **Label:** "Description"
- **Type:** Textarea for detailed descriptions
- **Insert Pattern:** `INSERT { $subject <http://metapolis.com/ontology/building_description> $value } WHERE {}`
- **Select Pattern:** `SELECT $value WHERE { $subject <http://metapolis.com/ontology/building_description> $value }`
- **Delete Pattern:** `DELETE { $subject <http://metapolis.com/ontology/building_description> $value } WHERE { $subject <http://metapolis.com/ontology/building_description> $value }`

> **Field Definitions:** Similar field definition patterns are used for Person (name, surname, patronymic, birth/death dates), Event (title, description), and Source (title, date, author) forms. Each field includes complete SPARQL patterns for data persistence and retrieval.

## Step 2: Connect the Database 

Next, we need to connect Metapolis to the PostGIS database for geospatial data.

### 2.1 Database Setup 

The Docker Compose setup has already started the PostGIS database, but we need to add sample data:

> **Sample Data:** Follow the database setup instructions in the full documentation to populate your PostGIS database with sample geospatial data.

### 2.2 Service Configuration

The database connection is configured through the service file located at:
`config/services/metapolis-ephedra.ttl`

This file contains pre-configured queries for accessing geospatial data from your PostgreSQL database.

## Step 3: Test Database Queries

You can test the database connection using the built-in SPARQL endpoint.

### 3.1 Access SPARQL Endpoint

1. Navigate to `/sparql` URL in your ResearchSpace instance
2. Select the **"metapolis"** repository from the dropdown

### 3.2 Test Query

Try this example query to retrieve building data:

```sparql
PREFIX rs_sql_sail: <http://www.researchspace.org/resource/system/sql#>
PREFIX metapolis_sql: <http://www.researchspace.org/resource/system/service/metapolis_sql#>

SELECT * WHERE {
  ?s rs_sql_sail:hasQueryId "all_buildings";
     metapolis_sql:building_id ?building_id;
     metapolis_sql:name ?name;
     metapolis_sql:function ?function;
     metapolis_sql:wkt ?wkt   
}
```

This query should return building data with their geometric information (WKT format) if your database is properly configured and populated.

### 3.3 Configure Metapolis with Ephedra

To enable querying Metapolis data from outside the "metapolis" repository, you need to add it to the Ephedra federation configuration:

1. Navigate to the **System Configurations** page in administration
2. Go to **Repositories** section
3. Find the `fedsail:member` configuration
4. Append the following configuration after the last element (note the comma is important):

```
[
      ephedra:delegateRepositoryID "metapolis";
      ephedra:serviceReference <http://www.researchspace.org/resource/system/repository/federation#metapolis>
]
```

5. Update the configuration to save changes

### 3.4 Test Federated Query

Now you can test the database connection using the **ephedra** repository instead of the metapolis repository directly:

1. Navigate to `/sparql` URL in your ResearchSpace instance
2. Select the **"ephedra"** repository from the dropdown
3. Use this federated query to retrieve building data:

```sparql
PREFIX rs_sql_sail: <http://www.researchspace.org/resource/system/sql#>
PREFIX metapolis_sql: <http://www.researchspace.org/resource/system/service/metapolis_sql#>

SELECT * WHERE {
  SERVICE <http://www.researchspace.org/resource/system/repository/federation#metapolis> {
   ?s rs_sql_sail:hasQueryId "all_buildings";
      metapolis_sql:building_id ?building_id;
      metapolis_sql:name ?name;
      metapolis_sql:function ?function;
      metapolis_sql:wkt ?wkt
  }
}
```

This federated query allows you to access Metapolis data from outside the "metapolis" repository, enabling broader integration with other data sources in your ResearchSpace instance.

> **Federation Benefits:** By configuring Metapolis with Ephedra, you can combine geospatial data with other repositories in federated queries, enabling complex cross-repository analysis and visualization.

## Step 4: Explore Metapolis 

Once everything is set up, you can start exploring Metapolis features:

- **Create Entities:** Use the Finder sidebar to create new Events, People, Buildings, and Sources
- **Visualize Data:** Access the map visualization components to see your geospatial data
- **Link Sources:** Connect archival sources to geographical locations
- **Analyze Relationships:** Explore spatial and temporal relationships in your data

## Next Steps

### Full Documentation
Explore comprehensive guides, API references, and advanced configuration options at [https://github.com/villaitatti/metapolis](https://github.com/villaitatti/metapolis)

### Map Visualization
Learn how to create custom map visualizations and configure advanced features in the [project wiki](https://github.com/villaitatti/metapolis/wiki)

## Troubleshooting

### Common Issues
- **Configurations not visible:** Make sure you checked "Keep source named graphs" during import
- **Database connection errors:** Verify your PostGIS database is running and accessible
- **Empty query results:** Ensure your database contains sample data
- **SPARQL errors:** Check that you've selected the "metapolis" repository

### Getting Help
If you encounter issues:
- Check the [GitHub Issues](https://github.com/villaitatti/metapolis/issues) for known problems
- Review the full documentation for detailed setup instructions
- Ensure all prerequisites are properly installed and configured

---

**Metapolis** - Spatializing Histories through Archival Sources

Funded by the National Endowment for the Humanities (NEH) | Project Director: Lukas Klic