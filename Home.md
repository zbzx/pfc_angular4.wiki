# Welcome to the pfc_angular4 wiki!
### How to deploy and integrate

***

1. ng build --prod --base-href https://zbzx.github.io/pfc_angular4/
2. ngh 
3. https://zbzx.github.io/pfc_angular4/

     What You need

     ghpages module in addition to npm and angular-cli

     npm install -g angular-cli-ghpages

     resource would be available at https://zbzx.github.io/pfc_angular4/

4. Sprint Boot with embedded TOMCAT/Jetty/Undertow on server side
5. Integrate SpringBoot server and Angular 4 client
Up to now, Angular4-Client and SpringBoot server work independently on ports 8080 and 4200.
Goal of below integration: the client at 4200 will proxy any /api requests to the server.
Step to do:
– Create a file proxy.conf.json under project angular4-client folder with content:
{
	"/api": {
		"target": "http://localhost:8080",
		"secure": false
	}
}
Edit package.json file for “start” script:
"scripts": {
    "ng": "ng",
    "serve": "ng serve --proxy-config proxy.conf.json",
    ...
}

5. Deployment of Spring Boot server with angular4 client:
– Manually copy all files from dist folder to /src/main/resources/static folder of SpringBoot server project.
– Using Maven plugin to copy all files from dist folder to /src/main/resources/static folder of SpringBoot server project.
