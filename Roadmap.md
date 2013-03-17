## v1.1

### New improved parsing engine

A number of different improvement have been made to the parsing engine.

### Support collections

Many arguments can now be collected as part of a list. Types supported are `string`, `int`, `double` and `bool`

For example arguments such as

`--filenames C:\file1.txt C:\file2.txt C:\file3.txt`

can be parsed to a list using

```
static void Main(string[] args)
{
   var parser = new FluentCommandLineParser();

   var filenames = new List<string>();

   parser.Setup<List<string>>("f", "filenames")
         .Callback(items => filenames = items);

   parser.Parse(args);

   Console.WriteLine("Input file names:");

   foreach (var filename in filenames)
   {
      Console.WriteLine(filename);
   }
}
```

output:

```
Input file names
C:\file1.txt
C:\file2.txt
C:\file3.txt
```

### Combined short options

Options x, y and z can be combined which applies any specified argument to them all.

`-xyz value`

```
static void Main(string[] args)
{
   var parser = new FluentCommandLineParser();

   string xVal = null;
   string yVal = null;
   string zVal = null;

   parser.Setup<string>("x").Callback(x => xVal = x);
   parser.Setup<string>("y").Callback(y => yVal = y);
   parser.Setup<string>("z").Callback(z => zVal = z);
   
   parser.Parse(args);

   Console.WriteLine("x is " + xVal);
   Console.WriteLine("y is " + yVal);
   Console.WriteLine("z is " + zVal);
}
```

output:

```
x is value
y is value
z is value
```
