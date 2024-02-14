<img width="25%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/11ca0062-3af4-4438-bab3-11eb55fca024" alt=""> 

## HTML 
<p>
In the updated HTML, I've made some important changes to make the code easier to understand and manage.</p>

### Better Structure
<p>The new layout uses elements like main, section, and article to organize the content more clearly. This helps developers quickly grasp how the document is structured.</p>

### Less Nesting
<p>I've simplified the nesting in the code, so each card is directly inside a section. This makes the code cleaner and easier to follow, especially in larger projects.</p>

### Clearer Card Representation
<p>Each card now consists of two parts: a front and a back. This simpler setup removes extra container elements, making it easier to see how the cards are structured and styled.</p>


## CSS 

<p>In my CSS, I've made several enhancements to elevate the visual appeal and user experience of our web application. One major improvement is the introduction of imported fonts from Google Fonts, including Radley and Rubik Mono One. These fonts add a touch of elegance and modernity to our typography, enhancing readability and overall aesthetic.</p> 

```CSS
@import url('https://fonts.googleapis.com/css2?family=Radley:ital@0;1&family=Rubik+Mono+One&display=swap');
```

<p>I've also revamped the layout structure using flexbox, which allows for more efficient alignment and spacing of elements. This ensures a consistent and visually appealing design across different screen sizes.</p>

```CSS
body,
html {
  height: 100%;
  margin: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: radial-gradient(#e66465, #9198e5);
}
```

<p>Another notable enhancement is the addition of transition effects to elements like card flipping. This provides a smoother and more engaging user interaction, making the application feel more dynamic and responsive.</p>

```CSS
section article {
  width: 250px;
  height: 400px;
  perspective: 1200px;
  position: relative;
  margin-right: -30px;
  transition: 0.2s;
}
```

## Complete New CSS 

<details>

```CSS
@import url('https://fonts.googleapis.com/css2?family=Radley:ital@0;1&family=Rubik+Mono+One&display=swap');

body,
html {
  height: 100%;
  margin: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: radial-gradient(#e66465, #9198e5);}

section {
  display: flex;
  margin-right: 5em;
  justify-content: center;
  /* margin-right: 6em; */
}

section article {
  width: 250px;
  height: 400px;
  perspective: 1200px;
  position: relative;
  margin-right: -30px;
  transition: 0.2s;
}

section article>figure {
  width: 100%;
  height: 100%;
  position: absolute;
  transform-style: preserve-3d;
  transition: transform 0.6s;
  box-shadow: rgba(0, 0, 0, 0.165) 10px 10px 50px;
  border-radius: 20px;
}

section article .voorkant,
section article .achterkant {
  width: 100%;
  height: 100%;
  position: absolute;
  backface-visibility: hidden;
}

section article .voorkant {
  background-color: #FBF4F4;
  border-radius: 10px;
  transform: rotateY(0deg);
}

section article .achterkant {
  background-color: white;
  transform: rotateY(180deg);
  border-radius: 10px;
}


section article.flipped>figure {
  transform: rotateY(180deg);
}


section article .kaart-inhoud {
  display: flex;
  justify-content: center;
  align-items: center;
}


section article.dimmed {
  filter: brightness(0.9);
  transition: 0.2s;
}

section article:first-of-type {
  transform: rotate(-30deg);
  transition: 0.2s ease;
  top: 100px;
}

section article:nth-of-type(2) {
  transform: rotate(-15deg);
  transition: 0.2s ease;
  bottom: 0px;

}

section article:nth-of-type(3) {
  transform: rotate(-0deg);
  transition: 0.2s ease;
  bottom: 40px;

}

section article:nth-of-type(4) {
  transform: rotate(15deg);
  transition: 0.2s ease;
  bottom: 30px;

}

section article:nth-of-type(5) {
  transform: rotate(30deg);
  transition: 0.2s ease;
  top: 50px;
}


section article.flipped {
  z-index: 2;
  transform: rotate(0deg);
  top: 1.3rem;
}

h2 {
  position: absolute;
  color: rgb(20, 20, 27);
  text-align: left;
  margin-left: 1rem;
  z-index: 1;
  background-color: #FBF4F4;
  padding: 0.15rem;
}


.kaart-1 div:nth-of-type(2) .avatarIcon:first-of-type {
  margin-top: 2.5rem;
  width: 100px;
}

.kaart-1 div:nth-of-type(2) {
  position: absolute;
  width: 195px;
  height: 340px;
  left: 1.5rem;
  margin-top: 2rem;
  background-color: transparent;
  border: solid #B0834D 2px;
  background-color: #FBF4F4;
  top: 0;

}


.kaart-1 img:nth-of-type(2){
  transform: rotate(180deg);
  width: 100px;
}

.kaart-1 .achterkant img {
  width: 5rem;
  margin: 1.5rem 0 0 0;
}

.firstName {
  font-size: 2rem;
  text-transform: uppercase;
  font-family: 'Radley', serif;
  width: 100%;
  background-color: #9F0000;
  padding: 0.5rem 0;
  margin: 1rem 0;
  color: white;
  letter-spacing: 0.5rem;
}

.title {
  font-family: 'Rubik Mono One', monospace;
  font-size: 1.3rem;
  width: 50%;
  line-height: 1.2rem;
  margin: 0 auto;
}

.bioText {
  color: black;
}
```
</details>




## JavaScript 

<p>A significant improvement lies in how I handle card flipping, making it more user-friendly and seamless. Additionally,I streamlined the process of fetching and updating data from external sources, simplifying my codebase and making it easier to maintain. Overall, these enhancements mark a substantial step forward, paving the way for a more polished user experience and smoother development journey ahead.</p>


### new 
```JS
document.querySelectorAll('article').forEach(item => {
    item.addEventListener('click', () => {
      if (item.classList.contains('flip')) {
        item.classList.remove('flip')
      } else {
        document.querySelectorAll('article').forEach(card => {
          card.classList.remove('flip')
        })
        item.classList.add('flip')
      }
    })
  })
```

## Entire JavaScript 

<details>

```JS
const container = document.querySelector('.container')
const titleCard = document.querySelector('.title')
const firstnameElement = document.querySelector('.firstName'); 
const age = document.querySelector('.ageNumber')
const bioTextEl = document.querySelector('.bioText')
const githubJsonUrl = 'https://raw.githubusercontent.com/AliAhmed205/web-app-from-scratch-2324/main/docs/scripts/about.json'
let isKaartFlipped = false

async function haalJSONop() {
    try {
        const reactie = await fetch(githubJsonUrl)
        const data = await reactie.json()
        titleCard.textContent = data['kaart-1'].title
        firstnameElement.textContent = data['kaart-1'].firstname
        age.textContent = data['kaart-1'].age
        bioTextEl.textContent = data['kaart-1'].bio
        const avatarImgs = document.querySelectorAll('.avatarIcon')
        avatarImgs.forEach(img => {
            img.src = data['kaart-1'].avatar
            img.alt = "Pharaoh Avatar"
        })
        console.log(data)
    } catch (error) {
        console.error('Er is een fout opgetreden bij het ophalen en verwerken van de JSON:', error)
    }
}


haalJSONop()

container.addEventListener('click', function(event) {
    const clickedCard = event.target.closest('article')
    const flippedCard = document.querySelector('.container article.flipped')
    
    if (flippedCard && clickedCard !== flippedCard) {
        flippedCard.classList.remove('flipped')
        isKaartFlipped = false
    }

    if (clickedCard && !clickedCard.classList.contains('flipped')) {
        clickedCard.classList.toggle('flipped')
        isKaartFlipped = true
    }
})

document.addEventListener('click', function(event) {
    if (isKaartFlipped) {
        const clickedElement = event.target
        const clickedCard = clickedElement.closest('.container article')

        if (!clickedCard || !clickedElement.closest('.container')) {
            const flippedCard = document.querySelector('.container article.flipped')
            flippedCard.classList.remove('flipped')
            isKaartFlipped = false
        }
    }
})
```
</details>