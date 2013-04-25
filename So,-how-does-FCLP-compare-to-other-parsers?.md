Here is a basic syntax comparison between the Fluent Command Line Parser and other popular command line parsers. The examples are taken from the main pages and have been converted into FCLP syntax to show a side-by-side comparison. 
<table width="100%">
  <tr>
    <th>NDesk.Options</th>
    <th>Fluent Command Line Parser</th>
  </tr>
  <tr>
    <td valign="top">
```c#
static void Main(string[] args)
{
   string data = null;
   bool help   = false;
   int verbose = 0;

   var p = new OptionSet () {
      { "file=",      v => data = v },
      { "v|verbose",  v => { ++verbose; } },
      { "h|?|help",   v => help = v != null },
   };
   
   List<string> extra = p.Parse (args);	
}
```
    </td>
    <td valign="top">
```c#
static void Main(string[] args)
{
   var fclp = new FluentCommandLineParser();

   string data = null;
   bool verbose = false;
   bool help   = false;

   fclp.Setup<string>("file")
       .Callback(f => data = f);

   fclp.Setup<bool>('v', "verbose")
       .Callback(v => verbose = v);

   fclp.SetupHelp("h", "?", "help")
       .Callback(() => help = true);

   var result = fclp.Parse(args);
}
```
    </td>
  </tr>
  <tr>
    <th>Command Line Parser</th>
    <th>Fluent Command Line Builder</th>
  </tr>
  <tr>
    <td valign="top">
```c#
// Define a class to receive parsed values
class Options
{
   [Option('r', "read", Required = true,
      HelpText = "Input file to be processed.")]
   public string InputFile { get; set; }

   [Option('v', "verbose", DefaultValue = true,
      HelpText = "Prints all messages to standard output.")]
   public bool Verbose { get; set; }

   [ParserState]
   public IParserState LastParserState { get; set; }

   [HelpOption]
   public string GetUsage()
   {
      return HelpText.AutoBuild(this, (HelpText current) => 
         HelpText.DefaultParsingErrorsHandler(this, current));
   }
}
// Consume them
static void Main(string[] args)
{
   var options = new Options();
   
   if (Parser.Default.ParseArguments(args, options))
   {
      // Values are available here
      if (options.Verbose)
         Console.WriteLine("Filename: {0}", options.InputFile);
   }
}
```
    </td>
    <td valign="top">
```c#
// Define a class to receive parsed values
public class Options
{
   public string InputFile { get; set; }
   public bool Verbose { get; set; }
}
// Consume them
static void Main(string[] args)
{
   var fclb = new FluentCommandLineBuilder<Options>();

   fclb.Setup(option => option.InputFile)
       .As('r', "read")
       .WithDescription("Input file to be processed.")
       .Required();
			
   fclb.Setup(option => option.Verbose)
       .As('r', "read")
       .WithDescription("Prints all messages to standard output.")
       .SetDefault(true);

   fclb.SetupHelp("?", "help")
       .Callback(txt => Console.WriteLine(txt));

   var result = fclb.Parse(args);

   if (result.HasErrors == false)
   {
      // Values are available here
      if (fclb.Object.Verbose)
         Console.WriteLine("Filename: {0}", fclb.Object.InputFile);
   }
}
```
    </td>
  </tr>
</table>