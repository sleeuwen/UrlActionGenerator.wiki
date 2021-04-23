# Usage Examples for Razor Pages Apps

### Simple razor page
**/Pages/Index.cshtml**
```razor
@page
<h1>Index</h1>
```

***Usage***
```C#
@Url.Pages().Index() // => "/"
```

### Razor page with route parameters
**/Pages/Details.cshtml**
```razor
@page "{id:int}"
<h1>Detail</h1>
```

***Usage***
```C#
@Url.Pages().Detail(id: 2) // => "/Detail/2"
```

### Razor page with model 
***/Pages/Model.cshtml***
```razor
@page
@model AspNetCoreSamplePages.Model
<h1>Model</h1>
```

***/Pages/Model.cshtml.cs***
```C#
namespace AspNetCoreSamplePages
{
    public class Model
    {
        public void OnGet(int page)
        {
            //...
        }
    }
}
```

***Usage***
```C#
@Url.Pages().Model(page: 2) // => "/Model?page=2"
```


### Page in an area
***/Areas/Admin/Pages/Index.cshtml***
```razor
@page
<h1>Admin Area</h1>
```

***Usage***
```C#
@Url.AdminPages().Index() // => "/Admin/"
```