# AuthorizeAttribute

Access to actions can be controlled by applying the `[Authorize()]` attribute 
to either the controller and or the action.

It restrict the access to a subset of the users, create role claims when they log in:

``` csharp
    id.AddClaim(new Claim(ClaimTypes.Role, role));
```

And apply the attribute to restrict the roles:

``` csharp
    [Authorize(Roles = "writer")]
```

The acceptable roles can be a comma separated list (OR).

If a role requirement exists at both the controller and teh action level;
both must be satisfied together (AND)