Een API (Oftwel een Application Programming Interface) is eigenlijk een soort database en programma dat online werkt en dat jij kan aanroepen binnen in jouw code. API’s kunnen beide open source of closed source zijn waar de grotere API’s van grote bedrijven bijvoorbeeld een maandelijks plan hebben zodat je moet betalen voordat je hun service kan gebruiken. 

# Mijn API
De API waarvoor ik heb gekozen om uit te werken binnenin mijn project is een weer bericht. Als je je plannen maakt voor vandaag dan is het wel handig om te weten wat het weer buiten is dus dat kan je nu in een dynamische manier zien terwijl je mijn website gebruikt.

<img width="379" alt="image" src="https://user-images.githubusercontent.com/46448370/229818563-bfddfaa9-248e-4aaf-85fe-be543543cf85.png">

Dit werkt met de API van Weatherstack.com en de code om het werkend te krijgen ziet er zo uit: 
 
![image](https://user-images.githubusercontent.com/46448370/229818809-d7d06688-9149-403f-a515-c6230b287ffe.png)


Je haalt het op met de axios.get (een requirement dat je moet installeren om de API te laten werken) en dit stop je in de weatherResponse. Zodra het in de weatherResponse constant zit stuur je dat naar je template engine en dan ziet het er zo uit.

![image](https://user-images.githubusercontent.com/46448370/229818961-178ab2e1-7e91-492b-bb22-374d77fa5c8f.png)

Met Handlebars krijg je het heel gemakkelijk binnen in je design.
