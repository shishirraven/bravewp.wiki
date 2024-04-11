# Supported Types and Input Types for the Filter. 

## filterType - Attribute

1. Basic - for Meta fields such as Title
2. MetaField - For Custom Meta Fields 
3. Date - For Post Dates
4. Taxonomy - For Taxonomy. 

## Input Types Selected. 

1. Text Field. - String, Number, Email
2. Select Field 
3. Radio Field
4. Checkbox Field. 
5. Taxonomy Field. 
6. Date Time Field
7. Time Field

------------------------------------------------------------

```
Title 
{
     filterType : "Basic",
     fieldName: "Quote Name",
     fieldKey: "title",
     inputType: "TextField",
     dataType : "String"
     value: ""
},
{
     filterType : "Taxonomy",
     dataType : "String"
     fieldName: "Accounts",
     fieldKey: "wf_account_type",
     fieldType: "WpTaxonomy",
     value: []
},
{
     filterType : "MetaField",
     dataType : "String"
     fieldName: "Sales Order (SO)",
     fieldKey: "sales_order",
     fieldType: "TextField",
     value: ""
},
{
    filterType : "MetaField",
    dataType : "Number"
    fieldName: "Quote Status",
    fieldKey: "quote_status_id",
    fieldType: "SelectField",
    options: [],
    value: ""
},
{
    filterType : "MetaField",
    dataType : "RadioField",
    fieldName: "Quote Type",
    fieldKey: "quote_type",
    fieldType: "RadioField",
     options: [
            	{ value: "account", label: "Account" },
            	{
              		value: "standalone",
              		label: "Standalone ( not associated with an account )",
            	},
              ],
    value: ""
},
{
    filterType : "MetaField",
    dataType : "RadioField",
    fieldName: "Account",
    fieldKey: "wf_account",
    fieldType: "SelectField",
    options: [{ value: "bg-red-700", label: "Red Color" }],
    value: ""
},
```