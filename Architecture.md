The software is written in python, with every attempt to have it work in both python2 and python3.

Being a web app, it requires a web framework. I have tried to keep the design flexible enough to support multiple frameworks, to both appease different audiences and to allow the software to be relevant when the fashion in web frameworks changes. To this end, it currently supports **cherrypy** and **flask** with the implementation details for each being isolated in their own modules. The module **App.py**, contains the logic for handling each URL and is framework-agnostic.

Likewise, the file **Api.py** contains all of the API handlers and is also framework-agnostic. Isolating this in its own module also facilitates deploying the API as a microservice.

Computationally expensive tasks are isolated from the main web app by means of the **RabbitMQ** messaging service. This allows the number of analysis clients to be easily expanded to meet the needs of the application. In the future, analysis clients could also be implemented in other languages, environments, etc. as needs arise.

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutWeb/blob/master/docs/architecture/Architecture.png?raw=true" alt="Architecture" width=1024/>
</p>