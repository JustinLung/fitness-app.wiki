Na de ontwerpfase, ben ik verder gegaan naar de bouwfase. Tijdens dit project ben ik bezig geweest met Nextjs, Hygraph en Chakra-UI. Dit project is eigenlijk ook een voorbereiding geweest voor mijn stage. Tijdens mijn stage ga ik met behulp van Nextjs en Chakra-UI aan de slag. Ook heb ik met behulp van Framer Motion een aantal animaties toegepast.

## Next.JS
Next.js is een framework gebouwd op React. Hierbij worden SSR en SSG in dit framework toegepast. 
![1200px-Nextjs-logo svg](https://user-images.githubusercontent.com/34651215/211908272-0844e8bc-a933-4916-badc-9f136f703382.png)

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
Na de bouwfase, ben ik verder gegaan naar de testfase.


