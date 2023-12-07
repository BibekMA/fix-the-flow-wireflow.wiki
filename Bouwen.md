   ``` 
<!--
        Met qeuryselector kun je classes uit je css halen. 
        Dit gebruik je dus als je bepaalde voor bepaalde classes een interactie wilt maken 
        Dit is hoe je de code opschrijft: const footer = document.qeurySelector(".footer"); 
        Dus eerst Const, vervolgens hoe je het in je JS wilt noemen, daarna de qeuryselector, en in de "" schrijf je de .class op van je CSS
    
    -->
    <script>
      const hamburger = document.querySelector(".hamburger");
      const navMenu = document.querySelector(".nav-menu");

      hamburger.addEventListener("click", () => {
        hamburger.classList.toggle("active");
        navMenu.classList.toggle("active");
      });
    </script>

    <!--
      Met addEventListeners kun je bepaalde events toevoegen. Ik heb als event ("click") erin staan 
      Dit houdt in dat er een interactie plaats vindt op het moment dat je iets klikt. 
      Andere voorbeelden van Mouse events zijn: contextmenu(rechtermuisknop), mouseover/mouseout(als je met je muis erover heen gaat/eraf)
      en mouse move, zo heb je nog veel meer. 
    
     Wat ik heb gedaan is, als je hamburger.classList.toggle("active") komt er een stukje CSS, zodra je dus op de hamburger menu klikt komt er
     een CSS animatie dat de hamburger menu verandert naar een kruis.

     bij navMenu.classList.toggle("active"), komt er ook een stukje CSS met animatie te voorschijn, hierbij zie je de navMenu, in een dropdown achtige idee
    -->

    <!-- Bovenste gedeelte gaat over de leertaak van sprint 5 -->
```