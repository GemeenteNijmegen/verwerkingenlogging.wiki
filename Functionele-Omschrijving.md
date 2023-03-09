![vwlog_2e_opzet drawio(3)](https://user-images.githubusercontent.com/7393481/223963754-10c8cfad-27bb-4feb-8d31-59cf189b1aa9.png)

# 1. Application(s)
[Bestaat uit] de verschillende applicaties die een verwerking uitvoeren en dit vervolgens loggen naar het verwerkingenlogging register. Hiervoor wordt een API (3) blootgesteld waar[naar] de applicaties, afhankelijk van de verwerking, verschillende verzoeken kunnen sturen.

# 2. Verzoeken (standaard)
De verzoeken die uitgevoerd kunnen worden richting de API (3), gebaseerd op de VNG standaard 'Bewerking API voor logging van verwerkingen': 
- GET /verwerkingsacties
- POST /verwerkingsacties
- PATCH /verwerkingsacties
- GET /verwerkingsacties/{actieId}
- PUT /verwerkingsacties/{actieId}
- DELETE /verwerkingsacties/{actieId}

# 3. API Gateway
De API gateway is opgesteld aan de hand van de standaard zoals beschreven in de VNG 'Bewerking API voor logging van verwerkingen'. 

# 4. Instant Response
De applicaties moeten een instant response krijgen om het proces aan de applicatie kant verder uit te kunnen voeren. (als een direct response niet nodig is dan zullen de applicaties hier mee om moeten kunnen gaan. En moet dit proces opgenomen worden in de standaard). In het geval van een [POST en PUT?] moet de response bestaan uit het volledige originele request uitgebreid met een actieId en een URL. De [gen lambda] (5) is hier verantwoordelijk voor.

# 5. Gen Lambda
De actieId en URL worden gegenereerd in de lamdba. De lambda voegt het originel request samen met de gegenereerde actieId en URL tot een nieuwe message. Vervolgens wordt de message terug gestuurd (instant response) naar de applications (1) via de API gateway (3). De message wordt ook naar een S3 bucket (?) gestuurd als backup en als laatste naar de SQS queue (?) gestuurd voor verdere verwerking van de message.