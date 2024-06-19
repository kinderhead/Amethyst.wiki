Once the library is installed, a project can be created as follows:

```csharp
[Project]
public partial class MyProject(DP pack) : Project(pack)
{
    public override string Namespace => "test";

    protected override void Init()
    {
        // Initialize global variables here
    }

    protected override void Main()
    {
        // Ran on reload
        // Do not set class properties here because this function is not guaranteed to be ran before others
    }

    protected override void Tick()
    {
        // Ran on tick
    }
}
```

The project can be compiled with:
```csharp
var pack = new DP("Wow", "test.zip");

// Optional, but very useful if something goes wrong
Project.Settings.VerifyMacros = true;

var proj = Project.Create<MyProject>(pack);
proj.Build();

// Optional, but nice
pack.Optimize();
pack.Build();
```