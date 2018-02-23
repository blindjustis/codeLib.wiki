# Claims

you can check for claims with (example) (where `Constants.ClaimId.Companyid` is
an application constant)

```csharp
public Guid SecureCredentials(ClaimsPrincipal idp)
{
    var id = idp.Identity as ClaimsIdentity;
    var company = id.Claims.Single(c => c.Type == Constants.ClaimId.Companyid).Value;
    return Guid.Parse(company);
}
```

In a web context, the principal is usually available from the  `User` property in the controller.

You can add claims to an identity like:

```csharp
public ClaimsIdentity GetClaims(ClaimsIdentity id = null)
{
    if(null == id) id = new ClaimsIdentity(AuthType);
    id.AddClaim(new Claim(Constants.ClaimId.Companyid, CompanyId.ToString()));
    return id;
}
```

## Roles

note the safest way to use roles to interoperate with asp.net is:
(Roles is `IEnumerable<string>` )

note that the claim type declares the claim name for roles.

```csharp
foreach (var role in Roles)
{
    id.AddClaim(new Claim(id.RoleClaimType, role));
}

//and

Roles = id.Claims.Where(c => c.Type == id.RoleClaimType).Select( c => c.Value).ToArray();
```

## Username
again note that the claim will declare the name (username) of the claim property.

```csharp
Name = id.Claims.Single(c => c.Type == id.NameClaimType).Value;
```

