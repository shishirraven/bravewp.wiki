# WP Form

## Add Form

Step 1 : Include the Component 

```
import { WpForm } from "bravewp";
```

```
components : {WpForm}
```

Step 2 : Create form Configuration. 

```
 data() {
    return {
      fields: [
        {
          fieldName: "Goals Order",
          fieldKey: "goal_order",
          fieldType: "hidden",
          value: "0",
        },
        {
          fieldName: "Title",
          fieldKey: "title",
          fieldType: "TextField",
          value: "Title",
          validations: [
            {
              type: "required",
              message: "Field is required",
            },
            {
              type: "length",
              minLength: 5,
              maxLength: 200,
              message: "Field must have 5 to 10 characters",
            },
          ],
        },
        {
          fieldName: "First Name",
          fieldKey: "first_name",
          fieldType: "TextField",
          value: "first name",
        },
        {
          fieldName: "Last Name",
          fieldKey: "last_name",
          fieldType: "TextField",
          value: "last name",
        },
        {
          fieldName: "Address",
          fieldKey: "address",
          fieldType: "TextAreaField",
          value: "",
        },
        {
          fieldName: "Email",
          fieldKey: "email",
          fieldType: "TextField",
          value: "",
        },
        // {
        //   fieldName: "Account Type",
        //   fieldKey: "wf_account_type",
        //   fieldType: "WpTaxonomy",
        //   value: [],
        // },
      ],
    };
  },
```


Step 3 : Use on Template. 

```
<WpForm
                @refresh="$refs.repeater.getData(), $refs.bravedialog1.hide()"
                ref="editForm"
    
                :form-attributes="{ parent: 0 }"
                content-type="notes"
                wrapper-element="div"
                class=""
                :fields="fields"
              >
</WpForm>
```


## How to set up the Edit form. 

You can automatically set the value of edit form by accessing setFormValues function using refs as shown below.

> You can reuse the add form also as edit form by just setting the form values using setFormValues function - ($refs.editForm.setFormValues(post))

### Step 1 

Create an object that will contain the data that you wish to set on the form. It could be something like. 
These fields should match the fields on the form. 

```
post = {
          id:1, 
          title : "shishir"
          description : "Developer of BraveWP"
       }

```

### Setup 2
Once you are ready with the post object, you can use $refs to set the values on the edit form. 

```
$refs.editForm.setFormValues(post)
```

Once you set the values based on the id these values will automatically send an update query to Wordpress Rest API. 

