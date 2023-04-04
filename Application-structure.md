Voor mijn applicatie heb ik 2 pagina’s gemaakt maar ik had niet genoeg tijd om mijn profiel pagina goed in te vullen met de benodigde data. Wel werken ze samen door dat je op de kalender kan klikken op de profiel pagina om te komen op de pagina met de kalender. 
Wat hier gebeurt daarna is dat het alle activiteiten die in de database staat in laad en een mooie knop ervan maakt. Je ziet ook 3 radio buttons die je moet klikken om te laten zien waar jij een activiteit in wil verplaatsen. Je kan met mijn versie op dit moment maar 1 activiteit in 1 dag deel stoppen. Je klikt dus op het bolletje met de zon en dan op “koffie date” en dan stop je de koffie date in de middag dag deel. 

Dit wordt allemaal gedaan in een post route die er zo uit ziet:

<img width="452" alt="image" src="https://user-images.githubusercontent.com/46448370/229814034-cd815e4e-599f-4484-b46e-dd77f8a91cca.png">

Natuurlijk wil je daarna ook de activiteit weer kunnen verwijderen uit het dagdeel. Daarvoor heb ik een andere post gemaakt die er zo uit ziet:

<img width="452" alt="image" src="https://user-images.githubusercontent.com/46448370/229814181-3638d93e-2e2a-4234-a3c4-d63f84756882.png">

Als je dan het icoon klikt van dat specifieke activiteit in dat dagdeel dan zet het de timeOfDay naar null en verwijdert het dan uit het dagdeel.

# Routes
Ik heb 2 routes geconfigureerd voor mijn 2 pagina’s maar gebruik eigenlijk alleen mijn “Activitities” route. In de activities route wordt ook alles aangeroepen dat te maken heeft met het opzetten van jouw activiteiten van de dag.

<img width="452" alt="image" src="https://user-images.githubusercontent.com/46448370/229814345-99db4ecc-1193-4ab5-9283-fe0be9a6c1bc.png">
