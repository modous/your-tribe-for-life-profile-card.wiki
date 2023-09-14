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

![profilecardschets](https://github.com/modous/your-tribe-for-life-profile-card/assets/34092733/ca5b8ad9-c46a-4740-8d74-0adc17449618)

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






# Integreren


# Testen