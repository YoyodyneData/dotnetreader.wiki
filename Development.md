This project was developed using the NetBeans IDE.  

The XML files are parsed by searching through the Executable tags for each one that is identified as a Data Flow Task.

Each Data Flow Task contains one or more of the following components:
- OLE DB Source
- Derived Column
- Lookup
- Union All
- OLE DB Destination

The component types are identified by the contactInfo attribute of the Component elements.

# objects
##Components: transformation objects in the data flow.  A Component object in the code consists of the following properties:
- componentType (OLE DB Source, Lookup, Derived Column, etc.)
- name: matches the name in the SSIS package
- Transformations: collection of fields that are transformed within the component.  Used for Lookups, Derived Columns, Unions, etc.
- SQL: for OLE DB Source objects and Lookup objects
- SourceFields: collection of fields retrieved by the source SQL component
- TargetFields: collection of output fields retrieved by the Destination OLE DB object.

### SourceField: contains the original database field name and the metadata name of the source field 

### TargetField: contains the output field name and will be assigned the history of transformations back to the corresponding sourceField 

### OLE DB Source 
The component with contactInfo = "OLE DB Source;Microsoft Corporation;...".
Loop through the nodes properties/property to find the one where the attribute name="SqlCommand".  
The text of the node contains the SQL query.
- parse the sourcefields from the Select statement of the query

Loop through the nodes outputs/output to find the one where the attribute name = "OLE DB Source Output"

Loop through the nodes externalMetadataColumns/externalMetadataColumn.
- get the name of the field
- match it to a source Field 
- create a FieldMapping object 
- set sourceField and Metadata name   

### Lookup: transformation that contains the following objects:
- SQL 

