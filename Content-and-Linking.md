# <img width="30%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/8fd64154-5961-4567-8b81-e7aaca7b4b70" alt="">
## Overal
<p>Today I made several commits, focusing on improving its web interface and functionality. I added JavaScript SVG icons to JSON and fixed bugs related to LinkedIn SVG in JSON. Additionally, I edited HTML and CSS SVG elements, debugged CSS, and addressed typos in JavaScript. I 
optimized the HTML/CSS structure and added new content to JSON, including memoji avatars. I ensured proper linking of CSS and made various updates such as renaming files, optimizing images, and refining card animations in CSS. Overall, my work involved a combination of JavaScript, JSON, HTML, CSS, and image optimization to enhance the project's user interface and functionality.</p>


## </> HTML

### Changed Title:
<p>I updated the title of the page to "Responsive Kaarten," reflecting the specific purpose of the content.</p>

### Consolidated CSS Link:
<p>Instead of linking to ./styles/index.css, I consolidated the CSS file into ./style.css. This change simplifies file management and reduces the number of external file references.</p>

### Streamlined Main Content:
<p>The main content now consists of only section and article elements, making the structure more straightforward and <b>semantic</b>. This change eliminates unnecessary nesting and improves the clarity of the markup.</p>

### Improved Script Link
<p>I updated the script source from ./scripts/index.js to ./index.js, aligning it with the location of the JavaScript file. This ensures consistency in file organization and enhances maintainability.</p>

### Class Naming for Figures:
<p>I added class names (front and back) directly to the figure elements instead of using additional div elements. This simplifies the structure and reduces the need for extra markup, resulting in cleaner HTML.</p>

<detail>
<p><img src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/2817714d-5a39-41dd-a2c6-06662f7151af" alt=""></p>
</detail>

</summary>

## CSS
### Simplifying My Layout and Organization
I made significant changes to how I manage layouts in my CSS. Instead of relying heavily on Flexbox, I switched to CSS Grid, providing a more structured and organized approach. This change enhances readability and makes maintaining my codebase much easier.

### Improving My Responsiveness with Media Queries
I revamped my media queries to be better organized and more consistent across different screen sizes. This ensures smoother transitions and adaptability across various devices, ultimately improving the user experience.

### Streamlining My Element Styling
I simplified the styling of individual elements in my CSS. By removing unnecessary properties and complexities, I focused on essential attributes like width, height, and background. This results in a cleaner and more efficient styling approach.

### Enhancing My Transitions and Animations
While I retained transition properties in my CSS, I applied them more consistently and effectively. This ensures smoother animations and transitions between different states of the elements, contributing to a more polished user interface.

### Continuing My Typography and Font Usage
I maintained the usage of fonts from Google Fonts and their application to specific elements. However, I made adjustments to ensure uniformity and improve readability across my design.

Overall, these changes have led to a more streamlined, responsive, and maintainable CSS codebase, ultimately enhancing the user experience of my web page.
<img src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/52c62754-dcbe-44e2-b83a-c1887abd0fd6" alt="">

## JavaScript
<img src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/4fb4be2b-9d9d-408a-a66b-6a4618cad832" alt="">

### Doing it all over again...
Although the updated code simplifies the event handling and toggling of classes, it may be considered a downgrade in functionality compared to the previous version. I lost overview of my code, making it hard to put the puzzle pieces together. The previous code included error handling for fetching and processing JSON data, which may be absent (for now) in the updated version. I decided to take things one step at a time, starting card flipping functionality, with later any other required functionality followed. 

### Simplified Event Handling
In the updated code, event handling is simplified using forEach to loop through all article elements and add a click event listener to each one individually. This approach eliminates the need for a separate event listener attached to the container element. It also reduces the complexity of the code by handling events directly on the elements themselves.

### Toggle Class for Flipping Cards
The primary functionality remains the same: flipping the cards when clicked. However, instead of checking for a specific condition (isKaartFlipped), the code toggles the flip class directly on the clicked card (item).

### Improved Readability
By using descriptive class names (flip) and a straightforward event handling approach, the updated code enhances readability and comprehension. It's easier to understand at a glance what each part of the code does, which is essential for maintenance and future modifications.


