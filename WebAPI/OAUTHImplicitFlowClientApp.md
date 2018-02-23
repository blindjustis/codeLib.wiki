# Implementing an OAUTH implicit grant client application

The implicit grant does not give the client access to the resource owners credentials.

The Authentication endpoint will display the login page and process it's submit.

Thus a web client application will typically trigger the authentication in another window (or iframe?)

The ui in this example uses Javascript to trigger the window on clicking a button with the id `Authorize`:

thie below is in an mvc view hence the values @(Paths.AuthorizationServerBaseAddress + Paths.AuthorizePath) etc.
``` Javascript
 (function ($) {
            var authorizeUri = '@(Paths.AuthorizationServerBaseAddress + Paths.AuthorizePath)';
            var tokenUri = '@(Paths.AuthorizationServerBaseAddress + Paths.TokenPath)';
            var apiUri = '@(Paths.ResourceServerBaseAddress + Paths.MePath)';
            var returnUri = '@Paths.ImplicitGrantCallBackPath';

            $('#Authorize').click(function () {
                var nonce = 'my-nonce';

                var uri = addQueryString(authorizeUri, {
                    'client_id': '7890ab',
                    'redirect_uri': returnUri,
                    'state': nonce,
                    'scope': 'bio notes',
                    'response_type': 'token',
                });

                window.oauth = {};
                window.oauth.signin = function (data) {
                    if (data.state !== nonce) {
                        return;
                    }

                    $('#AccessToken').val(data.access_token);
                }

                window.open(uri, 'Authorize', 'width=640,height=480');
            });

              function addQueryString(uri, parameters) {
                var delimiter = (uri.indexOf('?') == -1) ? '?' : '&';
                for (var parameterName in parameters) {
                    var parameterValue = parameters[parameterName];
                    uri += delimiter + encodeURIComponent(parameterName) + '=' + encodeURIComponent(parameterValue);
                    delimiter = '&';
                }
                return uri;
            }
        })(jQuery);
```

Note that it adds a function to the current window: `window.oauth.signin`.
It stores the token (in this case) in a field with an id of `AccessToken`

Clicking the button creates the window and navigates to the authorization url.
When the authorization server is done, it will redirect the window to `Paths.ImplicitGrantCallBackPath`

This will render a view with the following code:

``` Javascript
(function ($) {
            function getFragment() {
                if (window.location.hash.indexOf("#") === 0) {
                    return parseQueryString(window.location.hash.substr(1));
                } else {
                    return {};
                }
            }

            function parseQueryString(queryString) {
                var data = {},
                    pairs, pair, separatorIndex, escapedKey, escapedValue, key, value;

                if (queryString === null) {
                    return data;
                }

                pairs = queryString.split("&");

                for (var i = 0; i < pairs.length; i++) {
                    pair = pairs[i];
                    separatorIndex = pair.indexOf("=");

                    if (separatorIndex === -1) {
                        escapedKey = pair;
                        escapedValue = null;
                    } else {
                        escapedKey = pair.substr(0, separatorIndex);
                        escapedValue = pair.substr(separatorIndex + 1);
                    }

                    key = decodeURIComponent(escapedKey);
                    value = decodeURIComponent(escapedValue);

                    data[key] = value;
                }

                return data;
            }

            var fragments = getFragment();
            if (window.opener && window.opener.oauth && window.opener.oauth.signin) {
                window.opener.oauth.signin(fragments);
            }
            window.close();
        })(jQuery);
```

Note that this extracts the token and calls the javascript function added to the opening window : `window.opener.oauth.signin`
To get the token back in the UI.

It then closes the child window.

The client UI can now call the resources REST api. This example binds a button id CallApiNote the Remote REST API must be CORS complient (see other doc):

``` javascript
           $('#CallApi').click(function () {
                $.ajax(apiUri, {
                    beforeSend: function (xhr) {
                        xhr.setRequestHeader('Authorization', 'Bearer ' + $('#AccessToken').val());
                    },
                    dataType: 'text',
                    crossDomain: true,
                    cache: false,
                    success: function (data) {
                        console.log(data);
                        $('#output').text(data);
                    },
                    error: function (jqxhr, status, errorThrown) {
                        console.log(status);
                        console.log(errorThrown);
                        $('#output').text(errorThrown);
                    }
                });
            });
```