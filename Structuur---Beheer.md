Structuur van de beheersite:

    /Settings   (algemene settings --> settings.class.php)
          /Gebruikers    
                /Overzicht
                /Gebruiker/{:id}   
          /Seizoenen
                /Overzicht
                /Seizoen/{:id}
    /Ledenadministratie
          /Ledenlijst
          /Lid/{:id}   (zonder = nieuw)
          /KNSBRating
    /Competities
          /Overzicht
          /Competitie/Nieuw
          /Competitie/:id/Instellingen
          /Competitie/:id/Deelnemers
          /Competitie/:id/Indeling
          /Competitie/:id/Stand
          /Competitie/:id/Rapportage
    /Extern
          /Teams (overzicht per seizoen)
                /Team/{:id}
          /Wedstrijd/{:id}

    /Tools
          /FENViewer
          /GameViewer
    /Help