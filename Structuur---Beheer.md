Structuur van de beheersite:

    /Settings   (algemene settings --> settings.class.php)
          /Gebruikers    
                /Overzicht
                /{:id}   
          /Seizoenen
                /Overzicht
                /{:id}
    /Ledenadministratie
          /Ledenlijst
          /Lid/{:id}   (zonder = nieuw)
          /KNSBRating
    /Competities
          /Overzicht
          /Nieuw
          /:id/Instellingen
          /:id/Deelnemers
          /:id/Indeling
          /:id/Stand
          /:id/Rapportage
    /Extern
          /Teams (overzicht per seizoen)
                /Team/{:id}
          /Wedstrijd/{:id}

    /Tools
          /FENViewer
          /GameViewer
    /Help