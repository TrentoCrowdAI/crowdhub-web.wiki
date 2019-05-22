The authentication is based on the Google SignIn.
At startup the app loads the Google Platform Library and checks if the user is logged in.
In the `Components/AppRouter.js`you can see that while the library is loading the router isn't renderer, instead a loading spinner is rendered.
Once the library is loaded the router is renderer and some of the route are defined using the custom components PrivateRoute and NotLoggedInRoute.
These Route will render the desidered component if the user can access it, otherwise they will render a Redirect component.