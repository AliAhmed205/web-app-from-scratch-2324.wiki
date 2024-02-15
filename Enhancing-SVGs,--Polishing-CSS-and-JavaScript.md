
<img width="30%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/eefd757d-9763-41c9-8b6e-9412b78c12b3" alt="">

### Overal
<p>Today I made several commits, focusing on improving its web interface and functionality. I added JavaScript SVG icons to JSON and fixed bugs related to LinkedIn SVG in JSON. Additionally, I edited HTML and CSS SVG elements, debugged CSS, and addressed typos in JavaScript. I 
optimized the HTML/CSS structure and added new content to JSON, including memoji avatars. I ensured proper linking of CSS and made various updates such as renaming files, optimizing images, and refining card animations in CSS. Overall, my work involved a combination of JavaScript, JSON, HTML, CSS, and image optimization to enhance the project's user interface and functionality.</p>


## </> HTML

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
### Simplified Event Handling
In the updated code, event handling is simplified using forEach to loop through all article elements and add a click event listener to each one individually. This approach eliminates the need for a separate event listener attached to the container element. It also reduces the complexity of the code by handling events directly on the elements themselves.

### Toggle Class for Flipping Cards
The primary functionality remains the same: flipping the cards when clicked. However, instead of checking for a specific condition (isKaartFlipped), the code toggles the flip class directly on the clicked card (item).

### Improved Readability
By using descriptive class names (flip) and a straightforward event handling approach, the updated code enhances readability and comprehension. It's easier to understand at a glance what each part of the code does, which is essential for maintenance and future modifications.

## Content 
<p>I've chosen to modify the hue of the Pharaoh SVG, which will be featured on the reverse side of each card. There will be two Pharaoh illustrations—one oriented at 0 degrees, and the other at 180 degrees—evoking a timeless card-like ambiance.</p>
<img width="1132" alt="day3 SVG edit" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/473eceb7-8f01-4d1b-a3ef-85db3d3e5a0f">

## Memoji
<p>I decided to use my memoji for my `avatarIcon` to generate from my .JSON</p>
<img width="100%" alt="Scherm­afbeelding 2024-02-14 om 19 29 53" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/e0694260-74a6-442e-ad1c-7d223a2f60e4">


### Skills
<p>I added a set of images that will represent my skills-section according to my JSON file.</p>
<p>
<img width="10%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/cfc4eef8-be90-40b6-8601-4379ace3a774" alt="">
<img width="10%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/3be87485-533f-4ce7-bbff-994dc1e460b4" alt="">
<img width="10%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/7b3dc62c-0890-42c1-84a8-8b8cb1e79062" alt="">
<img width="10%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/b504143d-9d03-4f2f-b84e-32b9f2cb6133" alt="">
<img width="10%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/e3804fce-9b15-4940-9245-1b9d3fc466bb" alt="">
<img width="10%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/897b1116-391a-4ee9-a11a-69fb0fd9d2cc" alt="">
<img width="10%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/47e7010d-f548-4e18-ab07-90c660bd5a11" alt="">
<img width="10%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/5c78267d-bbc2-4d39-a46b-60a508a99dca" alt="">
</p>

### SVG sources
<a href="https://upload.wikimedia.org/wikipedia/commons/3/3b/Javascript_Logo.png">JS Icon</a>
<a href="https://uxwing.com/wp-content/themes/uxwing/download/brands-and-social-media/html-icon.png">HTML Icon</a>
<a href="https://cdn-icons-png.freepik.com/512/5968/5968242.png?ga=GA1.1.1732945427.1696325972&">CSS Icon</a>
<a href="https://upload.wikimedia.org/wikipedia/commons/a/af/Adobe_Photoshop_CC_icon.svg">Photoshop Icon</a>
<a href="https://upload.wikimedia.org/wikipedia/commons/f/fb/Adobe_Illustrator_CC_icon.svg">Illustrator Icon</a>
<a href="https://cdn.sanity.io/images/599r6htc/localized/46a76c802176eb17b04e12108de7e7e0f3736dc6-1024x1024.png?w=804&q=75&fit=max&auto=format&dpr=2">Figma Icon</a>


## JavaScript (Again) 

### Later down the road I changed the bioElement 

```JS
  const cards = await fetchJSONdata()
  console.log(cards)
  if (cards) {
      const bioElements = document.querySelectorAll('.bio-El')
      bioElements.forEach((p, index) => {
        p.textContent = cards.cards[index].bio 
    })
  }
}
```

## Hours later, JavaScript edited once again 

```JS async function fetchData() {
    try {
      const response = await fetch('https://raw.githubusercontent.com/AliAhmed205/web-app-from-scratch-2324/main/docs/scripts/about.json');
      const data = await response.json();

      // Kaart #1
      const card1 = document.querySelector('main section:nth-child(1)');
      if (card1) {
          const avatarIcon = card1.querySelector('.avatarIcon');
          if (avatarIcon) {
              avatarIcon.src = data.cards[0].avatar;
          }
          card1.querySelector('.back h1').textContent = data.cards[0].title;
          card1.querySelector('.back .bio-El').textContent = data.cards[0].bio;
          if (data.cards[0].icons) {
              card1.querySelector('.back .linkedin').src = data.cards[0].icons[0];
              card1.querySelector('.back .github').src = data.cards[0].icons[1];
              card1.querySelector('.back .discord').src = data.cards[0].icons[2];
          }
      }

      // Kaart #2
      const card2 = document.querySelector('main section:nth-child(2)');
      if (card2) {
          card2.querySelector('.back img').src = data.cards[1].avatar;
          card2.querySelector('.back h1').textContent = data.cards[1].title;
          card2.querySelector('.back .bio-El').textContent = data.cards[1].bio;
          if (data.cards[1].icons) {
              card2.querySelectorAll('.icon-El').forEach((icon, index) => {
                  if (data.cards[1].icons[index]) {
                      icon.src = data.cards[1].icons[index];
                  }
              });
          }
      }

      // Kaart #3
      const card3 = document.querySelector('main section:nth-child(3)');
      if (card3) {
          card3.querySelector('.back img').src = data.cards[2].avatar;
          card3.querySelector('.back h1').textContent = data.cards[2].title;
          card3.querySelector('.back .bio-El').textContent = data.cards[2].bio;
      }

      // Kaart #4
      const card4 = document.querySelector('main section:nth-child(4)');
      if (card4) {
          card4.querySelector('.front img').src = data.cards[3].avatar;
          card4.querySelector('.back h1').textContent = data.cards[3].title;
      }

      console.log("Data successfully fetched and applied to cards.");
    } catch (error) {
      console.error('Error in JSON', error);
    }
  }

 // fetchData();
//  updateTitles()
	@@ -131,5 +135,7 @@ async function fetchData() {
//     console.error('Error in JSON', error);
//   }
// }
fetchData();
```

<p>I did include this annotation in my JS code since it didn't function for some reason.</p>

```JS
              // Dit werkt niet voor een of andere reden...
              // card1.querySelector('.back .icon-El:nth-of-type(2)').src = data.cards[0].icons[1];
              // card1.querySelector('.back .icon-El:nth-of-type(3)').src = data.cards[0].icons[2];
```