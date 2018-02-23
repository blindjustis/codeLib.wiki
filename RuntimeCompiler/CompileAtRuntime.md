# Compile C\# code at runtime

## The compiler and runtime interface

	public interface ICompiler
	{
		void Compile(string code);
		void Run();
	}

## The compiler class

	using CompileAtRuntime;
	using Microsoft.CSharp;
	using System;
	using System.CodeDom.Compiler;
	using System.Reflection;
	using System.Text;
	
	public class CompilerImpl : MarshalByRefObject, ICompiler
	{
		private CompilerResults Results { get; set; }
	
		public void Compile(string code)
		{
			CSharpCodeProvider provider = new CSharpCodeProvider();
			CompilerParameters parameters = new CompilerParameters();
	
			// Reference to System.Drawing library
			parameters.ReferencedAssemblies.Add("System.dll");
	
			// True - memory generation, false - external file generation
			parameters.GenerateInMemory = true;
	
			// True - exe file generation, false - dll file generation
			parameters.GenerateExecutable = false;
	
			Results = provider.CompileAssemblyFromSource(parameters, code);
	
			if (Results.Errors.HasErrors)
			{
				StringBuilder sb = new StringBuilder();
	
				foreach (CompilerError error in Results.Errors)
				{
					sb.AppendLine(String.Format("Error ({0}): {1}", error.ErrorNumber, error.ErrorText));
				}
	
				throw new InvalidOperationException(sb.ToString());
			}
		}
	
		public void Run()
		{
			Assembly assembly = Results.CompiledAssembly;
			Type program = assembly.GetType("Test.Program");
			MethodInfo main = program.GetMethod("Main");
	
			main.Invoke(null, null);
		}
	}
	
## Run Code in Current App Domain

	class Program
	{
		static string code = @"
			using System;
	
			namespace Test
			{
				public class Program
				{
					public static void Main()
					{
					" +
					"Console.WriteLine(\"Hello, world!\");"
					+ @"
					}
				}
			}
		";
	
		static void Main(string[] args)
		{
			//for (int i = 0; i < 50; i++)
			//{
			Console.WriteLine(typeof(CompilerImpl).Assembly.FullName);
	
				var compiler = new CompilerImpl();
				compiler.Compile(code);
				compiler.Run();
			//}
	
		}
	}
	
## Run Code in new app domain ( the compiler is in the assembly  called `Compiler`

	class Program
	{
		static string code = @"
			using System;
	
			namespace Test
			{
				public class Program
				{
					public static void Main()
					{
						//throw new Exception();
					" +
						"Console.WriteLine(\"Hello, world!\");"
						+ @"
					}
				}
			}
		";
	
		static void Main(string[] args)
		{
			//Console.WriteLine(Directory.GetCurrentDirectory());
	
			//foreach (var st in Directory.EnumerateFiles(Directory.GetCurrentDirectory()))
			//    Console.WriteLine(st);
	
			//Console.ReadKey();
	
			AppDomain ad = null;
			try
			{
				ad = AppDomain.CreateDomain(Guid.NewGuid().ToString());
	
				ICompiler pl = (ICompiler)ad.CreateInstanceAndUnwrap(@"Compiler, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null", "Compiler.CompilerImpl");
				pl.Compile(code);
				pl.Run();
			}
			finally
			{
				if (null != ad)
					AppDomain.Unload(ad);
			}
			
		}
	}