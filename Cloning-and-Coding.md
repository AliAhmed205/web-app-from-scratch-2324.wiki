# <img width="40%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/b13b58cd-8442-435f-adb3-ea964efe1c15" alt="Day 2">


<p>As the new day began, I transitioned from finalizing my Figma prototype to diving into Visual Studio Code for the next phase of development. Choosing for this code editor was a natural choice, given my recent familiarity with its features and functionalities. Its extensive array of helpful add-ons further streamlines the coding process, offering convenience and efficiency.

For this project, I committed to utilizing vanilla HTML, CSS, and JavaScript, adhering closely to the project requirements. The rubric outlines a clear set of expectations for students, including but not limited to:</p>


## 🃏 Terms and Conditions 🃏
### Your Personal App
* Implemented with clean vanilla HTML, CSS, and JavaScript,
* Contains diverse content,
* Includes at least one intricately detailed micro-interaction (with JS),
* Includes at least one data connection (API call),
* Contains the correct data for integration with the team app,
* Is accessible,
* Features professional design and styling,
* Is fully responsive,
* Is documented.

### 🃏 The Team App 🃏
* Implemented with clean vanilla HTML, CSS, and JavaScript,
* Includes content via a data connection with the personal app,
* Includes at least one intricately detailed micro-interaction (with JS),
* Contains the correct data for integration with the WAFS app,
* Is accessible,
* Features professional design and styling,
* Is fully responsive,
* Is documented.

### 🃏 Delivery 🃏
* Your website with a process report is timely uploaded on GitHub (and in a zip file on DLO) and is visible there without any technical issues.
* Links to required files (assets) are functional.
* The website functions on both desktop/laptop and mobile phone.
* Your code is clean and readable. Properly indented, commented, etc.

### 🃏 Process 🃏
* You have discussed your progress and documented your process in your report.
* Your process report includes reports from accessibility tests.
* You demonstrate accessibility during the final conversation.
* You mention used sources in your process report.

### 🃏 Understanding 🃏
* You can explain your code and choices in the final conversation.

<br>
<img width="80%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/d2695360-c75c-47be-b38c-ff98a9dae74f" alt="">

<p>After reviewing the requirements, I navigated to the main repository. Finding all the documents in order, I simply forked it to create my own new repository. Next, I set up a new directory on my local computer where I would clone the HTTPS repository, linking it to my Visual Studio Code for further development.</p> 

<pre><code>git clone https://github.com/cmda-minor-web/web-app-from-scratch-2324.git</code></pre>

<p>
Completing these steps transferred the folders from the main repository to my documents. With this setup, I can now edit and push every code change to GitHub, providing updates accompanied by descriptive messages to establish a visual timeline of my daily progress. While it's likely that these changes are recorded in my changelog file, unfortunately, this wasn't the case for some reason. Nevertheless, my commits serve as an effective log of my progress.</p>
<img width="330" alt="file-structure" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/2248904e-cb42-4d40-8973-3b31d92679b7">

## 🃏 First HTML version 🃏
<p><b>You can press the dropdown icon for the full code</b></p>
<details>

```HTML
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

<p>My first HTML structure outlines a webpage layout aimed at presenting information about individuals through a series of cards. Standard metadata such as character encoding and viewport settings are specified. Additionally, references to external resources like CSS stylesheets and JavaScript files are included.Within the `body` section, the main content of the webpage is organized. This includes a header, main content area, and footer. The header typically contains navigation or branding elements.

The main content area, enclosed within the `<main>` element, features a `<section>` with the class "container" to organize the individual cards. Each card is represented by an `<article>` element, containing both a front and back side within a `<figure>`.
The front side of the card, labeled `<div class="voorkant">`,  displays an image and my name. The back side, labeled `<div class="achterkant">`, contains additional details about the me. Elements such as `<img>` and `<p>` are used to display images and text, respectively, providing information such as name, age, and bio.The `<footer>` section at the bottom of the webpage typically contains copyright information or additional links.

 Additionally, a `<script>` element at the end of the `<body>` references an external JavaScript file, which likely adds interactivity to the webpage, such as enabling card flipping or other dynamic behaviors.</p>

## 🃏 CSS 🃏
<p><b>You can press the dropdown icon for the full code</b></p>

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

<p>
It begins by styling the body and HTML elements to occupy the entire viewport with a radial gradient background, centered content, and flexbox alignment. The section containing the cards is configured to flexibly display its children while maintaining appropriate spacing. Each article representing a card is styled with fixed dimensions, perspective effects, and smooth transitions to enable realistic animations. Front and back sides of the cards are positioned absolutely and styled for a 3D flipping effect, ensuring a dynamic user experience. Specific card styles, including rotation angles and positioning, are applied to create a visually appealing arrangement. Additionally, text elements within the cards are styled for readability and aesthetic consistency, incorporating various font families, sizes, colors, and alignments. Overall, the stylesheet emphasizes creating an attractive and interactive layout with detailed attention to individual card elements.</p>

## 🃏 Javascript 🃏
<p><b>You can press the dropdown icon for the full code</b></p>

<details> 

```Javascript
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

<p>An asynchronous function, haalJSONop(), fetches JSON data from a specified URL and populates the selected elements with relevant information retrieved from the JSON object.

Event listeners are utilized to detect user interactions. The container listens for clicks, enabling the flipping of individual cards when clicked. When a card is flipped, its state is tracked using a boolean variable (isKaartFlipped). If another card is clicked while one is already flipped, the previously flipped card is reverted to its original state.

A global click event listener is implemented to detect clicks outside of the container area while a card is flipped. This functionality ensures that clicking elsewhere on the page closes the flipped card, maintaining a consistent user experience.</p>

## 🃏 The Pros and Cons 🃏 
<p>While the HTML structure sets a good foundation for showing content with cards, it has some downsides. These include possible complexity, issues with accessibility, performance challenges, browser compatibility limits, responsiveness problems, and difficulties with maintenance. It's important to handle these issues well to make sure users have a smooth experience and to make managing the project easier.

The JavaScript code has a few issues that could make it harder to work with and affect how well it performs. Firstly, it uses global variables, which might cause problems if the code gets more complex. Another concern is how it handles clicks on elements, which might slow down the webpage if there are lots of them. Plus, it doesn't do a great job of managing how it interacts with the webpage's content, which could also make things slower. Additionally, the way it accesses specific data might make it tricky to change things later on. It also lacks helpful comments or explanations, which would make it easier for others to understand and edit the code. Lastly, it doesn't do a good job of keeping track of errors that might happen, making it harder to fix problems that users might encounter. Fixing these issues would make the code easier to use, understand, and maintain.

The CSS effectively styles the webpage and adds visual appeal, it also presents certain challenges. These may include complexities in managing the styling. Giving both the HTML and Body a background-color was quite a rookie mistake considering that it creates a border between the backgrounds. Addressing these challenges is essential to ensure a cohesive and accessible design while optimizing performance and compatibility across different platforms.</p>

### After reviewing my code at one my teacher's, one of them said the following:

<pre><code>"So far so good, but I should work on my CSS and order it. It's kinda all over the place. As for JS, try using separate functions.</code></pre>

## 🃏 Updating my codes 🃏

### Taking my teacher's feedback in consideration, I decided to bring changes to my three files. If you're curious what the changes exactly were, you can review a comparison below.


<img src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/4b0a0bf2-8387-443f-96dd-a4ec926479bb" alt="">




