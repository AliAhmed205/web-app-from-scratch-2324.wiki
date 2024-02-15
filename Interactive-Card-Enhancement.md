# <img width="35%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/8fd64154-5961-4567-8b81-e7aaca7b4b70" alt="">


## HTML 
<p>In the newer version of the HTML, several changes have been made compared to the old version, primarily focusing on the structure and content of the article elements within the main section. Firstly, the major structural change lies in the reorganization of the HTML elements within the article elements. In the old version, each article element contained three nested div elements representing different sections of the card (voorkant/front, achterkant/back). In contrast, the newer version separates the content more explicitly, with each <article> containing a figure element encompassing two div elements representing the front and back of the card.</p>

<p>Secondly, the content within the article elements has been adjusted. In the old version, the content consisted mainly of placeholder text for the front and back of each card, whereas in the new version, specific classes like ageNumber, firstName, title, and bioText have been added, suggesting a more structured approach to the content. Additionally, in the newer version, the h2 element with the class ageNumber has been moved to the front section of the first card, indicating a change in emphasis or importance.</p>

<p>Furthermore, the new version introduces an additional img element with the class avatarIcon within the content section of each card, suggesting the inclusion of avatar images for each card, which was not present in the old version. This addition enhances the visual representation of each card and potentially improves user engagement and comprehension.</p>

<img width="50%" alt="Scherm­afbeelding 2024-02-14 om 23 35 31" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/1bd24bfd-aa86-4715-b47c-c2ab31e2cf7f">


<details>

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Deck of Devs | Ali Ahmed</title>
    <link rel="stylesheet" href="./styles/index.css">
</head>
<body>
    <header>
    </header>
    <main>

        <section class="container">


         <!-- Eerste Kaart -->

            <article class="kaart kaart-1">
                <figure>
                    <div class="voorkant">
                    </div>
                    <div>
                        <img class="avatarIcon" src="" alt="Pharaoh Avatar">
                        <p class="firstName"></p>
                        <img class="avatarIcon" src="" alt="Pharaoh Avatar">
                    </div>
                    <h2 class="ageNumber"></h2>
                    <div class="achterkant">
                        <img class="avatarIcon" src="" alt="Pharaoh Avatar">
                        <h1 class="title"></h1>
                        <p class="bioText"></p>
                    </div>
                </figure>
            </article>


         <!-- Tweede Kaart -->

            <article class="kaart kaart-2">
                <figure>
                    <div class="voorkant">
                        <p>Voorkant van de kaart 2</p>
                    </div>
                    <div class="achterkant">
                        <p>Achterkant van de kaart 2</p>
                    </div>
                </figure>
            </article>
            <article class="kaart kaart-3">
                <figure>
                    <div class="voorkant">
                        <p>Voorkant van de kaart 3</p>
                    </div>
                    <div class="achterkant">
                        <p>Achterkant van de kaart 3</p>
                    </div>
                </figure>
            </article>
            <article class="kaart kaart-4">
                <figure>
                    <div class="voorkant">
                        <p>Voorkant van de kaart 4</p>
                    </div>
                    <div class="achterkant">
                        <p>Achterkant van de kaart 4</p>
                    </div>
                </figure>
            </article>
            <article class="kaart kaart-5">
                <figure>
                    <div class="voorkant">
                        <p>Voorkant van de kaart 5</p>
                    </div>
                    <div class="achterkant">
                        <p>Achterkant van de kaart 5</p>
                    </div>
                </figure>
            </article>
        </section>
    </main>
    <footer>
    </footer>
    <script src="./scripts/index.js"></script>
</body>
</html>
```
</details>


# CSS 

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

In the updated CSS files, I've made significant changes to enhance the visual appeal and overall aesthetics of the webpage. One notable improvement is the introduction of a new font family imported from Google Fonts, including 'Radley' and 'Rubik Mono One', which give a fresh and modern look to the text elements throughout the page. This alteration significantly enhances the typography and contributes to a more visually appealing design overall.

Another noticeable change is the adjustment of the color scheme. I've implemented a radial gradient background (`radial-gradient(#e66465, #9198e5)`) for the body and HTML elements, replacing the solid color background from the previous version. This dynamic background adds depth and visual interest to the webpage. Additionally, I've updated specific color values for the front and back sections of the cards (`#FBF4F4` and `white`), creating a cleaner and more cohesive visual presentation.

Furthermore, I've made styling enhancements to individual elements within the `<article>` elements. For instance, I've adjusted the border color (`#B0834D`) for the div wrapping the avatar icon in the first card to align it with the overall color scheme. Additionally, modifications to the `width`, `height`, and `margin` properties of certain elements contribute to improved layout and alignment, enhancing the overall visual balance of the cards.

I've also refined the positioning and styling of text elements. By introducing a background color (`#FBF4F4`) and padding for the `h2` element, I've improved its visibility and readability. Furthermore, adjustments to the `firstName` class, such as text size, background color, and letter spacing, enhance the prominence of names on the cards, making them stand out more effectively.

Overall, these changes aim to create a more polished and professional appearance for the webpage. By enhancing fonts, colors, layout, and text styling, I've improved the visual appeal, readability, and cohesiveness of the page. These modifications contribute to a more engaging user experience and elevate the overall impression of the webpage. 

## Javascript 

<details>

```JS
const container = document.querySelector('.container')
const titleCard = document.querySelector('.title')
const firstnameElement = document.querySelector('.firstName'); 
const age = document.querySelector('.ageNumber')
const githubJsonUrl = 'https://raw.githubusercontent.com/AliAhmed205/web-app-from-scratch-2324/main/docs/scripts/about.json'
let isKaartFlipped = false

async function haalJSONop() {
    try {
        const reactie = await fetch(githubJsonUrl)
        const data = await reactie.json()
        titleCard.textContent = data['kaart-1'].title
        firstnameElement.textContent = data['kaart-1'].firstname
        age.textContent = data['kaart-1'].age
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

container.addEventListener('mouseover', function(event) {
    if (!isKaartFlipped) {
        const kaart = event.target.closest('article')
        const kaarten = document.querySelectorAll('.container article')

        if (kaart) {
            kaart.classList.add('hovered')
            kaarten.forEach(function(item) {
                if (item !== kaart) {
                    item.classList.add('dimmed')
                }
            })
        }
    }
})

container.addEventListener('mouseout', function(event) {
    if (!isKaartFlipped) {
        const kaart = event.target.closest('article')
        const kaarten = document.querySelectorAll('.container article')
        if (kaart) {
            kaart.classList.remove('hovered')
            kaarten.forEach(function(item) {
                item.classList.remove('dimmed')
            })
        }
    }
})

```

</details>

The JavaScript (JS) code undergoes significant improvements aimed at enhancing functionality, readability, and maintainability.

### Fetching and Displaying JSON Data

```js
sync function haalJSONop() {
    try {
        const reactie = await fetch(githubJsonUrl)
        const data = await reactie.json()
        titleCard.textContent = data['kaart-1'].title
        firstnameElement.textContent = data['kaart-1'].firstname
        age.textContent = data['kaart-1'].age
        bioTextEl.textContent = data['kaart-1'].bio[1]
        const avatarImgs = document.querySelectorAll('.avatarIcon')
        avatarImgs.forEach((img, index) => {
            img.id = index
            img.src = data['kaart-1'].avatar
            img.alt = "Pharaoh Avatar"
        })
        console.log(data)
    } catch (error) {
        console.error('Er is een fout opgetreden bij het ophalen en verwerken van de JSON:', error)
    }
}
```

In both the old and new versions of the script, there's an asynchronous function `haalJSONop()` responsible for fetching JSON data from a specified URL and populating the webpage with the retrieved information. The code utilizes the `fetch()` API to make a GET request to the provided `githubJsonUrl`. Upon receiving a response, the data is parsed using `json()` method, and then specific elements on the webpage are updated with the retrieved information.

In the old version, elements like `fullNameElement`, `firstnameElement`, and `age` are targeted for populating with the corresponding data fields from the JSON response. In contrast, in the new version, `titleCard`, `firstnameElement`, and `age` are used. This renaming suggests a more coherent naming convention, potentially making the code easier to understand and maintain.

### Card Interaction

Both versions of the script handle card interaction functionalities such as flipping cards on click, removing flip when clicking outside the container, and adding hover effects to cards. The `container` element is selected, and event listeners are attached to it to capture user interactions.

The new version introduces a boolean variable `isKaartFlipped`, which tracks whether a card is currently flipped. This variable enhances code readability and simplifies logic when handling card flip actions.

```js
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
```

### Improved Event Handling

The new version refines event handling by utilizing event delegation more effectively. Event listeners are attached to the `container` element rather than individual card elements, allowing for better performance, especially in scenarios with a large number of cards.

<b>Additionally, the new version enhances readability by utilizing `event.target.closest()` to find the closest ancestor matching a specified selector. This approach ensures that the correct card element is targeted regardless of where within the card the user clicks.</b>

## Some online recourses 

<p>I decided to watch this video, to get a better understanding of how a flipping card system would function in HTML/CSS. I did not plan on taking over his code per say, but it was rather for insights and reflection.</p>

https://www.youtube.com/watch?v=NCLdf661ILE&t=568s&ab_channel=CodingWithRuss
