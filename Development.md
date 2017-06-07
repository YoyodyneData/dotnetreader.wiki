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
Components are the transformation objects in the data flow.  A Component object in the code consists of the following properties:
- componentType (OLE DB Source, Lookup, Derived Column, etc.)
- name: matches the name in the SSIS package
- Transformations: collection of fields that are transformed within the component.  Used for Lookups, Derived Columns, Unions, etc.
- SQL: for OLE DB Source objects and Lookup objects
- SourceFields: collection of fields retrieved by the source SQL component
- TargetFields: collection of output fields retrieved by the Destination OLE DB object.


# OLE DB Source 
The component with contactInfo = "OLE DB Source;Microsoft Corporation;...".
Loop through the nodes properties/property to find the one where the attribute name="SqlCommand".  
The text of the node contains the SQL query.

Loop through the nodes outputs/output to find the one where the attribute name = "OLE DB Source Output"

# Transformations
## Lookup 

