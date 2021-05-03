Welcome to the test-project wiki!

### PostgreSQL : 

*    Host : bwdayms7rjzrtih6ns0h-postgresql.services.clever-cloud.com
*    Database : bwdayms7rjzrtih6ns0h
*    Username : uu77wk9urlaronkjh27e
*    Password : fVOGDYLU8wIPUeatuJ8E
*    Port : 5432
*    psql local : psql -h bwdayms7rjzrtih6ns0h-postgresql.services.clever-cloud.com -p 5432 -U uu77wk9urlaronkjh27e -d bwdayms7rjzrtih6ns0h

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

### Micro-services paths:
**Task API :**
*https://task-api-hackathon.herokuapp.com/tasks
  * / -  `JSON [Task : List] | GET`
  * / - `JSON {name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss} | POST`
  * /{id} - `JSON {name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss} | GET`
  * /ofuser/{userId} - `JSON [Task : List] | GET`

**Authentication API**
* https://authentication-api-hackathon.herokuapp.com
  * /authenticate - `JSON {username : string, password : string} | POST`
  * /register - `JSON {username : string, password : string, email : string} | POST`
  * /isAuthenticated - `Header 'Authorization : <token>' | GET`

**Composition API**
* https://composition-api-hackathon.herokuapp.com
  * /user/tasks - `Header 'Authorization : <token>' return JSON {username : string, password : string} | GET`
  * /task - `JSON {name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss} | POST`

**Gateway API**
* https://api-gateway-hackathon.herokuapp.com
  * /api/authenticationService
 
  * /api/taskService
      * /tasks -  `JSON [Task : List] | GET`
      * /tasks - `JSON {name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss} | POST`
      * /tasks/{id} - `JSON {name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss} | GET`
      * /tasks/ofuser/{userId} -  `JSON [Task : List] | GET`

   * /api/compose
      * /user/tasks - `Header 'Authorization : <token>' return JSON {username : string, password : string} | GET`
      * /task - `JSON {name : string, start : yyyy-MM-dd HH:mm:ss, end : yyyy-MM-dd HH:mm:ss} | POST`
