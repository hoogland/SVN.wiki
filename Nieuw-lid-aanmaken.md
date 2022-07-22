Om een nieuw lid aan te maken is het het handigste om Postman calls direct naar de api te maken.
De volgende twee calls zijn nodig om te maken:

## Speler aanmaken
POST: https://www.svnieuwerkerk.nl/API/v1/index.php/members
![image](https://user-images.githubusercontent.com/7422392/180504040-0a592582-062f-458d-acf0-39dbcad41efb.png)


## Initiele rating aanmaken
Deze call maakt de eerste rating per de eerste van de maand aan

POST: https://www.svnieuwerkerk.nl/API/v1/index.php/members/<id_player>/rating
![image](https://user-images.githubusercontent.com/7422392/180504118-fb390acf-190f-49f8-9f8d-72efb04c9b55.png)
