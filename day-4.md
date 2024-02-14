<img width="25%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/11ca0062-3af4-4438-bab3-11eb55fca024" alt=""> 


## CSS 


## JavaScript 

<p>The updates I've implemented in our HTML, CSS, and JavaScript code signify a notable progression in our web application's functionality and development approach. These changes aim to enhance user interaction, improve code readability, and embrace contemporary web development standards. A significant improvement lies in how we handle card flipping, making it more user-friendly and seamless. Additionally, we've streamlined the process of fetching and updating data from external sources, simplifying our codebase and making it easier to maintain. Overall, these enhancements mark a substantial step forward, paving the way for a more polished user experience and smoother development journey ahead.</p>

## Event Handling and Card Flipping

### New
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

### Old
```JS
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

## Data Fetching and Updating

### new 
```JS
async function fetchData() {
    try {
        const response = await fetch('https://raw.githubusercontent.com/AliAhmed205/web-app-from-scratch-2324/main/docs/scripts/about.json');
        const data = await response.json();
        // Code for updating card elements with fetched data
        console.log("Data successfully fetched and applied to cards.");
    } catch (error) {
        console.error('Error in JSON', error);
    }
}

fetchData();
```

## old 
```JS
async function haalJSONop() {
    try {
        const reactie = await fetch(githubJsonUrl);
        const data = await reactie.json();
        // Code for updating card elements with fetched data
        console.log(data);
    } catch (error) {
        console.error('Er is een fout opgetreden bij het ophalen en verwerken van de JSON:', error);
    }
}

haalJSONop();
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