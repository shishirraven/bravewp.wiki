To enable written dates we can use the following function to allow string and relative dates like, 
'last'

```
function modify_date_parameters( $result, $server, $request ) {
        // Get the request parameters
        $params = $request->get_params();
    
        // Check if 'before' parameter is set and convert it to timestamp
        if ( isset( $params['before'] ) ) {
            $before_time = strtotime( $params['before'] );
                    $before_readable_date = date( 'Y-m-d H:i:s', $before_time );
                   $request->set_param( 'before', $before_readable_date );
        }
    
        // Check if 'after' parameter is set and convert it to timestamp
        if ( isset( $params['after'] ) ) {
            $after_time  = strtotime( $params['after'] );
            $after_readable_date = date( 'Y-m-d H:i:s', $after_time );
            $request->set_param( 'after', $after_readable_date );   
        }    
        // Return the modified result
        return $result;
    }
    add_filter( 'rest_pre_dispatch', 'modify_date_parameters', 10, 3 );
```