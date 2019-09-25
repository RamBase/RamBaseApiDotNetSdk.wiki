This flow is designed for web applications with servers that can store information and maintain state.

The SDK provides two methods, GetServerSideAuthenticationLink and LoginWithAuthorizationCodeAsync. Your application should call GetServerSideAuthenticationLink to get the link used to redirect the user to the RamBase authorization server. The method takes your callback url as a parameter.

```C#
string authLink = rbApi.GetServerSideAuthenticationLink("https://example.com/oauth2callback");
```

In an ASP.NET Core controller you could return the Redirect result:
```C#
return Redirect(rbApi.GetServerSideAuthenticationLink("https://example.com/oauth2callback"));
```

After the user has authorized your application they will be redirected to the callback url you provided. The callback will include an authorization code as a query parameter. You will need to exchange that code into an access token. For example in an ASP.NET controller:

```C#
[HttpGet]
public async Task<IActionResult> ExchangeAuthorizationCode([FromQuery] string code)
{
    await _api.LoginWithAuthorizationCodeAsync(code, "http://localhost:44349/oauth2callback");
    return Ok("Authorized");
}
```