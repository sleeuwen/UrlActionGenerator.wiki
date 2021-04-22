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