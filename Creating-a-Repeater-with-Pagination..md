# Pagination Basic. 

```
 <WpRepeater
                content-type="popular-app"
                v-slot="{ post, deleteItem, deleteById }"
                 :perpage="100"
              >
{{post}}
 </WpRepeater>
```



```
<template>
    
  
    <BraveSideSheet

      ref="process"
      :noEffectOnDesktop="true"
      class="bg-slate-200 dark:bg-slate-900 flex-grow"
      v-model:state="baseStore.panelState.process"
      sheet-width="100%"
      v-slot="{ close }"
    >
  
  
  
    <div class="h-screen  border-r border-slate-800 flex flex-col">
  
       <!-- Back Button -->
       <div
          @click="$router.push({ name: 'Home' })"
          class="flex cursor-pointer items-center gap-2 bg-slate-800 p-5 font-semibold text-slate-200"
        >
          <div>
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="16"
              height="16"
              fill="currentColor"
              class="bi bi-chevron-left"
              viewBox="0 0 16 16"
            >
              <path
                fill-rule="evenodd"
                d="M11.354 1.646a.5.5 0 0 1 0 .708L5.707 8l5.647 5.646a.5.5 0 0 1-.708.708l-6-6a.5.5 0 0 1 0-.708l6-6a.5.5 0 0 1 .708 0z"
              />
            </svg>
          </div>
          <div>2. Process</div>
        </div>
        <!-- /Back Button -->
  
  

<!-- Displaying all the Records -->

Hello   
{{ baseStore.workspace_edit_id }}world

<WpRepeater
   
            content-type="generated_articles"
            v-slot="{ post, deleteItem, deleteById }"
        
            ref="repeater123"
            @isloading="loading = true"
            @isloaded="loading = false"
            :orderBy="orderBy"
            :perpage="perpage"
            :page="page"
            v-on:totalpages="totalpages = $event"
            v-on:totalitems="totalItems = $event"
           
          >
            <div
              @click="
                close(),
                  ((baseStore.panelState.workspace = 'open'),
                  (baseStore.workspace_edit_id = post.id))
              "
              class="flex cursor-pointer items-center gap-3 px-5 py-4 text-slate-100 hover:bg-gray-800 group"
            >
              
              <div class="flex-grow font-semibold flex flex-col">
                <div>
                  {{ post.title.rendered }}
                  <!-- {{ post.id }} -->
                </div>
              </div>
         
              <div @click.stop="deleteById(post.id)" class="cursor-pointer hover:text-slate-100 hidden group-hover:block hover:bg-red-500 p-3 rounded-lg" >
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-trash3-fill" viewBox="0 0 16 16">
                  <path d="M11 1.5v1h3.5a.5.5 0 0 1 0 1h-.538l-.853 10.66A2 2 0 0 1 11.115 16h-6.23a2 2 0 0 1-1.994-1.84L2.038 3.5H1.5a.5.5 0 0 1 0-1H5v-1A1.5 1.5 0 0 1 6.5 0h3A1.5 1.5 0 0 1 11 1.5Zm-5 0v1h4v-1a.5.5 0 0 0-.5-.5h-3a.5.5 0 0 0-.5.5ZM4.5 5.029l.5 8.5a.5.5 0 1 0 .998-.06l-.5-8.5a.5.5 0 1 0-.998.06Zm6.53-.528a.5.5 0 0 0-.528.47l-.5 8.5a.5.5 0 0 0 .998.058l.5-8.5a.5.5 0 0 0-.47-.528ZM8 4.5a.5.5 0 0 0-.5.5v8.5a.5.5 0 0 0 1 0V5a.5.5 0 0 0-.5-.5Z"/>
                </svg>
              </div>
            </div>
          </WpRepeater>
          
              <WpPaginate
                :perpage="perpage"
                :intialpage="page"
                :total="totalItems"
                :totalpages="totalpages"
                @page-changed="page = $event"
              ></WpPaginate>
  
  
      <!-- STATUS BAR -->
      <div class="px-5 py-2 flex items-center bg-slate-800 my-5" v-if="total>0" >
          <div class="">
          {{ totalSelected }} Selected of {{ total }} </div> 
          <!-- SMALL BUTTON IN TAILWIND -->
          <div class="text-right flex-grow">
  
              <button @click="toggleSelectAll()" type="submit"
              class="text-white   bg-blue-700 hover:bg-blue-800 focus:ring-4 ml-5
              focus:outline-none focus:ring-blue-300 font-medium rounded-lg text-sm px-4 py-1 dark:bg-blue-600
              dark:hover:bg-blue-700 dark:focus:ring-blue-800">
              Selected All {{ total }}
          </button>
      </div>
      </div>
  
      <!-- Loader -->
  <!-- if loading -->
  <div role="status" class="flex flex-col gap-5 justify-center items-center my-10" v-show="loading">
      <svg
        aria-hidden="true"
        class="w-24 h-24 mr-2 text-gray-200 animate-spin dark:text-gray-600 fill-blue-600"
        viewBox="0 0 100 101"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <path
          d="M100 50.5908C100 78.2051 77.6142 100.591 50 100.591C22.3858 100.591 0 78.2051 0 50.5908C0 22.9766 22.3858 0.59082 50 0.59082C77.6142 0.59082 100 22.9766 100 50.5908ZM9.08144 50.5908C9.08144 73.1895 27.4013 91.5094 50 91.5094C72.5987 91.5094 90.9186 73.1895 90.9186 50.5908C90.9186 27.9921 72.5987 9.67226 50 9.67226C27.4013 9.67226 9.08144 27.9921 9.08144 50.5908Z"
          fill="currentColor"
        />
        <path
          d="M93.9676 39.0409C96.393 38.4038 97.8624 35.9116 97.0079 33.5539C95.2932 28.8227 92.871 24.3692 89.8167 20.348C85.8452 15.1192 80.8826 10.7238 75.2124 7.41289C69.5422 4.10194 63.2754 1.94025 56.7698 1.05124C51.7666 0.367541 46.6976 0.446843 41.7345 1.27873C39.2613 1.69328 37.813 4.19778 38.4501 6.62326C39.0873 9.04874 41.5694 10.4717 44.0505 10.1071C47.8511 9.54855 51.7191 9.52689 55.5402 10.0491C60.8642 10.7766 65.9928 12.5457 70.6331 15.2552C75.2735 17.9648 79.3347 21.5619 82.5849 25.841C84.9175 28.9121 86.7997 32.2913 88.1811 35.8758C89.083 38.2158 91.5421 39.6781 93.9676 39.0409Z"
          fill="currentFill"
        />
      </svg>
      <span class="sr-only2">Loading...</span>
    </div>
  
      <!-- /STATUS BAR -->
     
      <div class="flex-grow overflow-auto">
        <!-- People  -->
  
        <div  v-for="(ideabox,index) in ideas" :key="index" >
  
        <div v-for="(idea,index2) in ideabox" :key="index2" @click="(baseStore.panelState.person = 'open')"
         class="group relative flex px-5 gap-4 items-center cursor-pointer hover:bg-slate-950 py-3 ">
            <div class="">
              <div>
               
                <input  id="checked-checkbox" type="checkbox" v-model="idea.checked" class="w-7 h-7 rounded-full text-blue-600 bg-gray-100 border-gray-300  focus:ring-blue-500 dark:focus:ring-blue-600 dark:ring-offset-gray-800 focus:ring-2 dark:bg-gray-700 dark:border-gray-600"></div>
            </div>
            <div class="flex-grow">
              <div class="text- text-slate-300">{{idea.sentence  }}</div>
              <div class="text-sm hidden md:visible text-slate-700 break-all">{{ idea.url }}</div>
            </div>
            <!-- Tool bar -->
            <div class="absolute right-3 top-3 group-hover:flex gap-2 hidden ">
                <div class="h-8 w-8 rounded-lg bg-slate-800 items-center justify-center flex">
  
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-pencil-square" viewBox="0 0 16 16">
    <path d="M15.502 1.94a.5.5 0 0 1 0 .706L14.459 3.69l-2-2L13.502.646a.5.5 0 0 1 .707 0l1.293 1.293zm-1.75 2.456-2-2L4.939 9.21a.5.5 0 0 0-.121.196l-.805 2.414a.25.25 0 0 0 .316.316l2.414-.805a.5.5 0 0 0 .196-.12l6.813-6.814z"/>
    <path fill-rule="evenodd" d="M1 13.5A1.5 1.5 0 0 0 2.5 15h11a1.5 1.5 0 0 0 1.5-1.5v-6a.5.5 0 0 0-1 0v6a.5.5 0 0 1-.5.5h-11a.5.5 0 0 1-.5-.5v-11a.5.5 0 0 1 .5-.5H9a.5.5 0 0 0 0-1H2.5A1.5 1.5 0 0 0 1 2.5v11z"/>
  </svg>
                </div>
                <div class="h-8 w-8 rounded-lg bg-slate-800 items-center justify-center flex">
  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-trash3" viewBox="0 0 16 16">
    <path d="M6.5 1h3a.5.5 0 0 1 .5.5v1H6v-1a.5.5 0 0 1 .5-.5ZM11 2.5v-1A1.5 1.5 0 0 0 9.5 0h-3A1.5 1.5 0 0 0 5 1.5v1H2.506a.58.58 0 0 0-.01 0H1.5a.5.5 0 0 0 0 1h.538l.853 10.66A2 2 0 0 0 4.885 16h6.23a2 2 0 0 0 1.994-1.84l.853-10.66h.538a.5.5 0 0 0 0-1h-.995a.59.59 0 0 0-.01 0H11Zm1.958 1-.846 10.58a1 1 0 0 1-.997.92h-6.23a1 1 0 0 1-.997-.92L3.042 3.5h9.916Zm-7.487 1a.5.5 0 0 1 .528.47l.5 8.5a.5.5 0 0 1-.998.06L5 5.03a.5.5 0 0 1 .47-.53Zm5.058 0a.5.5 0 0 1 .47.53l-.5 8.5a.5.5 0 1 1-.998-.06l.5-8.5a.5.5 0 0 1 .528-.47ZM8 4.5a.5.5 0 0 1 .5.5v8.5a.5.5 0 0 1-1 0V5a.5.5 0 0 1 .5-.5Z"/>
  </svg>
                </div>
                
            </div>
        </div>
      </div>
        <!-- /people -->
  
  
      
      </div>
       <!-- Button to add selected -->
       <div class="relative">
          <transition name="slide-up">
               <div class=" bg-slate-700 w-full text-center translate-y-" v-if="totalSelected!=0">
                  <button @click="insertDataToWordPressCPT()" type="submit"
                  class="text-white   bg-blue-700 hover:bg-blue-800 focus:ring-4 mx-5 my-3
                  focus:outline-none focus:ring-blue-300 font-medium rounded-lg text-sm px-4 py-2 dark:bg-blue-600
                  dark:hover:bg-blue-700 dark:focus:ring-blue-800">
                  Add {{ totalSelected }} Selected for Processing
              </button>
              
          </div>
      </transition>
  </div>
    </div>
    </BraveSideSheet>
  </template>
  <script>
  import { BraveSideSheet } from "bravevue";
  import StoreMixin from "../mixins/StoreMixin";
  import { WpForm, WpRecord, WpRepeater, BraveFilter,WpPaginate } from "bravewp";
  export default {
    mixins: [StoreMixin],
    components: {
      BraveSideSheet,
      WpForm,
      WpRecord,
      WpRepeater,
      WpPaginate,
      BraveFilter,
    },
    computed: {
      condition() {
          var space_id = this.baseStore.workspace_edit_id
          if(!space_id)
          {
              space_id=0;
          }
        return {
          0: {
            key: "space_id",
            compare: "=",
            value: space_id,
          },
          relation: "or",
        };
      },
    },
    data() {
      return {
        totalpages: 0,
      totalItems: 0,
      perpage: 10,
      page: 1,
        orderBy:{ direction: 'asc', fieldKey: 'id' },
        ideas: [],
        compitition_url : "https://www.iamshishir.com",
        filters: {
          relation: "or",
          conditions: [],
        },
        filterFields: [
          // {
          //   key: "first_name",
          //   name: "First Name",
          //   type: "String",
          // },
          // {
          //   key: "age",
          //   name: "Age",
          //   type: "number",
          // },
          // {
          //   key: "last_name",
          //   name: "Last Name",
          //   type: "String",
          // },
          {
            key: "email",
            name: "Email",
            type: "String",
          },
          {
            key: "Phonenumber",
            name: "Phone Number",
            type: "String",
          },
          {
            name: "Account Type",
            key: "wf_account_type",
            type: "WpTaxonomy",
            value: [],
          },
        ],
        loading: false,
      };
    },
    computed : {
      total() {
        var flatItems = this.ideas.flat();
        // get count of checked items
          return flatItems.length;
      },
      totalSelected() {
        var flatItems = this.ideas.flat();
        // get count of checked items
          return flatItems.filter(item => item.checked).length;
      },
    },
    methods: {
      toggleSelectAll() {
        var flatItems = this.ideas.flat();
        // get count of checked items
        var checkedCount = flatItems.filter(item => item.checked).length;
        // if all checked, uncheck all
        if (checkedCount === flatItems.length) {
          flatItems.forEach(item => item.checked = false);
        } else {
          // otherwise check all
          flatItems.forEach(item => item.checked = true);
        }
      },
      selectAll() {
        var flatItems = this.ideas.flat();
        // get count of checked items
        var checkedCount = flatItems.filter(item => item.checked).length;
        // if all checked, uncheck all
        if (checkedCount === flatItems.length) {
          flatItems.forEach(item => item.checked = false);
        } else {
          // otherwise check all
          flatItems.forEach(item => item.checked = true);
        }
      },
      backdropClose()
      {
        // redirect to home 
        this.$router.push({ name: "Home" });
      },
      async insertDataToWordPressCPT() {
  
  
        for (const innerArray of this.ideas) {
          for (const data of innerArray) {
            if (data.checked) {
              const postData = {
                title: data.sentence,
                content: '',
                status: 'publish',
                meta: {
                  generated_articles_meta_box: {
                    url: data.url,
                    slug: data.slug,
                    checked: data.checked,
                  },
                },
              };
  
              try {
                const response = await this.axios.post( 'wp-json/wp/v2/generated_articles', postData);
                console.log('Data inserted successfully:', response.data);
              } catch (error) {
                console.error('Error inserting data:', error);
              }
            }
          }
        }
      },
  
      get_ideas()
      {
        this.loading = true;
        this.ideas = [];
        this.axios
        .get(
          "wp-json/seoheist/v1/get-sitemap/?url="+this.compitition_url+"/sitemap.xml"
        )
        .then((response) => {
          this.loading = false;
          console.log(response.data);
          // Assuming response.data is an array of objects
          this.ideas = response.data.map(innerArray =>
            innerArray.map(item => ({ ...item, checked: false }))
          );
        })
        .catch((e) => {
          this.loading = false;
          console.log(e);
        });
      },
      processTree(filters) {
        var node = {};
        var conditionMap = {
          Is: "=",
          "Is not": "!=",
          Contains: "LIKE",
          "Does not contain": "NOT LIKE",
          "Starts with": "REGEXP",
          "Ends with": "REGEXP",
          "Is Empty": "=",
          "Is not Empty": "!=",
        };
        node.relation = filters.relation;
        // node.relation = filters.relation;
  
        for (let index = 0; index < filters.conditions.length; index++) {
          const element = filters.conditions[index];
          if (element.type == "BraveFilterCondition") {
            //node[index]["relation"] = element.data.relation;
            var value = element.data.value;
            if (
              element.data.compare.name == "LIKE" ||
              element.data.compare.name == "NOT LIKE"
            ) {
              value = "%" + value + "%";
            }
            if (element.data.compare.name == "Starts with") {
              value = "^" + value;
  
              //
            }
            if (element.data.compare.name == "Ends with") {
              value = value + "$";
            }
            if (element.data.compare.name == "Is Empty") {
              value = "";
            }
            if (element.data.compare.name == "Is not Empty") {
              value = "";
            }
            node[index] = {
              key: element.data.field.key,
              compare: conditionMap[element.data.compare.name],
              value: value,
            };
          }
          if (element.type == "BraveFilterGroup") {
            node[index] = this.processTree(element.data);
          }
        } // end for
        // node.push(conditions);
        return node;
      },
    },
  };
  </script>
  
  <style>
  .slide-up-enter-active, .slide-up-leave-active {
    transition: all 0.5s ease;
  }
  
  .slide-up-enter-from, .slide-up-leave-to {
    transform: translateY(100%);
    opacity: 0;
  }
  
  .slide-up-enter-to, .slide-up-leave-from {
    transform: translateY(0);
    opacity: 1;
  }
  </style>
  
```
# Adding Simple Attributes to filter the records. 

## On Repeater Component. 
```vue
<WpRepeater
                  content-type="media"
                  ref="wprepeater"
                  v-slot="{ post }"
                  :simpleAttributes="post_filters"
                  wrapperElement="div"
                  class="d-flex flex-wrap gap-3 m-2"
                  @isloading="loading = true"
                  @isloaded="loading = false"
                  :perpage="perpage"
                  :page="page"
                  v-on:totalpages="totalpages = $event"
                  v-on:totalitems="totalItems = $event"
                >
```
## in computed

```js
 computed: {
    post_filters: function () {
      return {
        media_type: this.media_type,
      };
    }, // post_filters
  },

```

# WpSort - To show and interface to make the columns sortable in the Listing. 

> To enable the Sorting for Meta fields please read the following. 
 [https://github.com/shishirraven/bravewp/wiki/1.-Setup#setting-up-the-cpt-for-enabling-sorting-for-meta-fields](https://github.com/shishirraven/bravewp/wiki/1.-Setup#setting-up-the-cpt-for-enabling-sorting-for-meta-fields)

Import WpSort from the BraveWp library. 

```
import { WpSort } from "bravewp";
```
Create a data variable in data() as following. 

```
    sortBy: {
        fieldKey: "title",
        direction: "asc",
      },
```


```
<WpSort
                  :fields="[
                    {
                      fieldKey: 'title',
                      fieldName: 'Title',
                    },
                    {
                      fieldKey: 'account_phonenumber',
                      fieldName: 'Account Phone Number',
                    },
                    {
                      fieldKey: 'quote_status_id',
                      fieldName: 'Quote Status',
                    },
                    {
                      fieldKey: 'quote_type',
                      fieldName: 'Quote Type',
                    },
                  ]"
                  v-model="sortBy"
                  class="d-inline-block"
                />
```

Then you need to set the v-model used like in the example above "sortBy" to the Repeater

```
  <WpRepeater
              content-type="quote-group"
              v-slot="{ post, deleteById }"
              :perpage="perpage"
              :page="page"
              ref="repeaterq"
              wrapperElement="tbody"
              @isloading="loading = true"
              @isloaded="loading = false"
              :simpleAttributes="post_filters"
              :orderBy="sortBy"
              v-on:totalpages="totalpages = $event"
              v-on:totalitems="totalItems = $event"
            >
```
![image](https://github.com/shishirraven/bravewp/assets/4470383/98174bdb-f26b-4a2d-854f-6aa7a7d5d8e9)



# BraveFilter

## What 

![image](https://github.com/shishirraven/bravewp/assets/4470383/993f6103-b217-442e-aa93-86029366c319)


Brave filter allows you to build complex queries with or and to get Data from REST it is a system that Creates a JSON Conditional Tree which can then be passed to Wordpress Rest framework to filter out the data and get specific Results. 



## How to enable the Meta fields to work on filters. 
By default we can't pass meta filters so we need to setup wordpress to make our filters work here is what we need to add to our plugin to enable it. 

```
add_action( 'rest_api_init', 'rest_api_filter_add_filters' );

 /**
  * Add the necessary filter to each post type
  **/
function rest_api_filter_add_filters() {
	foreach ( get_post_types( array( 'show_in_rest' => true ), 'objects' ) as $post_type ) {
		add_filter( 'rest_' . $post_type->name . '_query', 'rest_api_filter_add_filter_param', 10, 2 );
	}
}

/**
 * Add the filter parameter
 *
 * @param  array           $args    The query arguments.
 * @param  WP_REST_Request $request Full details about the request.
 * @return array $args.
 **/
function rest_api_filter_add_filter_param( $args, $request ) {
	// Bail out if no filter parameter is set.

	if ( empty( $request['filter'] ) || ! is_string( $request['filter'] ) ) {
	 	return $args;
	}

	$filter = json_decode($request['filter'],true);

	if ( isset( $filter['posts_per_page'] ) && ( (int) $filter['posts_per_page'] >= 1 && (int) $filter['posts_per_page'] <= 100 ) ) {
		$args['posts_per_page'] = $filter['posts_per_page'];
	}

	global $wp;

	$vars = apply_filters( 'rest_query_vars', $wp->public_query_vars );	
	// Allow valid meta query vars.
	$vars = array_unique( array_merge( $vars, array( 'meta_query', 'meta_key', 'meta_value', 'meta_compare' ) ) );
	

	foreach ( $vars as $var ) {
		if ( isset( $filter[ $var ] ) ) {
			
			$args[ $var ] = $filter[ $var ];
			
		}
	}
	return $args;
}
```

## How to Add Brave filters to your page. 

### Step 1 - Create a Data Variable in Vue. 

```
     filters: {
        relation: "or",
        conditions: [],
      },
     conditions : []
```



### Step 2 : On the Repeater set prop :conditions as follows. 

```
 <WpRepeater
          :conditions="conditions"
        >
```

### Step 3 : Use BraveFilter component with props fileds 

```
<BraveFilter
                      v-model="filters"
                      v-model:wp_conditions="conditions"
                      :fields="[
                        {
                          filterType: 'MetaField',
                          dataType: 'Number',
                          name: 'Quote Status',
                          key: 'quote_status_id',
                          inputType: 'SelectField',
                          options: [
                            { value: 1488, label: 'lost' },
                            { value: 1487, label: 'won' },
                          ],
                          value: '',
                        },
                        {
                          filterType: 'Basic',
                          name: 'Quote Name',
                          key: 'title',
                          inputType: 'TextField',
                          dataType: 'String',
                          value: '',
                        },

                        {
                          filterType: 'MetaField',
                          dataType: 'String',
                          name: 'Quote Type',
                          key: 'quote_type',
                          inputType: 'SelectField',
                          options: [
                            { value: 'account', label: 'Account' },
                            {
                              value: 'standalone',
                              label:
                                'Standalone ( not associated with an account )',
                            },
                          ],
                          value: '',
                        },
                        {
                          filterType: 'MetaField',
                          dataType: 'String',
                          name: 'Quote Type',
                          key: 'quote_type',
                          inputType: 'RadioField',
                          options: [
                            { value: 'account', label: 'Account' },
                            {
                              value: 'standalone',
                              label:
                                'Standalone ( not associated with an account )',
                            },
                          ],
                          value: '',
                        },
                      ]"
                    ></BraveFilter>
```
## Using the Brave filter inside a BraveDrop Menu to appear like the following. 
![image](https://github.com/shishirraven/bravewp/assets/4470383/af6cb619-025a-4e5b-98d9-e4938e943825)

```
 <BraveDropMenu ref="dropmenu2" class="me-3">
                <template #button>
                  <div
                    role="button"
                    class="dark:bg-slate-900 dark:hover:bg-slate-800 border dark:border-slate-500 border-slate-200 p-2 px-4 mr-5 rounded-lg shadow-sm dark:text-white bg-white hover:shadow dark:hover:border-slate-500 hover:border-slate-300"
                  >
                    Filter <i class="bi bi-chevron-down"></i>
                  </div>
                </template>
                <template #menu>
                  <div
                    class="dark:bg-slate-900 border dark:border-slate-800 py-2 rounded-lg shadow-lg dark:text-slate-300 bg-white"
                  >
                    <BraveFilter
                      v-model="filters"
                      v-model:wp_conditions="conditions"
                      :fields="[
                        {
                          filterType: 'MetaField',
                          dataType: 'Number',
                          name: 'Quote Status',
                          key: 'quote_status_id',
                          inputType: 'SelectField',
                          options: [
                            { value: 1488, label: 'lost' },
                            { value: 1487, label: 'won' },
                          ],
                          value: '',
                        },
                        {
                          filterType: 'Basic',
                          name: 'Quote Name',
                          key: 'title',
                          inputType: 'TextField',
                          dataType: 'String',
                          value: '',
                        },

                        {
                          filterType: 'MetaField',
                          dataType: 'String',
                          name: 'Quote Type',
                          key: 'quote_type',
                          inputType: 'SelectField',
                          options: [
                            { value: 'account', label: 'Account' },
                            {
                              value: 'standalone',
                              label:
                                'Standalone ( not associated with an account )',
                            },
                          ],
                          value: '',
                        },
                        {
                          filterType: 'MetaField',
                          dataType: 'String',
                          name: 'Quote Type',
                          key: 'quote_type',
                          inputType: 'RadioField',
                          options: [
                            { value: 'account', label: 'Account' },
                            {
                              value: 'standalone',
                              label:
                                'Standalone ( not associated with an account )',
                            },
                          ],
                          value: '',
                        },
                      ]"
                    ></BraveFilter>
                  </div>
                </template>
              </BraveDropMenu>
```

# Static Condition Accepted by Filter. 

```
[
  {
    "type": "BraveFilterGroup",
    "data": {
      "relation": "or",
      "conditions": [
        {
          "type": "BraveFilterCondition",
          "data": {
            "field": {
              "key": "first_name",
              "name": "First Name",
              "type": "String"
            },
            "compare": { "name": "Contains" },
            "value": "Shishir"
          }
        },
        {
          "type": "BraveFilterCondition",
          "data": {
            "field": {
              "key": "first_name",
              "name": "First Name",
              "type": "String"
            },
            "compare": { "name": "Contains" },
            "value": "Sameer"
          }
        }
      ]
    }
  },
  {
    "type": "BraveFilterGroup",
    "data": {
      "relation": "or",
      "conditions": [
        {
          "type": "BraveFilterCondition",
          "data": {
            "field": {
              "key": "first_name",
              "name": "First Name",
              "type": "String"
            },
            "compare": { "name": "Contains" },
            "value": "Aaron"
          }
        },
        {
          "type": "BraveFilterCondition",
          "data": {
            "field": {
              "key": "first_name",
              "name": "First Name",
              "type": "String"
            },
            "compare": { "name": "Contains" },
            "value": "David"
          }
        }
      ]
    }
  }
]

```







