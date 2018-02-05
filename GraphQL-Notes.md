From [Execution: Root Fields and Resolvers](http://graphql.org/learn/execution/#root-fields-resolvers):

> A resolver function receives three arguments:
> 
> * `obj` The previous object, which for a field on the root Query type is often not used.
> * `args` The arguments provided to the field in the GraphQL query.
> * `context` A value which is provided to every resolver and holds important contextual information like the currently log
ged in user, or access to a database.

