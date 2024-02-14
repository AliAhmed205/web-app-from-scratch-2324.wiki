
### Simplified Event Handling
In the updated code, event handling is simplified using forEach to loop through all article elements and add a click event listener to each one individually. This approach eliminates the need for a separate event listener attached to the container element. It also reduces the complexity of the code by handling events directly on the elements themselves.

### Toggle Class for Flipping Cards
The primary functionality remains the same: flipping the cards when clicked. However, instead of checking for a specific condition (isKaartFlipped), the code toggles the flip class directly on the clicked card (item).

### Improved Readability
By using descriptive class names (flip) and a straightforward event handling approach, the updated code enhances readability and comprehension. It's easier to understand at a glance what each part of the code does, which is essential for maintenance and future modifications.

## Content 
<p>I've chosen to modify the hue of the Pharaoh SVG, which will be featured on the reverse side of each card. There will be two Pharaoh illustrations—one oriented at 0 degrees, and the other at 180 degrees—evoking a timeless card-like ambiance.</p>
<img width="1132" alt="day3 SVG edit" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/473eceb7-8f01-4d1b-a3ef-85db3d3e5a0f">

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