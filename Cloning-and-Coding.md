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
!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Deck of Devs | Ali Ahmed</title>
    <link rel="stylesheet" href="./styles/index.css">
</head>
<body>
    <section class="container">
        <article class="kaart kaart-1">
            <figure>
                <figcaption class="voorkant">
                 <p></p>
                </figcaption>
                <figcaption class="achterkant">
                    <h1 id="mijnNaam"></h1> 
                </figcaption>
            </figure>
        </article>
        <article class="kaart kaart-2">
            <figure>
                <figcaption class="voorkant">
                    <p>Voorkant van de kaart 2</p> 
                </figcaption>
                <figcaption class="achterkant">
                    <p>Achterkant van de kaart 2</p> 
                </figcaption>
            </figure>
        </article>
        <article class="kaart kaart-3">
            <figure>
                <figcaption class="voorkant">
                    <p>Voorkant van de kaart 3</p> 
                </figcaption>
                <figcaption class="achterkant">
                    <p>Achterkant van de kaart 3</p> 
                </figcaption>
            </figure>
        </article>
        <article class="kaart kaart-4">
            <figure>
                <figcaption class="voorkant">
                    <p>Voorkant van de kaart 4</p> 
                </figcaption>
                <figcaption class="achterkant">
                    <p>Achterkant van de kaart 4</p> 
                </figcaption>
            </figure>
        </article>
        <article class="kaart kaart-4">
            <figure>
                <figcaption class="voorkant">
                    <p>Voorkant van de kaart 5</p> 
                </figcaption>
                <figcaption class="achterkant">
                    <p>Achterkant van de kaart 5</p> 
                </figcaption>
            </figure>
        </article>
    </section>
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
}

.container {
  display: flex;
  margin-right: 5em;
  justify-content: center;
  /* margin-right: 6em; */
}
.container article {
  width: 250px;
  height: 400px;
  perspective: 1000px;
  position: relative;
  margin-right: -30px;
  transition: 0.2s;
}
.container article>figure {
  width: 100%;
  height: 100%;
  position: absolute;
  transform-style: preserve-3d;
  transition: transform 0.6s;
  box-shadow: rgba(0, 0, 0, 0.165) 10px 10px 50px;
  border-radius: 20px;
}
.container article .voorkant,
.container article .achterkant {
  width: 100%;
  height: 100%;
  position: absolute;
  backface-visibility: hidden;
}
.container article .voorkant {
  background-color: #ccc;
  border-radius: 10px;
  transform: rotateY(0deg);
}
.container article .achterkant {
  background-color: #f00;
  transform: rotateY(180deg);
  border-radius: 10px;
}


.container article.flipped>figure {
  transform: rotateY(180deg);
}
.container article.flipped:hover>figure {
  transform: rotateY(170deg);
}
.container article .kaart-inhoud {
  display: flex;
  justify-content: center;
  align-items: center;
}


.container article.dimmed {
  filter: brightness(0.9);
  transition: 0.2s;
}
.container article:first-of-type {
  transform: rotate(-30deg);
  transition: 0.2s ease;
  top: 100px;
  /* position: absolute;
  z-index: 1; */
}

.container article:nth-of-type(2) {
  transform: rotate(-15deg);
  transition: 0.2s ease;
  bottom: 0px;
}
.container article:nth-of-type(3) {
  transform: rotate(-0deg);
  transition: 0.2s ease;
  bottom: 40px;
}
.container article:nth-of-type(4) {
  transform: rotate(15deg);
  transition: 0.2s ease;
  bottom: 30px;
}
.container article:nth-of-type(5) {
  transform: rotate(30deg);
  transition: 0.2s ease;
  top: 50px;
}
.container article:first-of-type:hover {
  top: 50px;
  transition: 0.2s ease;
}
.container article:nth-of-type(2):hover {
  bottom: 50px;
  transition: 0.2s ease;
}
.container article:nth-of-type(3):hover {
  bottom: 80px;
  transition: 0.2s ease;
}
.container article:nth-of-type(4):hover {
  bottom: 90px;
  transition: 0.2s ease;
}
.container article:nth-of-type(5):hover {
  transition: 0.2s ease;
  top: 0px;
}

.container article.flipped {
  z-index: 2;
  width: 350px; /* bijgewerkte breedte */
  height: 600px; /* bijgewerkte hoogte */
  transform: rotate(0deg);
}
```

</details>

<p>
It begins by styling the body and HTML elements to occupy the entire viewport with a radial gradient background, centered content, and flexbox alignment. The section containing the cards is configured to flexibly display its children while maintaining appropriate spacing. Each article representing a card is styled with fixed dimensions, perspective effects, and smooth transitions to enable realistic animations. Front and back sides of the cards are positioned absolutely and styled for a 3D flipping effect, ensuring a dynamic user experience. Specific card styles, including rotation angles and positioning, are applied to create a visually appealing arrangement. Additionally, text elements within the cards are styled for readability and aesthetic consistency, incorporating various font families, sizes, colors, and alignments. Overall, the stylesheet emphasizes creating an attractive and interactive layout with detailed attention to individual card elements.</p>

## 🃏 Javascript 🃏
<p><b>You can press the dropdown icon for the full code</b></p>

<details> 

```Javascript
const container = document.querySelector('.container');
const naamElement = document.getElementById('mijnNaam');
const githubJsonUrl = 'https://raw.githubusercontent.com/AliAhmed205/web-app-from-scratch-2324/main/docs/scripts/about.json';
let isKaartFlipped = false;

async function haalJSONop() {
    try {
        const reactie = await fetch(githubJsonUrl);
        const data = await reactie.json();
        naamElement.textContent = data['kaart-1'].name;
    } catch (error) {
        console.error('Er is een fout opgetreden bij het ophalen en verwerken van de JSON:', error);
    }
}

haalJSONop();

container.addEventListener('click', function(event) {
    const clickedCard = event.target.closest('article');
    const flippedCard = document.querySelector('.container article.flipped');

    if (flippedCard && clickedCard !== flippedCard) {
        flippedCard.classList.remove('flipped');
        isKaartFlipped = false;
    }

    if (clickedCard && !clickedCard.classList.contains('flipped')) {
        clickedCard.classList.toggle('flipped');
        isKaartFlipped = true;
    }
});

document.addEventListener('click', function(event) {
    if (isKaartFlipped) {
        const clickedElement = event.target;
        const clickedCard = clickedElement.closest('.container article');

        if (!clickedCard || !clickedElement.closest('.container')) {
            const flippedCard = document.querySelector('.container article.flipped');
            flippedCard.classList.remove('flipped');
            isKaartFlipped = false;
        }
    }
});

// container.addEventListener('mouseover', function(event) {
//     if (!isKaartFlipped) {
//         const kaart = event.target.closest('article');
//         const kaarten = document.querySelectorAll('.container article');

//         if (kaart) {
//             kaart.classList.add('hovered');
//             kaarten.forEach(function(item) {
//                 if (item !== kaart) {
//                     item.classList.add('dimmed');
//                 }
//             });
//         }
//     }
// });

container.addEventListener('mouseout', function(event) {
    if (!isKaartFlipped) {
        const kaart = event.target.closest('article');
        const kaarten = document.querySelectorAll('.container article');
        if (kaart) {
            kaart.classList.remove('hovered');
            kaarten.forEach(function(item) {
                item.classList.remove('dimmed');
            });
        }
    }
});
```
</details> 

<p>In my JavaScript code, I've defined a container element and fetched some JSON data from a specified URL using an asynchronous function. I've set up event listeners to handle clicks and mouse movements on certain elements within the container. When a click event occurs, I toggle the 'flipped' class on the clicked card element, ensuring only one card is flipped at a time. Additionally, I've implemented functionality to flip cards back when clicking outside the container. For mouseover and mouseout events, I add or remove classes to dim or highlight other cards within the container, respectively. Overall, my code enables interactive card flipping and styling based on user actions within the specified container.</p>

## 🃏 The Pros and Cons 🃏 
<p>While the HTML structure sets a good foundation for showing content with cards, it has some downsides. These include possible complexity, issues with accessibility, performance challenges, browser compatibility limits, responsiveness problems, and difficulties with maintenance. It's important to handle these issues well to make sure users have a smooth experience and to make managing the project easier.

The JavaScript code has a few issues that could make it harder to work with and affect how well it performs. Firstly, it uses global variables, which might cause problems if the code gets more complex. Another concern is how it handles clicks on elements, which might slow down the webpage if there are lots of them. Plus, it doesn't do a great job of managing how it interacts with the webpage's content, which could also make things slower. Additionally, the way it accesses specific data might make it tricky to change things later on. It also lacks helpful comments or explanations, which would make it easier for others to understand and edit the code. Lastly, it doesn't do a good job of keeping track of errors that might happen, making it harder to fix problems that users might encounter. Fixing these issues would make the code easier to use, understand, and maintain.

The CSS effectively styles the webpage and adds visual appeal, it also presents certain challenges. These may include complexities in managing the styling. Giving both the HTML and Body a background-color was quite a rookie mistake considering that it creates a border between the backgrounds. Addressing these challenges is essential to ensure a cohesive and accessible design while optimizing performance and compatibility across different platforms.</p>

### After examining my code during a session with one of my teachers, one of them offered the following feedback:

<pre><code>"So far so good, but you should work on your CSS and JS. It's kinda all over the place. As for JS, try using separate functions.</code></pre>

## 🃏 Updating my codes 🃏

### Taking my teacher's feedback in consideration, I decided to bring changes to my three files. If you're curious what the changes exactly were, you can review a comparison below.





