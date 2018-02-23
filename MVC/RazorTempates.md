# Using Razor for templating

## In a non  web application

https://github.com/Antaris/RazorEngine

    using RazorEngine;
    using RazorEngine.Templating; // For extension methods.

    string template = "Hello @Model.Name, welcome to RazorEngine!";
    var result = Engine.Razor.RunCompile(template, "templateKey", null, new { Name = "World" });
    
then

    result = Engine.Razor.Run("templateKey", null, new { Name = "Max" });
    
The third param is the System.Type of the model to use.

Best run in a diffrent AppDomain

## In a web application

    using System.IO;
    using System.Web.Mvc;

    /// <summary>
    /// Class RazorTextGenerator.
    /// </summary>
    public class RazorTextGenerator
    {
        /// <summary>
        /// Renders the partial view to string.
        /// </summary>
        /// <param name="controller">The controller.</param>
        /// <param name="viewName">Name of the view.</param>
        /// <param name="model">The model.</param>
        /// <returns>System.String.</returns>
        public static string RenderPartialViewToString(Controller controller, string viewName, object model)
        {
            controller.ViewData.Model = model;
            using (var sw = new StringWriter())
            {
                var viewResult = ViewEngines.Engines.FindPartialView(controller.ControllerContext, viewName);
                var viewContext = new ViewContext(
                    controller.ControllerContext,
                    viewResult.View,
                    controller.ViewData,
                    controller.TempData,
                    sw);
                viewResult.View.Render(viewContext, sw);

                return sw.ToString();
            }
        }

        /// <summary>
        /// Renders the view to string.
        /// </summary>
        /// <param name="controller">The controller.</param>
        /// <param name="viewName">Name of the view.</param>
        /// <param name="masterName">Name of the master view can be null.</param>
        /// <param name="model">The model.</param>
        /// <returns>System.String.</returns>
        public static string RenderViewToString(Controller controller, string viewName, object model, string masterName = null)
        {
            controller.ViewData.Model = model;
            using (var sw = new StringWriter())
            {
                var viewResult = ViewEngines.Engines.FindView(controller.ControllerContext, viewName, masterName);
                var viewContext = new ViewContext(
                    controller.ControllerContext,
                    viewResult.View,
                    controller.ViewData,
                    controller.TempData,
                    sw);
                viewResult.View.Render(viewContext, sw);

                return sw.ToString();
            }
        }
    }