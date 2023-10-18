Welcome to the your-tribe-for-life-profile-card wiki!

# Analyseren

Ik moet duiken in de framework Sveltekit 

Defenition of done:
- Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je werk gedocumenteerd in de Readme en Wiki
- Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren
- Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen
- Je toont aan dat je in de bouwfase verschillende methoden en technieken hebt ingezet om het ontwerp te realiseren
- Je toont aan dat je in de integratiefase verschillende methoden en technieken hebt ingezet om je website live te zetten
- Je toont aan dat je in de testfase verschillende methoden en technieken hebt ingezet om het ontwerp te testen en verbeteren
- De code staat op Github en heeft een live url

Wij hebben alle bestanden moeten downloaden van Sveltekit en ook heb ik een project moeten aanmaken in Prismic.

[Prismic Sveltekit documentatie](https://prismic.io/docs/svelte-fetch-data)

Ik moest in mijn terminal een locatie kiezen en daar deze code runnen:

<img width="667" alt="image" src="https://github.com/modous/your-tribe-for-life-profile-card/assets/34092733/c4b68764-b174-4288-9b3e-f00961ae8b73">

daarna de setup code runnen:

<img width="660" alt="image" src="https://github.com/modous/your-tribe-for-life-profile-card/assets/34092733/0999692d-5078-4306-998d-dcb2a06153ec">


Ik had het project 10x opnieuw moeten installeren omdat ik elke keer niet de complete files binnen kreeg. Ik heb dit probleem verholpen door in mijn eigen files te gaan en alle projecten te verwijderen. Ook heb ik via een externe terminal de bestanden gedownload.

Toen ik klaar was heb ik ook Rayan en David kunnen helpen met het opstarten van het project.

# Ontwerpen

Hierbij mijn schets van mijn visitekaartje:

<img width="489" alt="image" src="https://github.com/modous/your-tribe-for-life-profile-card/assets/34092733/54144917-6d7e-4ce4-bd91-66619d8a7d05">

Je ziet hier een plaatje van mezelf en daaronder komt een stukje over mijzelf. Daarna nog de opleidingen die ik heb gedaan.
ik wou het simpel houden omdat ik eerst moest leren hoe ik met sveltekit aan het werk moest.

# Bouwen 
Voor het bouwen heb ik de stappen in de handleiding gevolgd en heb ik een project aangemaakt in prismic.

Nadat ik alle files had heb ik mijn slicemachine laten runnen op localhost:9999
Daarna heb ik eerst een page type aangemaakt en daar een slice aangemaakt die image heet.
In deze image slice heb ik al mijn content gezet:

<img width="963" alt="image" src="https://github.com/modous/your-tribe-for-life-profile-card/assets/34092733/786f161a-e9ec-432b-be1a-8d68d73d80bd">

dit heb ik gepublished en ben daarna in mijn code verder gegaan.

in mijn +page.svelte map heb ik deze code neergezet:

```js
<script>
    import { SliceZone } from '@prismicio/svelte';
    import {components} from '$lib/slices'

    export let data

    
</script>


<SliceZone slices={data.slices} {components} />
```

In routes heb ik een +layout.svelte bestand aangemaakt en daar dit in gestopt:

```js
<script>
    import global from '../global.css'
</script>


<slot />
```

Dit zorgt ervoor dat de css die ik in mijn global.css stop overal wordt gebruikt. Alleen heb ik dit voor nu nog niet nodig gehad. Alle slices worden in de <slot /> gestopt.


In de +page.server.js heb ik de type en UID moeten veranderen:

```js
import { createClient } from '$lib/prismicio';

export const prerender = true;

/** @type {import('./$types').PageServerLoad} */
export async function load() {
	const client = createClient();
	const document  = await client.getByUID('home', "mohamed-taissate");
    
	return document.data
}
```

de home is de page type en mijn naam die je daar ziet is de UID die je invoert op de pagina in prismic.



In prismicio.js heb ik de juiste path toegevoegd:

```js
const routes = [
	{
		type: 'home',
		path: '/:uid'
	}
];

```


En hier in mijn image slice index.svelte map heb ik mijn gegevens kunnen ophalen van prismic en heb ik de styling kunnen aanpassen.

Ik wist wat de juiste pathing was naar de juiste gegevens die ik nodig had door heel simpel een console.log in mijn dev omgeving(localhost) te plaatsen. Dit deed ik in mijn script:

```js
<script>
	import { SliceSimulator } from "@slicemachine/adapter-sveltekit/simulator";

	/** @type {import("@prismicio/client").Content.ImageSlice} */
	export let slice;

	console.log(slice)
</script>
```

En dan kon ik het object dus zien in mijn inspect element console op de browser.
Hier een voorbeeld van hoe ik mijn image en mijn naam ophaal uit prismic:

```html
        <article>
		<img src={slice.primary.image.url} alt="">
		<p class="naam">{slice.primary.name[0].text}</p>
	</article>
```

Ook kon ik heel makkelijk mijn styling in de zelfde file aanmaken. Dit vind ik makkelijker werken omdat je dan niet elke keer naar een ander bestand hoeft en ook is de css in die bepaalde slice alleen voor die slice waardoor het niet de styling van andere slices aan kan passen.

Ik heb een paar dingen van vorig jaar meegenomen om mezelf te refreshen. Waaronder custom properties en keyframes. Ook zal ik nog media queries moeten maken om het responsive te krijgen.

Hier mijn custom properties:

```css
--primary: black;
	--secondary: gold;
	--tertiary: white;
```

Hier mijn keyframe:

```css
.opleidingen:hover{
  animation-name: scale;
  animation-duration: 5s;
  animation-iteration-count: 5;
}

@keyframes scale {
0%{
  scale: 1;
}
50%{
  scale: 1.1;
}
100% {
    scale: 1;
  }
}
```



# Integreren

Ik heb mijn website live gezet op Vercel:

<img width="1357" alt="image" src="https://github.com/modous/your-tribe-for-life-profile-card/assets/34092733/0c2201fd-3ff9-48a1-b380-797007b3e335">

https://your-tribe-for-life-profile-card-lac.vercel.app/


# Testen

Ik heb een lighthouse test gedaan op mijn website en daar zijn deze scores uit gekomen:
<img width="626" alt="image" src="https://github.com/modous/your-tribe-for-life-profile-card/assets/34092733/e6e2a0af-b39e-4925-b545-b4be85f66f8d">

Ik heb zelf ook even gekeken en zag dat mijn website niet responsive was. Ik heb namelijk vanuit een computerscherm perspectief mijn website zitten bouwen. Krijn heeft gekeken naar mijn code en zag dat ik ook veel gebruik maakte van vaste units in mijn css. Hij heeft mij toen een link gestuurd:https://polypane.app/blog/responsive-design-ground-rules/

Ik ga deze website doorlezen en mijn projecten vanaf nu vanuit mobile perspectief coderen.

