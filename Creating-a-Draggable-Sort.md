Extending the Endpoints. 

```
<?php
add_action( 'rest_api_init', function () {
  register_rest_route( 'wp/v2', '/notes_order/', array(
    'methods' => 'POST',
    'callback' => 'update_goals_order',
    ));
} );

function update_goals_order( WP_REST_Request $request )
{
    $parameters = $request->get_json_params();
   // print_r($parameters[itemsToOrder]);
    $items = $parameters['itemsToOrder']; 
    $parent = $parameters['parent']; 
    for ($i=0; $i < count($items); $i++) 
    {   
        if($parent!=$items[$i])
        {
            $post = get_post( $items[$i] );
            $post->post_parent = $parent;
            wp_update_post( $post );
            update_post_meta($items[$i],'goal_order',$i);
        }
    }
    // Here I should be getting the Parameters
    return "done";
}

// Allowing Meta Order By. 

add_action( 'rest_api_init', 'addOrderbySupportRestforGoals' );

function addOrderbySupportRestforGoals(){

	$post_type ="notes";
	// Add meta your meta field to the allowed values of the REST API orderby parameter
	add_filter(
		'rest_' . $post_type . '_collection_params',
		function( $params ) {
			$fields = ["first_name","last_name","address","email","goal_order"];
			foreach ($fields as $key => $value) {
				$params['orderby']['enum'][] = $value;
			}
			return $params;
		},
		10,
		1
	);
	
	// Manipulate query
	add_filter(
		'rest_' . $post_type . '_query',
		function ( $args, $request ) {
			$fields = ["first_name","last_name","address","email","goal_order"];
			$order_by = $request->get_param( 'orderby' );
			if ( isset( $order_by ) && in_array($order_by, $fields)) {
				$args['meta_key'] = $order_by;
                if($order_by=="goal_order")
                {
                    $args['orderby']  = 'meta_value_num'; // user 'meta_value_num' for numerical fields
                }
                else {
                    # code...
                     $args['orderby']  = 'meta_value';
                }
			}
			return $args;
		},
		10,
		2
	);
} // addOrderbySupportRest function ends. 
```

## Using Pagination with Sortable. 

```
 <WpRepeaterWithSortable
      :simpleAttributes="simpleAttributes"
      content-type="wf_stop"
      v-slot="{ post, deleteItem, deleteById }"
      ref="repeater123"
      @isloading="loading = true"
      @isloaded="loading = false"
      :orderBy="{ direction: 'asc', fieldKey: 'id' }"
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
        class="flex cursor-pointer items-center gap-3 px-5 py-1 dark:text-slate-100 text-slate-900 hover:dark:bg-gray-800 hover:bg-gray-100 group"
      >
        <div><i class="bi bi-signpost"></i></div>
        <div class="flex-grow font-semibold flex flex-col">
          <div>
            {{ post.title.rendered }}
            <!-- {{ post.id }} -->
          </div>
        </div>
        <div>
          <i class="bi bi-person-raised-hand"></i>
          {{ post.action_title }}
        </div>

        <div
          @click.stop="deleteById(post.id)"
          class="cursor-pointer hover:text-slate-100 hidden2 group-hover:block hover:bg-red-500 p-3 rounded-lg"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="16"
            height="16"
            fill="currentColor"
            class="bi bi-trash3-fill"
            viewBox="0 0 16 16"
          >
            <path
              d="M11 1.5v1h3.5a.5.5 0 0 1 0 1h-.538l-.853 10.66A2 2 0 0 1 11.115 16h-6.23a2 2 0 0 1-1.994-1.84L2.038 3.5H1.5a.5.5 0 0 1 0-1H5v-1A1.5 1.5 0 0 1 6.5 0h3A1.5 1.5 0 0 1 11 1.5Zm-5 0v1h4v-1a.5.5 0 0 0-.5-.5h-3a.5.5 0 0 0-.5.5ZM4.5 5.029l.5 8.5a.5.5 0 1 0 .998-.06l-.5-8.5a.5.5 0 1 0-.998.06Zm6.53-.528a.5.5 0 0 0-.528.47l-.5 8.5a.5.5 0 0 0 .998.058l.5-8.5a.5.5 0 0 0-.47-.528ZM8 4.5a.5.5 0 0 0-.5.5v8.5a.5.5 0 0 0 1 0V5a.5.5 0 0 0-.5-.5Z"
            />
          </svg>
        </div>
      </div>
      <!-- Calling itself Recurisvely where Parent is post.parent -->
       <div class="ml-10">
         <h1>test</h1>
           <stops_recursive :parent="post.id" :post_filters="post_filters" :perpage="perpage" :page="page"></stops_recursive>
       </div>
    </WpRepeaterWithSortable>
```


