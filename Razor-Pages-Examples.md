# Usage Examples for Razor Pages Apps

### Simple razor page
**/Pages/Index.cshtml**
```
@page
<h1>Index</h1>
```

***Usage***
```
@Url.Pages().Index() // => "/"
```