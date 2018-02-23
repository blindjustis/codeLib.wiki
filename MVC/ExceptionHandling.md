# Handling Exceptions with a filter class

Note this class only process the exception if Custom Errors are enabled

It can be configured to return alternative status pages as the result.

	using System;
	using System.Net;
	using System.Web;
	using System.Web.Mvc;
	using System.Linq;
	using System.ServiceModel;
	using System.Collections.Generic;
	
	/// <summary>
	/// Asp.net Filter to log exceptions and return a view
	/// NOT only triggers once action is requested so 404 etc won't be caught
	/// </summary>
	public class ExceptionLogger : FilterAttribute, IExceptionFilter
	{
		/// <summary>
		/// logger instance
		/// </summary>
		private SimpleLogWrapper logWrapper;
	
		/// <summary>
		/// Initialises a new instance of the <see cref="ExceptionLogger" /> class
		/// </summary>
		/// <param name="log">the logger instance</param>
		public ExceptionLogger(ISimpleLogger log)
		{
			this.logWrapper = new SimpleLogWrapper(log, "ActionException");
		}
	
		/// <summary>
		/// the interface implementation
		/// </summary>
		/// <param name="filterContext">the MVC filter context</param>
		public void OnException(ExceptionContext filterContext)
		{
			if (filterContext == null || filterContext.Exception == null)
			{
				return;
			}
	
			if (filterContext.ExceptionHandled || !filterContext.HttpContext.IsCustomErrorEnabled)
			{
				return;
			}
	
			var ex = filterContext.Exception;
			this.logWrapper.Error(ex.Message ?? "No Message", ex);
	
			var statusCode = this.GetStatusCode(filterContext);
			var response = this.CreateActionResult(filterContext, statusCode, ex);
			this.ConstructResponse(filterContext, response, statusCode);
		}
	
		/// <summary>
		/// gets HTTP status code
		/// </summary>
		/// <param name="filterContext">the MVC filter's context</param>
		/// <returns>the http status code</returns>
		protected int GetStatusCode(ExceptionContext filterContext)
		{
			var statusCode = (int)HttpStatusCode.InternalServerError;
			if (filterContext.Exception is HttpException)
			{
				statusCode = filterContext.Exception.As<HttpException>().GetHttpCode();
			}
			else if (filterContext.Exception is UnauthorizedAccessException)
			{
				//to prevent login prompt in browser
				// which will appear when returning 401.
				statusCode = (int)HttpStatusCode.Forbidden;
			}
	
			return statusCode;
		}
	
		/// <summary>
		/// builds the response
		/// </summary>
		/// <param name="filterContext">the MVC filters context</param>
		/// <param name="result">the action result to return to the user</param>
		/// <param name="statusCode">the http status code</param>
		protected void ConstructResponse(ExceptionContext filterContext, ActionResult result, int statusCode)
		{
			filterContext.Result = result;
	
			// Prepare the response code.
			filterContext.ExceptionHandled = true;
			filterContext.HttpContext.Response.Clear();
			filterContext.HttpContext.Response.StatusCode = statusCode;
			filterContext.HttpContext.Response.TrySkipIisCustomErrors = true;
		}
	
		/// <summary>
		/// create the action result to return to the user
		/// </summary>
		/// <param name="filterContext">the MVC filter context</param>
		/// <param name="statusCode">the http status code</param>
		/// <returns>the action result to return to the user</returns>
		protected ActionResult CreateActionResult(ExceptionContext filterContext, int statusCode, Exception ex)
		{
			var ctx = new ControllerContext(filterContext.RequestContext, filterContext.Controller);
			var statusCodeName = ((HttpStatusCode)statusCode).ToString();            
	
			var viewNames = new List<string> 
			{ 
				//add views here,
				string.Format("~/Views/Error/{0}.cshtml", statusCodeName), 
				"~/Views/Error/General.cshtml" 
			};
	
			var viewName = this.SelectFirstView(ctx, viewNames);
	
			var controllerName = (string)filterContext.RouteData.Values["controller"];
			var actionName = (string)filterContext.RouteData.Values["action"];
			var model = new HandleErrorInfo(filterContext.Exception, controllerName, actionName);
			var result = new ViewResult
			{
				ViewName = viewName,
				ViewData = new ViewDataDictionary<HandleErrorInfo>(model)
			};
			result.ViewBag.StatusCode = statusCode;
			result.ViewBag.ApplicationName = (details == null) ? "The Application Name Cannot Be Determined." : details.ApplicationName;
			return result;
		}
	
		/// <summary>
		/// get the view from the exception details if any
		/// </summary>
		/// <param name="ex">the exception to extract the name from</param>
		/// <returns>the base name of the view without extension</returns>
		private string GetExceptionViewName(FaultDetails details)
		{
			return (details == null) ? null : details.ErrorCode.ToString();
		}
	
		/// <summary>
		/// select the first view
		/// </summary>
		/// <param name="ctx">the MVC controller context</param>
		/// <param name="viewNames">list of potential view names</param>
		/// <returns>first matching view</returns>
		protected string SelectFirstView(ControllerContext ctx, IList<string> viewNames)
		{
			return viewNames.FirstOrDefault(view => this.ViewExists(ctx, view));
		}
	
		/// <summary>
		/// checks to see if a named view actually exists
		/// </summary>
		/// <param name="ctx">the controller context</param>
		/// <param name="name">name of the view to search for</param>
		/// <returns>Does the view exist</returns>
		protected bool ViewExists(ControllerContext ctx, string name)
		{
			var result = ViewEngines.Engines.FindView(ctx, name, null);
			return result.View != null;
		}
	}