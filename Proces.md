## Week 1

Deze week was een soort van introductie/ leer elkaar kennen week. We moesten hierin ons visitekaartje maken en deze visitekaartjes uiteindelijk op een teampagina plaatsen. Mijn visitekaartje is [hier](https://visitekaartje-17q9y3xxh-lottekoblens.vercel.app/) te bekijken. Bij deze opdracht mocht je alleen Vanilla HTML, CSS en JavaScript gebruiken. Hierbij heb ik een kleine animatie toegevoegd waarbij de tekst aanpast terwijl die roteert. 

## Week 2

In de tweede week zijn we aan de slag gegaan met de eindopdracht, een single page web app. Hierbij moesten we een user story kiezen, ik heb besloten mezelf wel uit te dagen door te kiezen voor de Healthy food checker. Deze user story heeft namelijk een barcode scanner nodig. Dit is iets wat ik nog nooit heb gedaan en dit zal dan ook wel een uitdaging worden voor mij. De barcode scanner is dan ook hetgeen waar ik in dit project met ben begonnen. Ik ben gaan onderzoeken hoe een barcode scanner werkt en heb deze werkend gekregen met onderstaande code.

```js
async function detect() {
  const barcodeDetector = new BarcodeDetector();
  const list = document.getElementById('barcode-list');
  let itemsFound = [];
  const mediaStream = await navigator.mediaDevices.getUserMedia({
    video: { facingMode: 'environment' },
  });

  const video = document.createElement('video');
  video.srcObject = mediaStream;
  video.autoplay = true;

  list.before(video);

  function render() {
    barcodeDetector
      .detect(video)
      .then((barcodes) => {
        barcodes.forEach((barcode) => {
          if (!itemsFound.includes(barcode.rawValue)) {
            itemsFound.push(barcode.rawValue);
            const li = document.createElement('li');
            li.innerHTML = barcode.rawValue; // deze moet in de url van de fetch
            list.appendChild(li);
          }
        });
      })
      .catch(console.error);
  }

  function renderLoop() {
    requestAnimationFrame(renderLoop);
    render();
  }
  renderLoop();
}
```

Toen de barcode scanner werkte, ben ik aan de slag gegaan met de styling. 

<img src="https://github.com/lottekoblens/foodchecker/blob/main/images/proces-styling.png" alt="styling" width="300"/>

En als laatste ben ik gaan werken aan verschillende states. De loading state heb ik toegepast wanneer de gebruiker drukt op 'Start scanning'. Het duurt dan even voordat de camera echt aangaat en daarom heb ik daar een icoon neergezet waaraan je ziet dat er nog geladen wordt.

## Week 3

Week 3 draaide om het refactoren van je code. Ik heb daarom elke functie die iets doet in zijn eigen module gezet. Verder heb ik hashing toegevoegd aan de web app. Als de gebruiker nu een product scant, dan komt de barcode van het gescande product in de url te staan. Op basis hiervan wordt de fetch uitgevoerd en wordt de informatie van het product aan de gebruiker getoond. 

Ook heb ik deze week een Activity diagram gemaakt. Deze zie je hieronder.

![Activity diagram v1](https://github.com/lottekoblens/foodchecker/blob/main/images/activitydiagram.png)

Naar aanleiding van het feedback gesprek aan het eind van de week ben ik de Activity diagram gaan verbeteren. 

![Activity diagram v2](https://github.com/lottekoblens/foodchecker/blob/main/images/activitydiagram-v2.png)

Ik ben de error state gaan verbeteren, zoals ook in de activity diagram te zien is. In plaats van alleen te plaatsen 'Product not found' heb ik een popup gemaakt waarin de gebruiker nog zelf de barcode kan invullen en opnieuw kan gaan zoeken. En ik geef daarbij de gebruiker ook de optie om opnieuw te gaan scanning. 

Omdat ik nog wat veranderingen heb doorgevoerd, heb ik mijn activity diagram nog een keer gemaakt. Dit is de uiteindelijke versie:

![Activity diagram](https://github.com/lottekoblens/foodchecker/blob/main/images/activitydiagram-final.png)