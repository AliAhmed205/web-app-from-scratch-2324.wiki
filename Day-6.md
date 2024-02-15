# <img width="35%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/55eb501c-614c-428d-8878-59e5d579e825" alt="">

## HTML 

### Header Changes
<p>In the new HTML, I added a title "Deck of Ali" and two sparkling images at the top. Before, there was nothing much in the header.</p>
<img width="509" alt="Scherm­afbeelding 2024-02-15 om 07 59 34" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/1e968c99-62ec-4d2b-b5f8-64f9c3fa5123">

### Main Content Changes
<p>Each card (or article) in the new HTML looks different. Now, the front and back of each card are separate. They are marked with special classes. Each card has clear sections for the avatar, name, biography, age, and links to social media. I also included diamond symbols to represent age.</p>
<img width="638" alt="Scherm­afbeelding 2024-02-15 om 08 01 06" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/fcbfae1d-3112-47dc-9c2f-acf40197d8cb">

<p>

```HTML
<!--------- Age Number -------->
                 <p>23</p>
                    <!--------- Diamond Symbol -------->
                    <svg version="1.1"  xmlns="http://www.w3.org/2000/svg"
                        xmlns:xlink="http://www.w3.org/1999/xlink" x="0px" y="0px" viewBox="0 0 72 72"
                        style="enable-background:new 0 0 72 72;" xml:space="preserve">
                        <path class="diamondColor" d="M61.1,36c-1.3,1.1-2.6,2.1-3.9,3.2c-3.9,3.4-7.3,7.3-10.3,11.5c-4.6,6.4-8,13.4-10.7,20.8
                   c-0.1,0.1-0.1,0.3-0.2,0.4c0,0,0,0-0.1,0.1c-0.3-0.7-0.5-1.4-0.8-2.1c-2.9-7.6-6.7-14.8-11.7-21.3c-3.6-4.7-7.7-8.9-12.4-12.4
                   c-0.1-0.1-0.2-0.1-0.2-0.2C23.2,26.8,30.8,14.3,36,0C41.2,14.2,48.8,26.8,61.1,36z" />
                    </svg>
                    <!--------- Age Number --------->
                    <p>23</p>
                    <!--------- Diamond Symbol -------->
                    <svg version="1.1"  xmlns="http://www.w3.org/2000/svg"
                        xmlns:xlink="http://www.w3.org/1999/xlink" x="0px" y="0px" viewBox="0 0 72 72"
                        style="enable-background:new 0 0 72 72;" xml:space="preserve">

                        <path class="diamondColor" d="M61.1,36c-1.3,1.1-2.6,2.1-3.9,3.2c-3.9,3.4-7.3,7.3-10.3,11.5c-4.6,6.4-8,13.4-10.7,20.8
              c-0.1,0.1-0.1,0.3-0.2,0.4c0,0,0,0-0.1,0.1c-0.3-0.7-0.5-1.4-0.8-2.1c-2.9-7.6-6.7-14.8-11.7-21.3c-3.6-4.7-7.7-8.9-12.4-12.4
              c-0.1-0.1-0.2-0.1-0.2-0.2C23.2,26.8,30.8,14.3,36,0C41.2,14.2,48.8,26.8,61.1,36z" />
                    </svg>
```
</p>

### Footer Changes
At the bottom of the new HTML, I added a copyright notice with your name, academic program, and the years 2023-2024. This wasn't there before. 
<p><img width="1492" alt="Scherm­afbeelding 2024-02-15 om 08 02 09" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/a168e519-68e9-451b-a9bc-ac0aefe78e64"></p>

## JS

### Flipping Articles
Now, when you click on an article, it flips. If it's already flipped, clicking again will unflip it. Also, the first paragraph on the back of the card becomes active or inactive accordingly.
Before, clicking on an article just flipped it without any extra features.

### Fetching Data
The new JavaScript fetches data from a JSON file using the fetchData() function.
Then, it updates each card's content based on the data fetched from the JSON file using the updateCardData() function.
This helps keep the card information up-to-date and dynamic.
Previously, there was similar functionality to fetch data, but it was less structured and didn't use modern JavaScript features like async/await.

### Fetching Random Facts
There's a function fetchRandomFacts() that fetches random facts using an external API. These facts are then displayed in the HTML.
This feature wasn't present in the old JavaScript. 
