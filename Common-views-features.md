These features help to make code reusable across apps, make it so that code or template files, can be moved from one app to another with minimal difficulty and make development easier in general.

# Common Functions
`get_permissions`: Each app will have certain permissions that the template will need to know regardless of individual view (or across a large number of them). These are assembled into a dictionary in this function and then can be merged into the with the view-specific data.

`get_common_context`: Most apps also need some data across most or all of the views. This might be for populating a sidebar or for knowing where in the website the user is currently located. This context is here assembled into a dictionary to be merged into the view-specific data.