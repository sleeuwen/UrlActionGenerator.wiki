# Usage examples for MVC apps

This page shows how you can use UrlActionGenerator and what methods are generated in what scenario.

### Simple controller action
**Controller:**
```csharp
public class HomeController : Controller
{
    public IActionResult Index()
    {
        return View();
    }
}
```

**Usage:**
```C#
Url.Actions().Home.Index() // returns "/Home/Index"
```

### Simple controller action with parameters (including default parameter values)
**Controller:**
```csharp
public class HomeController : Controller
{
    public IActionResult Search(int page, int pageSize = 20)
    {
        return View();
    }
}
```

**Usage:**
```C#
Url.Actions().Home.Search(1); // returns "/Home/Search?page=1"
Url.Actions().Home.Search(2, 50); // returns "/Home/Search?page=2&pageSize=50"
```

### Simple controller action inside an area
**Controller:**
```csharp
[Area("Admin")]
public class HomeController : Controller
{
    public IActionResult Index(string str)
    {
        return View();
    }
}
```

**Usage:**
```C#
Url.AdminActions().Home.Index("value"); // returns "/Admin/Home/Index?str=value"
```