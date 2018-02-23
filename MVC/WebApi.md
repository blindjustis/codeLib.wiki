# Creating Rest Services with WebAPI

## Methods and Parameters
Given a Route:

	config.Routes.MapHttpRoute(
		name: "DefaultApi",
		routeTemplate: "api/{controller}/{id}",
		defaults: new {id = RouteParameter.Optional});

The Verb to Method Mapping is

URL 			Verb 	Controller Method
/api/tasks 		GET 		Get()
/api/tasks/123 	GET 		Get(long id)
/api/tasks/123 	DELETE 		Delete(long id)
/api/tasks 		POST 		Post()
/api/tasks/123 	PUT 		Put(long id)

Writing the parameters as 

	Post(HttpRequestMessage request, Category category)
	
Makes the request object available without accessing it through the base class.

Note that with the above route a PUT to `/api/categories/123` of (or the xml equivalent)

	{"Name":"Blue","Description":"Deferred"}
	
Could map to:

	Put(HttpRequestMessage request, long id, Category category)