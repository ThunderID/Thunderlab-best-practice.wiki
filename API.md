# Engine
laravel / lumen

# GraphQL
Best Practice
### GQLQuery & GQLCount inherit to GQLBaseQuery
- GQLBaseQuery use q() to return ModelQuery, and resolve call parent::q() before returning result
- skip, take, orderby is done in GQLQuery only

