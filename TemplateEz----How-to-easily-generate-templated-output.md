# TemplateEz – A Fast Simple Template Generator for C#
Often when in our programs we want to generate a piece of text that is based on a template, but the details vary depending on the specific data. For example, we might want to generate a form email inserting the user’s name, address etc., or perhaps generate an invoice and save it in a database. Also, we might want to use a template engine to generate code files for automatic program generation, and there are a myriad other uses.
There are a few options for doing this available in the Microsoft world. The most obvious one would be Razor, and engine used in ASP.NET for generating such files, or T4, a template generation engine. However, although these are both good options they are actually quite difficult to use. Razor requires you to embed ASP.NET into your program, and T4 is extremely complicated to use, and has an ugly hard to understand syntax.
The purpose of TemplateEz it to make templates EXTREMELY easy to use. First add the nuget library:

```
Install-Package TemplateEz
```

Then you provide a template, which is compiled, and then you call Execute to generate the data. For example:
```
class Person { public string FirstName; public string LastName; public string Email; }

var templateTxt = "Hello @Model.FirstName @Model.LastName, we look forward to meeting you!";
var template = new TemplateEz(templateTxt, "Person"); // Note Person is the type of the model
List<Person> list = GetListOfPersons(); // Here you get the people you want to send the email to
foreach(var person in list)
{
   var email = template.Execute(person);
   SendEmail(email, person.Email);
}
```
Here we see the steps are very simple. We define the text of our template. Where we want data to be inserted we use @ and the variable reference. They we create an TemplateEz with that text, and the type of the Model. After that we can call Execute with as many different models as we like, and it will return the formatted email.
We can also use C# constructs in the template. For example, if our data was like this:
```
Public class Person
{
   public string FirstName;
   public string LastName;
   public string Email;
   public List<DateTime> Appointments;
}
```
(By the way, remember to make the class public so that TemplateEz – which is in a different module – can access it.)
We can have a template like this:
```
<p>
Dear @Model.FirstName @Model.LastName,
</p>
<p>
We look forward to meeting with you next week!
</p>
#if(Appointments.Any())
#{
	<p>You have a few up and comping appointments</p>
	<ul>
	   @for(var appt in Appointments)
		  <li>@(appt.ToString())</li>
	</ul>
#}

<p>Thanks,</p>

<p>Your support team.</p>
```

This template would generate HTML code. However notice that you can also use standard C# control structures and { }, just that the line must be started with an @ character.
This gives you a lot of flexibility in what you can do with your template.
In the majority of cases this is really all you need to do. We will get into more sophisticated cases in a minute.
## How It works
TemplateEz takes your template and converts it into a C# function which it then compiles and leaves in a dynamically loaded library. Of course it hides the details of this so you do not need to see it, but it means you have full power of C#, easily available, and consequently the templates are generated blazingly fast after they have been compiled.
The template above is converted into this code:
```
using System;
using System.Collections.Generic;

namespace TemplateEz
{
    public class Program
    {        
        public static List<string> Run_Main(Person Model)
        {
            	List<string> output = new List<string>();
		output.Add(@$"<p>");
		output.Add(@$"Dear {Model.FirstName} {Model.LastName},");
		output.Add(@$"</p>");
		output.Add(@$"<p>");
		output.Add(@$"We look forward to meeting with you next week!");
		output.Add(@$"</p>");
		if(Appointments.Any())
		{
			output.Add(@$"	<p>You have a few up and comping appointments</p>");
			output.Add(@$"	<ul>");
		    	for(var appt in Appointments)
				output.Add(@$"		  <li>{appt.ToString()}</li>");
			output.Add(@$"	</ul>");
		}
		output.Add(@$"<p>Thanks,</p>");
		output.Add(@$"<p>Your support team.</p>");
		return output;
        }
     }
}
```
As you see the template text is transformed into calls to add to a list of strings, and the C# commands (and the variables) are preserved into the code.
This code is compiled into an assembly, and held in memory so that, by calling Execute, you can generate the template with different input data.
## Configuration
For basic templates this is all you need, however, there are a few things that can be added to make for a richer experience.
### Comments
To document templates you can use the standard “//” comment format in c#. This is shown in the next example.
### Extra Code
Sometimes it is useful to define a few functions within the template to simplify the code. You can do this easily in TemplateEz by putting a code block at the top. For example:
```
// Template to create a personalized email
#code{
private string FullName(Person person)
{
   return person.FirstName + person.LastName;
}
#}

<p>
Dear @(FullName(Model)),
</p>
<p>
We look forward to meeting with you next week!
</p>
```
A couple of points should be mentioned here:
•	Note in the first line we see a comment. This is for the user only, it is stripped out from the template code.
•	We have defined a code block between the lines “#code{“ and “}”. Here you can define functions that you can use in the code.
•	Later you can see the FullName function being called, just as you would a regular function.
•	Also notice the parsing here. Normally you can do @Model.FirstName, the @ treats everything following consisting of letters, numbers and “.” as the identifier. However, sometimes you need to do something more than that, such as FullName(Model). The open and close brackets will confuse the parse. So if you need anything more complicated than letters, numbers and dot you need to put it in brackets as we do here.
### Libraries and Using
Sometimes for this code you also need to include some extra libraries. There are three ways to specify a library to include:
•	Pass the path to the library into the constructor of the TemplateEz
```
var template = new TemplateEz(templateTxt, "Person",
                  new string[] { new AssemblyName("Microsoft.CSharp")).Location });
```
Here we use AssemblyName to get the full path to the assembly with display name of “Microsoft.CSharp”. However you can pass in a raw path here instead too.
•	Specify the full path of the library with a template line:
```
#library c:\MyPath\MyLibraries\MyLib.dll
```
•	Specify the display name of the assembly in the template:
```
#libfor Microsoft.CSharp
```
Which gets the path to the library with the given display name (as we did above.)
Additionally, sometimes you would like to add using lines at the top of the generated file. To do that specify:
```
#using Microsoft.CSharp
```
In which case that namespace will be included and available for use in your code.
## Multiple Templates
It is possible to pass in more than on template at a time. This allows generating several different templates at the same time, and execute them individually. Furthermore, if you have multiple templates you can call one template from another. For example:
```
var templateFullName = “<li>@Model.FirstName @Model.LastName</li>”
var templateNameList = @"
#foreach(var person in Model.PeopleList)
  <ul>
  // Call the FullNameTemplate
  #template(“FullName”)
  </ul>
";
var template = new TemplateEz(new List<TemplateDef>()
            { new TemplateDef() { Name = "Main", TemplateText = templateNameList, ModelType = "People" },
              new TemplateDef() { Name = "FullName", TemplateText = templateFullName, ModelType = "Person" },
            });

var users = new People();
People.PeopleList = new List<People>()
{
  new Person {FirstName = "John", LastName = "Smith" },
  new Person {FirstName = "Mary", LastName = "Jones” },
};

// The second parameter is the name we passed to TemplateDef
// Note this first template calls the second recursively
var result1 = template.Execute(users, "Main”);
// Here we call the other template
var result2 = template(new Person {FirstName="Bill", LastName = "Clinton"), “FullName”);
```
result1 will look like this:
```
<ul>
<li> John Smith </li>
<li> Mary Jones </li>
</ul>
```
Result2 will look like this:
```
<li> Bill Clinton </li>
```
As you can see you pass in the parameters for the name of the template, the text of the template and the type of the object you are passing in to a TemplateDef, and you can pass multiple templates. The names must be unique since they are all converted into one big Assembly. Note that #code{ blocks are shared for all templates.
You can recursively call a template with a @template(val) line, passing in the object of the template as a parameter (which you can get from the main template’s model.)
## Other Options
There are a couple of other parameters that you can pass to the TemplateEz constructors:
•	lazyCompile: this is false by default, but if true the template is not compiled immediately, however, if you execute the compiler will generate the assembly before doing so. This allows you to delay the work of compiling, however, it will mean you might get an error thrown at first execute, which we do not recommend. Instead, allow the compile to happen right away, and then any errors will take place right away.
•	includeCallingAssembly: this flag is true by default. Since generally the type you are passing in is defined in the calling assembly (the one that calls the template constructor) you probably want that assembly’s types available in the template. This happens by default, but you might want to exclude it, which this constructor flag allows.
## Debugging and Errors
Remember that TemplateEz works by converting your template into a function in a dynamically loaded DLL. So this means that if your C# blocks are bad, you can have some errors. If this happens the constructor (or if you are using lazyCompile = true, the Execute function) may throw an exception.
If this happens you should catch the TemplateEzException. This contains two very useful fields:
•	Code: this is the code that was generated from your template. It is a C# class, so you can easily examine it to see what went wrong.
•	CompileErrors: this is a property that is the result of the compile. It includes a property called Diagnostics that is a list of compiler errors.
So by comparing the Code and CompileErrors.Diagnostics properties you can easily track down what is going wrong with your template, or templates.


