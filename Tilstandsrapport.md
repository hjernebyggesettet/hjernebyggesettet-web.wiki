# 3. oktober 2019

## Gode ting med koden

Koden er splittet opp på en noenlunde grei måte. Fint å ha egne "views" som i all hovedsak viser data i nettleservinduet, mens "models" omhandler de abstrakte nevron- og synapsemodellene og hvordan de fungerer.

## Mindre gode ting med koden

Mye av koden er overkomplisert. Spesielt modellene kan nok forenkles en del. Ser ut som det er et slags ID-system der blant annet, tror det er meningsløst.

Burde bruke et moderne javascriptrammeverk for å endre på DOM, typ React eller Vue. Å manipulere DOM direkte med javascript er slitsomt og verbost. Jeg mener også at HTML, CSS og JS er dårlig partisjonert, og dette er noe React og Vue fikser. 

En del utkommentert kode. Dette er dårlig praksis og burde være fjernet.