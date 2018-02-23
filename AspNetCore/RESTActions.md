# REST Actions

The most flexible option is to return `IActionResult` or `async Task<IActionResult>`

| Response                    | Call |
|-----------------------------|----------|
| status code                 | return this.StatusCode(405);|
| created object with 201     | return this.Created(uri for location, created object) // adds the location header|
| GET / PUTupdate with 200    | return this.Ok(object);|
| Validation fail             | return return this.BadRequest(this.ModelState); |      