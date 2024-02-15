<img width="25%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/11ca0062-3af4-4438-bab3-11eb55fca024" alt=""> 

## HTML 
<p><img width="50%"  src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/4fda21db-76ac-41fb-aae2-ba0657b319fc"
alt="Scherm­afbeelding 2024-02-15 om 09 09 10"</p>

<p>In the updated HTML, I've made some important changes to make the code easier to understand and manage.</p>

### Better Structure
<p>The new layout uses elements like main, section, and article to organize the content more clearly. This helps developers quickly grasp how the document is structured.</p>

### Less Nesting
<p>I've simplified the nesting in the code, so each card is directly inside a section. This makes the code cleaner and easier to follow, especially in larger projects.</p>

### Clearer Card Representation
<p>Each card now consists of two parts: a front and a back. This simpler setup removes extra container elements, making it easier to see how the cards are structured and styled.</p>

<details>

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Kaarten</title>
    <link rel="stylesheet" href="./style.css">
</head>

<body>

    <main>
        <section>
            <article>
                <figure class="front">
                    <div></div>
                </figure>
                <figure class="back">
                </figure>
            </article>
        </section>
        <section>
            <article>
                <figure class="front">
                    <div></div>
                </figure>
                <figure class="back">
                </figure>
            </article>
        </section>
        <section>
            <article>
                <figure class="front">
                    <div></div>
                </figure>
                <figure class="back">
                </figure>
            </article>
        </section>
        <section>
            <article>
                <figure class="front">
                    <div></div>
                </figure>
                <figure class="back">
                </figure>
            </article>
        </section>
    </main>

    <script src="./index.js"></script>

</body>

</html>
```
</details>

## CSS 

<p>In my CSS, I've made several enhancements to elevate the visual appeal and user experience of our web application. One major improvement is the introduction of imported fonts from Google Fonts, including Radley and Rubik Mono One. These fonts add a touch of elegance and modernity to our typography, enhancing readability and overall aesthetic.</p> 

```CSS
@import url('https://fonts.googleapis.com/css2?family=Radley:ital@0;1&family=Rubik+Mono+One&display=swap');
```

<p>I've also revamped the layout structure using flexbox, which allows for more efficient alignment and spacing of elements. This ensures a consistent and visually appealing design across different screen sizes.</p>

<details>

```CSS
body,
html {
    margin: 0;
    padding: 0;
    height: 100%;
}

body {
    display: grid;
    place-items: center;
    height: 100%;
    background: radial-gradient(#e66465, #9198e5);
}



@media screen and (min-width: 400px) {
    main {
        display: grid;
        margin: 3em 0 3em 0;
        gap: 20px;
        align-items: center;
        justify-content: center;
    }
    
    section {
        width: 300px;
        height: 450px;
        position: relative;
        perspective: 1000px;
        transition: 0.5s;
    }

    section:first-of-type {
        width: 300px;
        height: 450px;
        position: relative;
        perspective: 1000px;
        transition: 0.5s;
    }
    
    section article .front div {
        color: white;
        font-size: 24px;
        width: 240px;
        height: 380px;
        border: solid goldenrod 3px;
    }
    
    section article .back div {
        color: black;
        font-size: 24px;
        width: 240px;
        height: 380px;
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

        /* Desktop-view */ 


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
</details>




## JavaScript 

<p>In revising my JavaScript code, I decided a fresh start, primarily because I found myself losing track of the logic and struggling to understand it. My teacher also advised me to ditch my current logic since it became very fragile if it were to crash by an error. Here's how I approached the rewrite:

### Simplified Flipping Logic

Initially, the logic for flipping cards felt convoluted and hard to follow. To address this, I simplified the process by directly toggling the 'flip' class on each card. This straightforward approach ensures that only one card flips at a time, making the behavior clearer and easier to grasp.

<p><img width="50%" alt="Scherm­afbeelding 2024-02-15 om 09 09 25" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/b1f997da-d765-420f-a109-75c4d9c6bfe8"></p>


### Clearer Event Handling

```JS
document.querySelectorAll('articl').forEach(item => {
    item.addEventListener('click', () => {
      if (item.classList.contains('flip')) {
        // Remove 'flip' class from clicked button
        item.classList.remove('flip');
        // Remove 'active' class from the first paragraph inside '.back'
        item.querySelector('.back p:first-of-type').classList.remove('active');
      } else {
        // Remove 'flip' class from all buttons
        document.querySelectorAll('button').forEach(card => {
          card.classList.remove('flip');
          card.querySelector('.back p:first-of-type').classList.remove('active');
        });
        // Add 'flip' class to clicked button
        item.classList.add('flip');
        // Add 'active' class to the first paragraph inside '.back'
        item.querySelector('.back p:first-of-type').classList.add('active');
      }
    });
  });
```

Rather than scattering event listeners throughout the code, I put them into a single listener attached to all articles. Now, clicking any card triggers the flipping action, which makes the code more organized and easier to manage. This centralized approach enhances readability and simplifies tracking interactions.

### Streamlined Code

By incorporating the flipping logic and event handling, I streamlined the code and eliminated redundancy. This streamline not only enhances clarity but also reduces the risk of errors, providing better control over the application's behavior.
In essence, these changes represent a fresh perspective on handling card flipping, helping me regain clarity and confidence in the logic of my project.<p>

## JavaScript 

<details>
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
</details>