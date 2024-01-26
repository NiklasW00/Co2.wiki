**CO2 footprint web application** 
---------------------------------
The web application CO2 footprint is a project of DigiTec.Pilot in WS 23/24. The web developers are students from Clausthal University of Technology and Ostfalia University of Applied Sciences. This web application has been developed through the Django platform and allows users to calculate their daily CO2 emissions by entering information about their daily lives. The results can be shown via diagrams and can be recalculated by user. 

![features](https://github.com/NiklasW00/Co2/assets/145152362/8bf94eb8-5dad-4ba1-8b56-180507f0257c)

**User requirements** 
---------------------------------
* An application that allows easy calculation personal CO2 emissions and show the results.
* Users need the ability to access the application on mobile devices or PCs.
* Personalized settings and updating of user account to cater to their specific workflows and needs.
* An intuitive and user-friendly interface which makes inputting, updating and viewing easily.


**Feature overview**
---------------------------------
* Registration of web app with username, password and email.
* Account can be updated and deleted.
* After login, user can input information of daily activates in user interface.
* After calculation, the CO2 emissions can be shown.
* Compare personal usage average of CO2 emission is possible



**Architecture and technologies**
---------------------------------
In this project, Django framework has been used to develop the backend. Django is a highly feature-rich framework used for building large and complex web applications. It includes features like user authentication, admin interface, form handling, internationalization support, and more. Django is suitable for rapid development and offers robust security.The frontend architecture development uses the html and JavaScript to design web pages, while the CSS language is used to support the formatting of web pages. 
![architecture](https://github.com/NiklasW00/Co2/assets/145152362/c8ebecad-e074-42f0-9abd-6efa511ab403)

**CO2 emission calculation**
---------------------------------
Because of the convenience and lightness for the web app, CO2 emission calculation consists of three main components: household energy, transport selection and lifestyle (eating habits). Following methodologies show how to calculate CO2 emissions: 
* Energy consumption : CO2 = Econsumption [KWh] * 241 [g/KWh]
* Public transport 
  * Train : CO2 = distance[km]×0.62×80[g/mile]
  * Tram : CO2 = distance[km]×0.62×72[g/mile]
  * Bus  : CO2 = distance[km]×0.62×46[g/mile]
  * Bike : CO2 = distance[km]×0.62×40[g/mile]
  * Walk : CO2 = emission is included in food
* Private car 
  * Electric : CO2 = distance[km]×0.62×180[g/mile]
  * Gasoline : CO2 = distance[km]×0.62×290[g/mile]
* Life style 
  * Vegetarian : CO2 = 46 [kg/week]
  * Vegan : CO2 = 36 [kg/week]
  * With meat : CO2 = 61 [kg/week]



