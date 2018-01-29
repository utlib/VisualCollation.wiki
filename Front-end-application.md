# Data flow of VisColl

![Viscoll-data-flow-diagram](/uploads/5058f1867eca4f24a71ab78cd3f891fe/Viscoll-data-flow-diagram.png)

# Component tree

![viscoll-component-tree](/uploads/62494d575b89b9f34611ba9b17ee04e9/viscoll-component-tree.png)

# Redux store

The store is composed of four subtrees: `user`, `dashboard`, `active` and `global`.  The `user` tree contains the user's account information along with its authentication token.  The `dashboard` tree contains a list of the user's existing projects and images.  The `active`, which gets populated when the user opens a project, contains the entire project data and relevant app states for the project edit view. The `global` tree contains general states that are used across the whole app.

# Middleware

Axios and two custom middleware are used in this application.  

## Axios

Axios is used to insert the user's authentication token into the request headers before the requests are sent over to the API.  Axios is also configured to show and hide notifications, backend error messages and the loading pop-up.

## frontendBeforeActionsMiddleware

This middleware listens for collation modification action types (eg adding/deleting leaves) and then calls relevant functions with logic to modify the project state.    For consistency, all action types captured by this middleware are suffixed by `_FRONTEND`.

## frontendAfterActionsMiddleware

This middleware modifies the redux store after receiving the payload from the backend. The action types captured by this middleware are suffixed by `_BACKEND`.