# It is possible to deploy the controllers in another assembly

the only requirement is that the namesapce is added to the default namespaces:

Typically in the startup mentod that configures the routes:

	ControllerBuilder.Current.DefaultNamespaces.Add("SeparateControllerAssy.Controllers");
