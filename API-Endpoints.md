<h1>API Endpoints</h1>

<table>
    <thead>
        <tr>
            <th colspan="4">/api/authenticationService</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Endpoint</th>
            <th>Method</th>
            <th>Header</th>
            <th>Body</th>
            <th>Response</th>
        </tr>
        <tr>
            <td>/authenticate</td>
            <td></td>
            <td>POST</td>
            <td>{username : string, password : string}</td>
            <td>{token : string}</td>
        </tr>
        <tr>
            <td>/register</td>
            <td></td>
            <td>POST</td>
            <td>{username : string, password : string, email : string} </td>
            <td>{token : string}</td>
        </tr>
        <tr>
            <td>/isAuthenticated</td>
            <td></td>
            <td>GET</td>
            <td>NONE</td>
            <td>boolean</td>
        </tr>
    </tbody>
</table>