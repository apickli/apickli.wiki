GIVEN I set {Content-Type} {header|querystring} to {application/json}
AND I set body to {value}
WHEN I {GET|POST to|PUT|DELETE} {/customers/1234}
THEN
AND response code should be {200}
AND response header {Content-Type} should be {regex}
AND response header {Content-Type} exists
AND response body is valid {XML|JSON}
AND response body contains {regex}
AND response body {path} {value}
