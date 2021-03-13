ZI API a solution that offers an easy-to-use API integration and will reduce software development time related to integration between systems or independent APIs with codeless, drag and drop and on the fly code

1. Please  register service and do simple code at below
    http://localhost:8081/

2. After finish export the service using menu registration 


3. Download and Run the Agentapi jar at your local and then import the service what you want from step before (2). (please make sure the deploy is enable)



4. Testing:
http://localhost:8081/miniapi/service
Example payload test request:
{
    "name":"rest",
    "jsonObj":{
        "param1":"hello world"
    }
}


value name( rest ) please change with your service
and for parameter please put at inner jsonObj (whatever you want). this will take from the code map.get("param1") from your code.











