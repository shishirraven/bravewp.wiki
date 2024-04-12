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
     name: "Quote Name",
     key: "title",
     inputType: "TextField",
     dataType : "String",
     value: ""
},
{
     filterType : "Taxonomy",
     dataType : "String"
     name: "Accounts",
     key: "wf_account_type",
     inputType: "WpTaxonomy",
     value: []
},
{
     filterType : "MetaField",
     dataType : "String"
     name: "Sales Order (SO)",
     key: "sales_order",
     inputType: "TextField",
     value: ""
},
{
    filterType : "MetaField",
    dataType : "Number",
    name: "Quote Status",
    key: "quote_status_id",
    inputType: "SelectField",
    options: [],
    value: ""
},
{
    filterType : "MetaField",
    dataType : "RadioField",
    name: "Quote Type",
    key: "quote_type",
    inputType: "RadioField",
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
    name "Account",
    key: "wf_account",
    inputType: "SelectField",
    options: [{ value: "bg-red-700", label: "Red Color" }],
    value: ""
},
```


![image](https://github.com/shishirraven/bravewp/assets/4470383/05ba2380-cc52-47c5-b631-c4cfe1a52497)

## How to filter the queries by the Author. 

``
GET /wp-json/wp/v2/posts?author=1,2
``