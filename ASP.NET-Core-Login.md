Now let's add functionality that will sign a user in and out.

## Visual Studio

#### Add Controller

Create a new class `AccountController` under the folder `Controllers`, with two actions `Signin` and `Signout`.

```c#
[Route("[controller]/[action]")]
public class AccountController : Controller
{
  [HttpGet]
  public async Task Signin(string returnUrl = "/")
  {
    await HttpContext.ChallengeAsync("Auth0", new AuthenticationProperties()
    {
      RedirectUri = returnUrl
    });
  }

  [HttpGet]
  public async Task Signout()
  {
    await HttpContext.SignOutAsync("Auth0", new AuthenticationProperties
    {
      RedirectUri = Url.Action("Index", "Home")
    });

    await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);
  }
}
```

> **<p>NOTE</p>**
> In the method `Startup.ConfigureServices`, I set the option `LoginPath` to value `/Account/Signin`. That's because the default path is `/Account/Login`, but I need it to be `/Account/Signin`.

#### Add Partial View

Create a new partial view `_LoginPartial` under the folder `Views\Shared`, to render Sign in and Sign out links/buttons.

```html
@using Microsoft.AspNetCore.Authentication
@using Microsoft.Extensions.Options

@if (User.Identity.IsAuthenticated)
{
  <ul class="nav navbar-nav navbar-right">
    <li><a asp-controller="Account" asp-action="Signout">Sign out</a></li>
  </ul>
}
else
{
  <ul class="nav navbar-nav navbar-right">
    <li><a asp-controller="Account" asp-action="Signin">Sign in</a></li>
  </ul>
}
```

#### Insert Partial View

Modify the view `_Layout` under the folder `Views\Shared`, to insert the partial view `_LoginPartial`.

```html
    <div class="navbar-collapse collapse">
      <ul class="nav navbar-nav">
      ...
      </ul>
      @await Html.PartialAsync("_LoginPartial")
    </div>
  </div>
</nav>
<div class="container body-content">
  @RenderBody()
  <hr />
  <footer>
    <p>&copy; 2018 - OneGit</p>
  </foote
```

## What's next?

[[ASP.NET Core Profile]]