
<h2>API Gateway | https://api-gateway-hackathon.herokuapp.com</h2>

> <h4>Authentication</h4>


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
            <td>POST</td>
            <td></td>
            <td>{username : string, password : string}</td>
            <td>{token : string}</td>
        </tr>
        <tr>
            <td>/register</td>
            <td>POST</td>
            <td></td>
            <td>{username : string, password : string, email : string} </td>
            <td>{token : string}</td>
        </tr>
        <tr>
            <td>/isAuthenticated</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>boolean</td>
        </tr>
        <tr>
            <td>/getUser</td>
            <td>GET</td>
            <td></td>
            <td>{username : string, password : string}</td>
            <td>{id : int, username : string, email : string}</td>
        </tr>
        <tr>
            <td>/isAuthenticated</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>boolean</td>
        </tr>
    </tbody>
</table>

<br/>
<br/>

> <h4>Tasks</h4>

<table>
    <thead>
        <tr>
            <th colspan="4">/api/taskService</th>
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
            <td>/tasks</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>[Task : List]</td>
        </tr>
        <tr>
            <td>/tasks/{id} </td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
        </tr>
    </tbody>
</table>

<br/>
<br/>

> <h4>Composition</h4>

<table>
    <thead>
        <tr>
            <th colspan="4">/api/compose</th>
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
            <td>/user/tasks</td>
            <td>GET</td>
            <td>Authorization : Bearer ${token}</td>
            <td></td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
        </tr>
        <tr>
            <td>/task</td>
            <td>POST</td>
            <td>Authorization : Bearer ${token}</td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
        </tr>
    </tbody>
</table>

<br/>
<br/>

<h2>API Authentication | https://authentication-api-hackathon.herokuapp.com</h2>

<table>
    <thead>
        <tr>
            <th colspan="4">Authentication endpoints</th>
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
            <td>/authenticate </td>
            <td>POST</td>
            <td></td>
            <td>{username : string, password : string}</td>
            <td>{token : string}</td>
        </tr>
        <tr>
            <td>/register</td>
            <td>POST</td>
            <td></td>
            <td>{username : string, password : string, email : string} </td>
            <td>{token : string}</td>
        </tr>
        <tr>
            <td>/isAuthenticated</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>boolean</td>
        </tr>
        <tr>
            <td>/getUser</td>
            <td>GET</td>
            <td></td>
            <td>{username : string, password : string}</td>
            <td>{id : int, username : string, email : string}</td>
        </tr>
        <tr>
            <td>/isAuthenticated</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>boolean</td>
        </tr>
    </tbody>
</table>

<br/>
<br/>

<h2>API Tasks| https://task-api-hackathon.herokuapp.com</h2>

<table>
    <thead>
        <tr>
            <th colspan="4">Tasks endpoints</th>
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
            <td>/tasks</td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>[Task : List]</td>
        </tr>
        <tr>
            <td>/tasks</td>
            <td>POST</td>
            <td>Authorization : Bearer ${token}</td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
        </tr>
        <tr>
            <td>/tasks/{id} </td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
        </tr>
        <tr>
            <td>/ofuser/{userId} </td>
            <td>GET</td>
            <td></td>
            <td></td>
            <td>JSON [Task : List]</td>
        </tr>
    </tbody>
</table>

<br/>
<br/>

<h2>API Composition| https://composition-api-hackathon.herokuapp.com</h2>

<table>
    <thead>
        <tr>
            <th colspan="4">Composition endpoints</th>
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
            <td>/user/tasks</td>
            <td>GET</td>
            <td>Authorization : Bearer ${token}</td>
            <td></td>
            <td>[{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}]</td>
        </tr>
        <tr>
            <td>/task</td>
            <td>POST</td>
            <td></td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
            <td>{name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss}</td>
        </tr>
    </tbody>
</table>