1. GIVEN I set {Content-Type} {header|querystring} to {application/json}
1. AND I set body to {value}
1. WHEN I {GET|POST to|PUT|DELETE} {/customers/1234}
1. THEN
1. AND response code should be {200}
1. AND response header {Content-Type} should be {regex}
1. AND response header {Content-Type} exists
1. AND response body is valid {XML|JSON}
1. AND response body contains {regex}
1. AND response body {path} {value}
