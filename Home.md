# How to guides. 

How to install. 

```
npm install bravewp
```

# Repeater with sortable. 

## How to Repeat items

```

      <WpRepeaterWithSortable
        content-type="notes"
        v-slot="{ post, deleteItem }"
        :perpage="100"
        ref="repeater"
        @isloading="loading = true"
        @isloaded="loading = false"
        :simpleAttributes="simpleAttributes"
        :orderBy="{ direction: 'asc', fieldKey: 'goal_order' }"
      >

     {{ post.id }}
     {{ post.title.rendered }}
     <div @click.stop="deleteItem(post), hide()">Delete</div>
     <div @click.stop="$refs.bravedialog1.show(),$refs.editForm.setFormValues(post);">Edit</div>
   
      </WpRepeaterWithSortable>

```

## Sample Scripit part. 

```
<script>
import _ from "lodash";
import BraveThemeSwitcher from "@/components/brave/BraveThemeSwitcher.vue";
import WpRepeater from "@/components/wp/WpRepeaterWithSortable.vue";
import { WpForm, WpRepeaterWithSortable } from "bravewp";
export default {
  components: {
    BraveThemeSwitcher,
    WpRepeater,
    WpForm,
    WpRepeaterWithSortable,
  },
  watch : {
    mainSearch: _.debounce(function (val) {
      // if(val.length < 3) return;
      if(val=="")
      {
        delete this.searchResultToSend.parent;
        this.searchResultToSend = {
          // status: "private",
          search: val,
          parent: 0,
          _fields: 'id,title,excerpt,featured_media',
        };
        return;
      }
      else
      {
        delete this.searchResultToSend.parent;
        this.searchResultToSend = {
        // status: "private",
        search: val,
        //  parent: 0,
        _fields: 'id,title,excerpt,featured_media',
      };
      // unset parent from this.searchResultToSend not setting to zero but removing it
   
      }


     
    }, 300)
  },
  computed: {
    simpleAttributes() {
      return this.searchResultToSend;
    },

    // :simple-attributes="{
    //       parent: 0,
    //       _fields: 'id,title,excerpt,featured_media',
    //     }"
  },
  data() {
    return {
     searchResultToSend : {
          // status: "private",
          search: "",
          parent: 0,
          _fields: 'id,title,excerpt,featured_media',
        },
      mainSearch : "",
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
};
</script>

```

## Search Code. 

```
 <!-- search bar -->
      <div class="flex items-center">   
    <label for="simple-search" class="sr-only">Search</label>
    <div class="relative w-full">
        <div class="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none">
            <svg aria-hidden="true" class="w-5 h-5 text-gray-500 dark:text-gray-400" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M8 4a4 4 0 100 8 4 4 0 000-8zM2 8a6 6 0 1110.89 3.476l4.817 4.817a1 1 0 01-1.414 1.414l-4.816-4.816A6 6 0 012 8z" clip-rule="evenodd"></path></svg>
        </div>
        <input type="text" v-model="mainSearch" id="simple-search" class="bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-blue-500 focus:border-blue-500 block w-full pl-10 p-2.5  dark:bg-gray-700 dark:border-gray-600 dark:placeholder-gray-400 dark:text-white dark:focus:ring-blue-500 dark:focus:border-blue-500" placeholder="Search" required>
      </div>
 
  </div>
```

## How to Delete item. 
Note : It already has a confirmation dialog

```
  <WpRepeater
            v-if="baseStore.workspace_edit_id"
            content-type="collaborators"
            v-slot="{ post, deleteItem, deleteById }"
            :perpage="100"
            ref="repeater"
            @isloading="loading = true"
            @isloaded="loading = false"
            :conditions="condition"
            :orderBy="{ direction: 'asc', fieldKey: 'id' }"
          >

              <div @click="deleteById(post.id)" class="cursor-pointer hover:text-slate-100 hidden group-hover:block hover:bg-red-500 p-3 rounded-lg" >
                 Delete 
              </div>

 </WpRepeater>

```



