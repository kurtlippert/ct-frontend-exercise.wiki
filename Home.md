**Description** 
- SPA
- Display a list of many products filterable by (your choice) categories, or, some manner of search (think text and filters/facets).
- Find API endpoints @ docs.commercetools.com
  - Will likely be using the **product projections endpoint**
  - Credentials in the email    

**Extra Credit**  
- Include a product detail view that fetches and shows information about a single product given its id (or sku, or slug if you want).  

**Perceived AC**  
- Verify app can get list of **Product Projection** objects
- Verify app can search these objects (combobox?)
- Verify app can paginate (so searching hits the server with the criteria I guess? Maybe the first 20 results)
  - Might be worth looking at the API docs to see if there's a way to filter on name, etc.
- **Bonus** (if time allows) Verify creation of grid object with the ability to filter on columns
- **Bonus** (if time allows) Verify grid pagination
- **Bonus** (if time allows) Verify unit tests exist

**Notes**  
- Sounds like they want a grid of product projections filterable on categories
  - Something like a combobox would be a lot easier, and would save me some time
- Auth Token Request:  
`curl https://auth.commercetools.co/oauth/token -u {client_id}:{secret} -d "grant_type=client_credentials&scope=view_orders:frontend-engineering-exercise view_payments:frontend-engineering-exercise view_order_edits:frontend-engineering-exercise manage_my_shopping_lists:frontend-engineering-exercise manage_my_payments:frontend-engineering-exercise view_customers:frontend-engineering-exercise view_types:frontend-engineering-exercise view_states:frontend-engineering-exercise view_shopping_lists:frontend-engineering-exercise view_products:frontend-engineering-exercise create_anonymous_token:frontend-engineering-exercise view_messages:frontend-engineering-exercise manage_my_orders:frontend-engineering-exercise view_project_settings:frontend-engineering-exercise introspect_oauth_tokens:frontend-engineering-exercise view_api_clients:frontend-engineering-exercise manage_my_profile:frontend-engineering-exercise"`
