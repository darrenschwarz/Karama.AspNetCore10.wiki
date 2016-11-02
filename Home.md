Welcome to the Karama.AspNetCore10 wiki!


`public interface ICurrentPrincipalAccessor {`
  `ClaimsPrincipal CurrentPrincipal { get; }`
`}`

`public class HttpContextCurrentPrincipalAccessor : ICurrentPrincipalAccessor {`
  `private IHttpContextAccessor _httpContextAccessor;`
  
  `public HttpContextCurrentPrincipalAccessor(IHttpContextAccessor httpContextAccessor) {`
    `_httpContextAccessor = httpContextAccessor;`
  `}`
  
  `public ClaimsPrincipal CurrentPrincipal { get { return _httpContextAccessor.HttpContext.User; }  }`
`}`

`// In Startup.cs`

`public IServiceProvider  ConfigureServices(IServiceCollection services) {`
 `// everything else...`
 `services.AddSingleton<ICurrentPrincipalAccessor, HttpContextCurrentPrincipalAccessor>();`
`}`

`// In your service class`

`public class MyTestableServiceClass {`
  `private ICurrentPrincipalAccessor _currentPrincipalAccessor;`
  `public MyTestableServiceClass(ICurrentPrincipalAccessor currentPrincipalAccessor) {`
    `_currentPrincipalAccessor = currentPrincipalAccessor;`
  `}`
  
  `public void MyServiceMethod() {`
    `var userId = _currentPrincipalAccessor.CurrentPrincipal.GetUserId();`
    `// ... etc`
  `}`
`}`