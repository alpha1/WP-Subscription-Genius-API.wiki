#Custom Fields
#####get_customfields( $load_fresh = false );
`load_fresh` will force the function go fetch the fields remotely. 
If false, this function first looks for custom fields in $this->customfields, and then wordpress transient `wp_sg_api_customfields` if $this->cache is any positive integer.

| argument | required? | datatype |
|----------|-----------|----------|
|load_fresh|no         |bool      |
Returns false or array of custom fields.