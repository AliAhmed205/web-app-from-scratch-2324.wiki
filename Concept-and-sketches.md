## <img width="30%" src="https://github.com/cmda-bt/pt-course-22-23/assets/118130116/e9e0a8ba-7d58-47e3-8b3c-2bcc7481db2f" alt=""> 
<p>On the first day of the Web Design & Development minor, we started with some introductory activities and a fun game called 'Race to the Finish'. After that, we had to assess our skills and join the right groups. These groups were based on what everyone knew and their experience. We're expected to create both an individual site and a group site that work well, look good on any device, and are easy to use.

When I was thinking about how to introduce myself on my website, I considered a few ideas. Should I just do a regular "About Me" page, or try something more interesting? After thinking it over, including ideas like a timeline of important events in my life or a collage of images and quotes, I decided to make a deck of cards. Each card would show something different about me – like my name, hobbies, and what I love doing. I thought it would be a fun way for visitors to learn about me, with lots of pictures and things to click on. It adds a bit of fun to the site too. That's why I chose to do a deck of cards for my website introduction.</p>

### 💡 It's important! to note that my .JSON-file should be integrable with the group web-app

<p>Not only does this approach help us avoid duplicating efforts, but it also demonstrates our ability to effectively handle the same data across multiple platforms. This exercise proves invaluable for future job opportunities and also saves time by enabling sustainable data retrieval methods.That's why we decided to include to following topics:</p> 

```JSON
{
    "firstName": "Ali",
    "LastName" : "Ahmed",
    "avatar_url" : "https://raw.githubusercontent.com/AliAhmed205/web-app-from-scratch-2324/main/docs/content/pixel-memoji.png",
    "age" : 23,
    "city" : "Amsterdam",
    "hobbies" : ["Art", "Gaming", "Coding", "Exercising"],
    "truthAndLies": ["I hate myself", "I hate everyone", "I love everyone, and myself and literally the whole world."],
    "bio": "I'm Ali Ahmed, 23 years old. I'm from Egypt but was born and raised in the Netherlands. With a background in design, I'm now eager to delve more into the technical side.",
    "favouriteAnimal": "Snakes, cuz I'm one myself"
 }
```

# <img width="30%" src="https://github.com/cmda-bt/pt-course-22-23/assets/118130116/39393971-14a6-40e7-92f0-5a6aa9be79fd" alt="Sketches">
## Lo-Fi 
<p>
<img width="30%" src="https://github.com/cmda-bt/pt-course-22-23/assets/118130116/c50aa016-6b86-4575-815d-b4bf68cd3f1f" alt="">
<img width="30%" src="https://github.com/cmda-bt/pt-course-22-23/assets/118130116/3191a31f-2f3e-4669-91fb-b56c03c0167c" alt="">
<img width="30%" src="https://github.com/cmda-bt/pt-course-22-23/assets/118130116/ddb7c5e6-ee71-461a-825a-e54cd5ad61ed" alt="">
</p>
<p width="50%" >Once I had my idea sorted out, I wrote it down on paper. I brainstormed three related concepts. Since I'm into interactive elements and animations, I wanted my personal website to have some movement. I aimed for interactions that are impactful without being too flashy. This approach makes the website visually appealing and improves the overall user experience, making it more memorable and engaging.</p>

### 🃏 Idea #1 | Deck of Cards v0 🃏

<p>
In my first concept, the design revolves around a visually dynamic layout with a series of cards displayed prominently on the left side of the screen. Each card is positioned uniquely, slightly overlapping one another at the corners. When a user clicks on a card, it transforms, enlarging in size and flipping over to show more information. The main aim of this concept is to give users an engaging and interactive experience. By clicking on a card, users can see personalized information about me, such as my background and where I'm from. This information comes directly from my .JSON file, ensuring it's accurate and relevant.</p>

### 🃏 Idea #2 | Deck of Cards v1 🃏

<p>
In the second concept, the layout shifts from the previous one, with the cards now arranged horizontally across the screen. When a card is selected, it expands to take up more space on the right side of the screen, while the other cards stay the same size. Unlike the first concept, this one focuses more on enhancing the content displayed on the cards to give users a visually engaging experience. Along with showing basic information like my name and background, the expanded card includes extra elements like symbols and interactive features related to my age.</p>

### 🃏 Idea #3 | Deck of Cards v1.5 🃏
<p>
In the third concept, we take a unique and metaphorical approach to present the cards. Instead of the usual layout, the cards are arranged side by side at different angles, similar to how a magician's deck might look. This setup adds an element of mystery and excitement, encouraging users to explore the content in a non-linear way, much like getting to know someone's qualities over time. The user interface lets users pick a card from the array on the screen, just like choosing a card from a magician's deck. When a card is chosen, it moves to the front with a straight angle, while the other cards turn grey to subtly highlight the importance of the selected card without overshadowing it.</p>

### And the winner is... Concept 3 🏆! 

<p>To ensure my chosen concept works as I assume it does, I decided to ask for some feedback from my teammates. They were very positive about my idea in general. Simple, yet subtle. Not to mention it clearly requires interaction.</p>

## Niels 💬
<pre><code>"It's a really cool idea. What would be an interesting feature is to shuffle the cards."</pre></code>

## Ufuk 💬
<pre><code>"Stop saying you're not UI/UX Designer, you're clearly cut for it."</code></pre>

## Sena 💬
<pre><code>"It's so cute! I really like it. Though I would personalize it rather than going for just traditional cards."</code></pre>

## Fayaaz 💬
<pre><code>"Wow, that's so creative. You don't mind if I somewhat go for the same approach. I like this card idea"</code></pre>


## Hi-Fi

<img width="30%" alt="deck-of-cards-1" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/60e99d09-ecdc-4a55-b1c8-d3508e23e6d3">
<img width="30%" alt="back-detail" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/7f879aef-7377-41cb-9056-15947c92feb2">
<img width="30%" alt="CSS-JS settings" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/d3106a26-e4e3-4bbe-86f7-888ad5960444">
<p>
Once I settled on my concept, I chose to use Figma as my main tool for creating the low-fidelity version of my design. Figma stands out because it's easy to use and has great collaboration features, making it quick to turn design ideas into mockups. Its flexibility and smooth transition between low-fidelity and high-fidelity designs make it easy to refine and iterate on designs seamlessly. Besides working on the visual parts of the website, I decided to include HTML elements in the high-fidelity sketches. This not only gives a clear structure to the design but also streamlines my workflow. By adding HTML elements early on, I can visualize the layout and functionality of the website better, leading to a more cohesive and well-thought-out design.
</p>