Welcome to the test-project wiki!

## Rest API Routes 

Base URL: https://hackathon-test-spring.herokuapp.com/

* /api/newVisitor > **int** > _Returns the number of visits_
* /api/visits/new `{"count": 32}`
* /api/visits/all `[{"id":1,"dateTime":"2021-04-18T15:56:33.680599"},{"id":2,......]`

Wrapped in object:
* /api/model/visits/{id} `{"id":4,"dateTime":"2021-04-18T14:01:21.681","_links":{"self":{"href":"https://hackathon-test-s.....`
* /api/model/visits/all `{"_embedded":{"visitEntityList":[{"id":1,"dateTime":"2021-04-18T13:5.....`