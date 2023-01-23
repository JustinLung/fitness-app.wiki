Na de ontwerpfase, ben ik verder gegaan naar de bouwfase. Tijdens dit project ben ik bezig geweest met Nextjs, Hygraph en Chakra-UI. Dit project is eigenlijk ook een voorbereiding geweest voor mijn stage. Tijdens mijn stage ga ik met behulp van Nextjs en Chakra-UI aan de slag. Ook heb ik met behulp van Framer Motion een aantal animaties toegepast.

## Next.JS
Next.js is een framework gebouwd op React. Hierbij worden SSR en SSG in dit framework toegepast. 
<img src="https://user-images.githubusercontent.com/34651215/211908272-0844e8bc-a933-4916-badc-9f136f703382.png" alt="Nextjs Logo" width="300">
 
## Hygraph
Verder heb ik het headless CMS Hygraph gebruikt. Hierbij worden er maaltijden en workouts gerendered in mijn applicatie. Hygraph is een headless CMS waarbij de data wordt opgehaald met behulp van GraphQL. Hierdoor kan ik een aantal queries schrijven die ik specifiek nodig heb.

### Hygraph Workout Schema
![image](https://user-images.githubusercontent.com/34651215/211908775-59bc9569-a386-4046-bd30-56e95cc4af93.png)

### GraphQL Query
Met behulp van de query heb ik de workout data kunnen ophalen vanuit het CMS.

```js
export const workoutsQuery = `query Workouts {
      workouts(first: 3) {
        id
        workoutTitle
        workoutTime
        workoutImage {
          url
        }
      workoutDescription
    }}`;
```

### Conditional Rendering
Zelf heb ik ook gebruik gemaakt van conditional rendering. Stel je voor dat er geen workouts (of maaltijden) in het CMS staan. Hoe weet de gebruiker dat er niks te zien is? Hieronder zie je een voorbeeld hoe ik dat heb gedaan.

```js
export default function Home({ workouts, meals }: any) {
<CardSlider cardSectionHeading="Featured Workouts" cardSectionLink="/workouts">
        {workouts.length === 0 ? (
          <Text>No workouts yet</Text>
        ) : workouts.map((workout: any) => {
          return (
            <FitCard
              key={workout.id}
              cardLink={`/workout/${workout.id}`}
              cardName={workout.workoutTitle}
              cardDescription={workout.workoutDescription}
              cardImage={workout.workoutImage.url}
              cardTime={workout.workoutTime}
            />
          )
        })}
      </CardSlider>
}
```

## Chakra-UI
ChakraUI is een UI component library waar je snel en makkelijk UI's kan maken. Aangezien React niet heel erg handig is om met CSS te gaan schrijven, zijn libraries zoals Chakra erg handig om snel en makkelijk UI's te maken.

### A11Y
Aangezien ik Chakra UI gebruik, is de a11y van de website redelijk goed, omdat je de components een eigen HTML-element kan meegeven.

## Typescript
Ook heb ik gebruik gemaakt van Typescript. Typescript is een programmeertaal die gemaakt is door Microsoft. Met behulp van Typescript, kan ik props types en interfaces meegeven, zodat de developer die mijn code leest weet wat voor een type de props zijn. Ook is Typescript erg handig om errors te voorkomen, zodat het developen van mijn project sneller gaat.

<img src="https://user-images.githubusercontent.com/34651215/211910097-8ee0a045-7b49-4205-ba93-706a1f4eed2f.png" alt="typescript logo" width="300">

## Progressive Web App
Naast het gebruik maken van de bovenstaande technologieën, heb ik van mijn site een PWA ervan gemaakt. Hierbij kan mijn site als applicatie worden gedownload en deze gebruikt worden op mijn device. Hetzelfde geld voor op mobiele devices. 

Als eerst was ik begonnen om in mijn Next.js project een manifest.json te ontwikkelen. Hierdoor kon ik bepaalde meta-data beschrijven, zoals het icoon van de app, thema-kleur, naam van de applicatie etc. 

```js
{
    "theme_color": "#000000",
    "background_color": "#ffffff",
    "display": "standalone",
    "scope": "/",
    "start_url": "/",
    "name": "Fitcheck",
    "short_name": "Fitcheck",
    "description": "Next generation fitness & food app",
    "icons": [
        {
            "src": "/icon-192x192.png",
            "sizes": "192x192",
            "type": "image/png"
        },
        {
            "src": "/icon-256x256.png",
            "sizes": "256x256",
            "type": "image/png"
        },
        {
            "src": "/icon-384x384.png",
            "sizes": "384x384",
            "type": "image/png"
        },
        {
            "src": "/icon-512x512.png",
            "sizes": "512x512",
            "type": "image/png"
        }
    ]
}
```

Nadat ik de manifest.json heb geplaatst in de public folder, ging ik via de ```_document.tsx``` in de head de manifest.json file aanroepen.

```html
        <link rel="manifest" href="/manifest.json" />
        <link rel="apple-touch-icon" href="/icon.png" />
        <meta name="theme-color" content="#fff" />
```

Na deze stap, kon ik in mijn next.config.js file de next-pwa package toepassen en een aantal configuraties aanzetten. 

## Mijn mening

### Developer Experience
Zelf vond ik het gebruik maken van NextJS, Chakra en Hygraph een leuke uitdaging geweest en dingen zoals conditional rendering vond ik erg leuk om te gebruiken.

Na de bouwfase, ben ik verder gegaan naar de testfase.


