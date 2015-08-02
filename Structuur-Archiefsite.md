Structuur site

    /Extern
        /seizoen/{:seizoen}             --> Overzicht teams in een seizoen
            /team/{:team}               --> Uitslagen & standen team in het betreffende seizoen
        /team/{:team}                   --> Statistieken resultaten

    /Intern
        /seizoen/{:seizoen}/            --> Overzicht competities in een seizoen
            /competitie/{:competitie}   
                /stand                  --> stand in de laatste ronde (default)
                /kruistabel             --> kruistabel van de laatste ronde
                /partijen               --> partijen in de laatste ronde          
                /speler/{:id}           --> Overzicht partijen & performance van speler
                /ronde/{:ronde}         
                    /stand              --> Stand in de ronde (default)
                    /kruistabel         --> kruistabel betreffende ronde
                    /partijen           --> partijen van de betreffende ronde

    /Spelers                            --> Overzicht van alle spelers
        /{:id}                          --> Algemene gegevens speler (Rating; Kampioenschappen)
             /intern                    --> Statistieken interne resultaten + partijen
             /extern                    --> Statistieken externe resultaten + partijen
    
    /Historie
        /Kampioenen
        /Bestuur

