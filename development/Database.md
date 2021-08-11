# Database Know-How

## Naming Schemas Keys
The naming schema is based on the default behaviour of Postgresql if you create an unnamed foreign constraint:

### Foreign Keys
#### Entity Tables
- Schema: [referencing table name]\_[referencing column name]\_fkey
- Example: `asset_type_template_asset_type_id_fkey`

#### Mapping Tables
Because of the long names of mapping tables, the foreign key names gets too long based on the preceding schema. Thus, follow this one:

- Schmea: [referencing column name]\_fkey
- Example: `asset_type_id_fkey`

### Unique Constraints

- Schema: [current table]\_[current column]\_key
- Example: `asset_series_connectivity_settings_id_key`


## Generation of database schema 
This means to be a helper for writing Flyway migrations. Therefore, the schema generation is configured in the `application-dev.yaml` file and will output to the `fusionbackend/target/database_helper/database_schema_diff.sql`. You can use the output for copy&paste parts of it to the Flyway migration you have to write to. 

Remember:
   - Content to the diff output file is always appended for every start of the application. 
   - You can delete the file every time. It will be regenerated at application start.
   - The output lists update and or create statements as a result of the calculation of the differences between the JPA mappings of the Java enteties and the current database schema.
