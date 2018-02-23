# Authentication

Note that this note uses *TheProject* as the project name

## NUGET Packages

 * Install-Package Microsoft.Owin.Host.SystemWeb
 * Install-Package Microsoft.Owin.Security.Cookies
 
## Startup code
Note that this is the Startup class in the root of the application. It is started by OWIN Automatically

    [assembly: Microsoft.Owin.OwinStartup(typeof(TheProject.Startup))]	
    namespace TheProject
	{
		using Microsoft.Owin;
		using Microsoft.Owin.Security.Cookies;
		using Owin;
	
		public class Startup
		{
			public void Configuration(IAppBuilder app)
			{
				app.UseCookieAuthentication(new CookieAuthenticationOptions
				{
					AuthenticationType = "ApplicationCookie",
					LoginPath = new PathString("/auth/login")
				});
			}
		}
	}
	
Note that the configuration above will redirect unauthenticated requests for secure resources to the 
login action on the AuthController

## Configure the Authentication attribute/filter to be on by default

	namespace TheProject
	{
		using System.Web.Mvc;

		public class FilterConfig
		{
			public static void RegisterGlobalFilters(GlobalFilterCollection filters)
			{
				filters.Add(new HandleErrorAttribute());
				filters.Add(new AuthorizeAttribute());
			}
		}
	}
	
## Configure startup method for filter configuration in global.asax

	protected void Application_Start()
	{
		AreaRegistration.RegisterAllAreas();
		
		RouteConfig.RegisterRoutes(RouteTable.Routes);
		
		// add the filter config
		FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
	}
	
## Create the authentication controller
Add a new MVC controller

	[AllowAnonymous]
	public class AuthController : Controller
	{
		[HttpGet]
		public ActionResult LogIn(string returnUrl)
		{
			var model = new LogInModel
			{
				ReturnUrl = returnUrl
			};
		
			return View(model);
		}
		
		[HttpPost]
		public ActionResult LogIn(LogInModel model)
		{
			if (!ModelState.IsValid)
			{
				return View();
			}
		
			var user = GetUser(model.Username, model.Password);
			if (user != null)
			{
				
				var identity = CreateClaims(user);
		
				var ctx = Request.GetOwinContext();
				var authManager = ctx.Authentication;
		
				authManager.SignIn(identity);
		
				return Redirect(GetRedirectUrl(model.ReturnUrl));
			}
		
			// user authN failed
			ModelState.AddModelError("", "Invalid email or password");
			return View();
		}
		
		public ActionResult LogOut()
		{
			var ctx = Request.GetOwinContext();
			var authManager = ctx.Authentication;
		
			authManager.SignOut("ApplicationCookie");
			return RedirectToAction("index", "home");
		}
		
		private string GetRedirectUrl(string returnUrl)
		{
			if (string.IsNullOrEmpty(returnUrl) || !Url.IsLocalUrl(returnUrl))
			{
				return Url.Action("index", "home");
			}
		
			return returnUrl;
		}	
		
		private UserEntity GetUser( string username, string password)	
		{
			//check the user and retrieve their details here
			return null;
		}
		
		private ClaimsIdentity CreateClaims(UserEntity user)
		{
			return new ClaimsIdentity(new[] {
						new Claim(ClaimTypes.Name, user.Name),
						new Claim(ClaimTypes.Email, user.Email)
					}, "ApplicationCookie");
		}		
	}

the returned view will gather the login details, and possibly provide an option to register

It requires the following model. Note that in this case the username is an email address

	public class LogInModel
	{
		[Required]
		[DataType(DataType.EmailAddress)]
		public string Username { get; set; }
	
		[Required]
		[DataType(DataType.Password)]
		public string Password { get; set; }
	
		[HiddenInput]
		public string ReturnUrl { get; set; }
	}

It requires the following entity

	public class UserEntity
	{
		public string Name{ get; set; }
		public string Email{ get; set; }
	}
	
## Basic login view

	@model TheProject.Models.LogInModel
	@{
		ViewBag.Title = "Log In";
	}
	
	<h2>Log In</h2>
		
	@Html.ValidationSummary(true)
	
	@using (Html.BeginForm())
	{
		@Html.EditorForModel()
		<p>
		
			<button type="submit">Log In</button>
		
		</p>	
	}
	
## Web.config
	<system.web>
		<authentication mode="None" />
		...
	</system.web>
	<system.webServer>
		<modules>
			<remove name="FormsAuthenticationModule" />
		</modules>
		...
	</system.webServer>
    
If the filter was applied, or a class or action is decorated by [Authorize], the the
user must be authenticated or they will be redirected to the login url configured in the startup.

Further restrictions can be applied using [Authorize(Role="aRole")] where the user must assert the claim:
`new Claim(ClaimTypes.Role, Role);` where `Role == "aRole"` in this case.

A user can have multiple role assertions, and the attribute supports a list of roles e.g. [Authorize(Roles = "Client, Administrator")]

The user need only be in one of the roles.