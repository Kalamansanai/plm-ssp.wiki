# gridbox tanulás frontendhez:

játék linkje: https://flexboxfroggy.com/

# jegyzetek:  
justify-content:  
<img width="671" alt="flex-start Az elemek a konténer bal oldalára igazodnak" src="https://user-images.githubusercontent.com/71042542/208087656-1b216047-d4ca-4f16-92bb-602d321479f9.png">

￼
align-items:  
<img width="523" alt="flex-start Az elemek a konténer tetejére igazodnak" src="https://user-images.githubusercontent.com/71042542/208087669-6d4cea05-9e35-4305-b7c5-8d49de1a7617.png">


flex-direction:  
<img width="589" alt="row-reverse Az elemek a szöveg irányával ellentétes sorrendben helyezkednek e" src="https://user-images.githubusercontent.com/71042542/208087704-20ed378d-ab33-412b-b97f-b8148201ac04.png">
  
- ha a direction “reversed” lesz, akkor az “end” és “start” felcserélődik
- ha a flex direction értéke column (oszlopos), akkor a justify-content már a függőleges, míg az align-items a vízszintes elrendezésre vonatkozik.  

- order: (num) - megadja egy elem helyét
- align-self - ugyanazt az értéket veheti fel mint az align-items

flex-wrap:  
<img width="504" alt="nowrap Minden elem egyetlen sorba tömörödik" src="https://user-images.githubusercontent.com/71042542/208087724-b4f86858-9bf4-4a13-a84e-463a6dab63ee.png">

 flex-direction és a flex-wrap tulajdonságok olyan gyakran használatosak együtt, hogy létrejött a rövidítésükként és ötvözésükként szolgáló flex-flow tulajdonság. Ez az egyszerűsített tulajdonság a két másik tulajdonság értékei közül kaphat értékeket, melyeket egymástól space (szóköz) választ el.
Például használhatod a flex-flow: row wrap kódot, hogy betördelt sorokat kapj.

align-content:  
<img width="510" alt="flex-start A sorok a konténer tetejére rendezödnek" src="https://user-images.githubusercontent.com/71042542/208087750-269c3d29-5136-4ab6-9374-13a8f0d1294b.png">

