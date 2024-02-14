# <img width="40%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/b13b58cd-8442-435f-adb3-ea964efe1c15" alt="Day 2">


<p>As the new day started, I moved from finishing up my design in Figma to getting into Visual Studio Code for the next part of the development process. I picked this code editor because I've been using it a lot lately and I'm comfortable with its features. Plus, it has a lot of handy add-ons that make coding easier and faster.

For this project, I decided to stick to basic HTML, CSS, and JavaScript, following the project requirements closely. The guidelines lay out what's expected from students, including things like:</p>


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

<p>After going through the requirements, I went to the main repository. Everything seemed to be in order, so I just forked it to make my own new repository. Then, I created a new folder on my computer where I would clone the HTTPS repository, connecting it to Visual Studio Code for more work.</p> 

<pre><code>git clone https://github.com/cmda-minor-web/web-app-from-scratch-2324.git</code></pre>

<p>
Following these steps moved the folders from the main repository to my documents. Now, I can edit and push any code changes to GitHub, updating with clear messages to create a timeline of my daily progress. Although these changes should ideally be recorded in my changelog file, for some reason, this wasn't happening. However, my commits still serve as a good log of my progress.</p>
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

<p>The initial HTML structure I created outlines a webpage layout designed to showcase information about individuals using a series of cards. It includes standard metadata like character encoding and viewport settings. Moreover, it includes references to external resources such as CSS stylesheets and JavaScript files.

In the <body> section, the main content of the webpage is structured. This consists of a header, main content area, and footer. The header usually contains navigation links or branding elements.

The main content area, wrapped within the <main> element, contains a <section> with the class "container" to organize the individual cards. Each card is represented by an <article> element, containing both a front and back side within a <figure>. The front side of the card, labeled <div class="voorkant">, displays an image and my name. The back side, labeled <div class="achterkant">, contains additional details about me. Elements like <img> and <p> are used to display images and text, providing information like name, age, and bio.

The <footer> section at the bottom typically includes copyright information or additional links.

Additionally, a <script> element at the end of the <body> references an external JavaScript file, likely adding interactivity to the webpage, such as enabling card flipping or other dynamic behaviors.</p>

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

The stylesheet starts by setting the body and HTML elements to fill the entire viewport with a radial gradient background, centered content, and using flexbox for alignment. The section containing the cards is set up to flexibly display its children while maintaining proper spacing. 

Each card, represented by an article element, is styled with fixed dimensions, perspective effects, and smooth transitions to enable realistic animations. The front and back sides of the cards are positioned absolutely and styled to create a 3D flipping effect, ensuring an engaging user experience. Specific styles for the cards, like rotation angles and positioning, are applied to create an appealing arrangement.

Text elements within the cards are styled to be readable and aesthetically consistent, using various font families, sizes, colors, and alignments. Overall, the stylesheet focuses on creating an attractive and interactive layout, paying close attention to the details of each card element.</p>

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

<p>In my JavaScript code, I've created a container element and used an asynchronous function to fetch JSON data from a specific URL. I've also set up event listeners to handle clicks and mouse movements on certain elements within the container.When a user clicks on a card, I toggle the 'flipped' class on that card element, ensuring that only one card is flipped at a time. Additionally, I've implemented functionality to flip cards back when clicking outside the container. For mouseover and mouseout events, I add or remove classes to dim or highlight other cards within the container, respectively. Overall, my code enables interactive card flipping and styling based on user actions within the specified container.</p>

## 🃏 The Pros and Cons 🃏 
<p>The HTML structure is good for showing content with cards, but it has some problems. These include being too complex, not working well for people with disabilities, causing the webpage to run slowly, not working well on all web browsers, not adjusting well to different screen sizes, and being hard to maintain. It's important to fix these issues to make sure people can use the webpage easily and to make it easier to manage the project.

The JavaScript code also has some problems that could make it hard to use and slow down the webpage. First, it uses global variables, which can cause issues as the code gets more complicated. Also, the way it handles clicks on elements could make the webpage slow, especially if there are lots of elements. Plus, it doesn't manage how it interacts with the webpage's content very well, which could also make it slow. It might also be hard to change things later because of how it accesses specific data. Additionally, it doesn't have helpful comments or explanations, which would make it easier for other people to understand and change the code. Lastly, it doesn't track errors very well, which could make it hard to fix problems that users might have. Fixing these problems would make the code easier to use and understand.

The CSS does a good job of styling the webpage and making it look nice, but it has its own challenges. These might include being hard to manage and causing issues, like setting background colors for both the HTML and Body elements, which could create a visible line between backgrounds. It's important to address these challenges to make sure the webpage looks good and works well for everyone.</p>

### After examining my code during a session with one of my teachers, one of them offered the following feedback:

<pre><code>"So far so good, but you should work on your CSS and JS. It's kinda all over the place. As for JS, try using separate functions.</code></pre>

## 🃏 Updating my codes 🃏

### Taking my teacher's feedback in consideration, I decided to bring changes to my three files. If you're curious what the changes exactly were, you can review a comparison below.





