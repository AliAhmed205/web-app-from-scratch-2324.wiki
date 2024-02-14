# <img width="35%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/8fd64154-5961-4567-8b81-e7aaca7b4b70" alt="">
## Overal
<p>Today I made several commits, focusing on improving its web interface and functionality. I added JavaScript SVG icons to JSON and fixed bugs related to LinkedIn SVG in JSON. Additionally, I edited HTML and CSS SVG elements, debugged CSS, and addressed typos in JavaScript. I 
optimized the HTML/CSS structure and added new content to JSON, including memoji avatars. I ensured proper linking of CSS and made various updates such as renaming files, optimizing images, and refining card animations in CSS. Overall, my work involved a combination of JavaScript, JSON, HTML, CSS, and image optimization to enhance the project's user interface and functionality.</p>


## </> HTML

<detail>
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
</detail>

### Changed Title:
<p>I updated the title of the page to "Responsive Kaarten," reflecting the specific purpose of the content.</p>

```HTML
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Kaarten</title>
    <link rel="stylesheet" href="./style.css">
</head>
```

### Consolidated CSS Link:
<p>Instead of linking to ./styles/index.css, I consolidated the CSS file into ./style.css. This change simplifies file management and reduces the number of external file references.</p>

```HTML
<link rel="stylesheet" href="./style.css">
```

### Streamlined Main Content:
<p>The main content now consists of only section and article elements, making the structure more straightforward and <b>semantic</b>. This change eliminates unnecessary nesting and improves the clarity of the markup.</p>

<p>

### Old Code
```HTML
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
```

### New Code 
```html
        <section>
            <article>
                <figure class="front">
                    <div></div>
                </figure>
                <figure class="back">
                </figure>
            </article>
        </section>
```
</p>

### Improved Script Link
<p>I updated the script source from ./scripts/index.js to ./index.js, aligning it with the location of the JavaScript file. This ensures consistency in file organization and enhances maintainability.</p>

```js
<script src="./index.js"></script>
```

### Class Naming for Figures
<p>I added class names (front and back) directly to the figure elements instead of using additional div elements. This simplifies the structure and reduces the need for extra markup, resulting in cleaner HTML.</p>

```html
      <figure class="front">
            <div></div>
      </figure>
      <figure class="back">
      </figure>
```

<detail>
<p><img src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/2817714d-5a39-41dd-a2c6-06662f7151af" alt=""></p>
</detail>

</summary>

## CSS
### Simplifying My Layout and Organization
I made significant changes to how I manage layouts in my CSS. Instead of relying heavily on Flexbox, I switched to CSS Grid, providing a more structured and organized approach. This change enhances readability and makes maintaining my codebase much easier.

## old 

```CSS
body {
  height: 100%;
  margin: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: radial-gradient(#e66465, #9198e5);
}
```
### New

```CSS
body {
    display: grid;
    place-items: center;
    height: 100%;
    background: radial-gradient(#e66465, #9198e5);
}
```

### Improving My Responsiveness with Media Queries
I revamped my media queries to be better organized and more consistent across different screen sizes. This ensures smoother transitions and adaptability across various devices, ultimately improving the user experience.

```CSS
@media screen and (min-width: 1000px) {
  main {
    display: flex;
    gap: 30px;
    align-items: center;
    justify-content: center;
  }

  section {
    width: 280px;
    height: 450px;
    position: relative;
    perspective: 1000px;
    transition: 0.5s;
  }

  section article .front div {
    color: white;
    font-size: 24px;
    width: 200px;
    height: 380px;
    border: solid goldenrod 3px;
  }

  section article .back div {
    color: black;
    font-size: 24px;
    width: 240px;
    height: 380px;
  }

  section:hover {
    transform: translateY(-30px);
    transition: 0.5s;
  }

  article {
    width: 100%;
    height: 100%;
    position: absolute;
    transition: transform 0.5s;
    transform-style: preserve-3d;
  }

  article.flip {
    transform: rotateY(180deg);
  }

  figure {
    width: 100%;
    height: 100%;
    margin: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    position: absolute;
    backface-visibility: hidden;
  }

  .front {
    background: radial-gradient(#191919, #000000);
    z-index: 2;
    border-radius: 10px;
  }

  .back {
    background-color: white;
    transform: rotateY(180deg);
    z-index: 1;
    /* Zorg ervoor dat de achterkant onder de voorkant wordt weergegeven */
    border-radius: 10px;
  }

  figure,
  div {
    backface-visibility: hidden;
  }
}
```

### Streamlining My Element Styling
I simplified the styling of individual elements in my CSS. By removing unnecessary properties and complexities, I focused on essential attributes like width, height, and background. This results in a cleaner and more efficient styling approach.

### Enhancing My Transitions and Animations
While I retained transition properties in my CSS, I applied them more consistently and effectively. This ensures smoother animations and transitions between different states of the elements, contributing to a more polished user interface.

### Continuing My Typography and Font Usage
I maintained the usage of fonts from Google Fonts and their application to specific elements. However, I made adjustments to ensure uniformity and improve readability across my design.

Overall, these changes have led to a more streamlined, responsive, and maintainable CSS codebase, ultimately enhancing the user experience of my web page.
<img src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/52c62754-dcbe-44e2-b83a-c1887abd0fd6" alt="">

## JavaScript


