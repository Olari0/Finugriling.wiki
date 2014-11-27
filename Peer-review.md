Peer review for Rapid Prototyping Engine for AngularJS applications

##Code review
Pull the code from the source code repository, build it and analyze the source code. List found bugs, design issues, antipatterns, inefficient code, etc.

##Installation test. 
Installation guide is well detailed and good. Got the application built and working without any major problems. Only tiny error is that the server runs on port 8080 but that might depend on the client's PC.

During the install process when doing: Go to protoAngular folder in command line and execute:
npm install

I got these two warnings at start:

npm WARN package.json angularprototypeengine@0.0.1 no repository field.

npm WARN package.json angularprototypeengine@0.0.1 No README data

but they didn't seem to be effecting the overall process. 

##Acceptance test. 
Taking requirements into account, go through the functionality of the application and verify whether it corresponds to the requirements. Make sure what features are supposed to work in the version you are conducting tests upon, you might need to communicate with the reviewed team for this. 