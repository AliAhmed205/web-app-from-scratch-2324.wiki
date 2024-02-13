## <img width="30%" src="https://github.com/cmda-bt/pt-course-22-23/assets/118130116/e9e0a8ba-7d58-47e3-8b3c-2bcc7481db2f" alt=""> 
<p>On the first day of the Web Design & Development minor, our collective journey commenced with introductory activities and an energetic 'Race to the Finish' game. Following this lively start, we were tasked with evaluating our skill levels and selecting the appropriate groups. These groups were formed based on the combined knowledge and experience of the participants. Both an individual site and group site are expected to be fully-functional, responsive and accessible.</p>

<p>As I was brainstorming how to introduce myself on my website, I mulled over various ideas. Should I stick to the traditional "About Me" page, or venture into something more visually captivating? After considering different options, including an interactive timeline showcasing key life events and a collage or mood board featuring images and quotes, I settled on the notion of crafting a deck of cards. Each card would offer insights into different aspects of who I am – my name, hobbies, and what I'm passionate about. It struck me as an engaging way for visitors to explore my personality and interests, providing a balance of interactivity, visual appeal, and flexibility. Plus, it adds a touch of interactivity to the experience. So, that's why I decided to go with the deck of cards approach for my website introduction.</p>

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
<p width="50%" >After finalizing my idea, I documented it on paper. I developed three distinct yet thematically related concepts. With a keen interest in interactivity and animation, I aimed to incorporate movement into my personal website. 
I sought to achieve a subtle yet impactful level of interaction, rather than something overly flashy. This approach not only adds visual interest but also enhances the overall user experience, making it more memorable and engaging.</p>

### 🃏 Idea #1 | Deck of Cards v0 🃏

<p>
In my first concept, the design centers around a visually dynamic layout where a series of cards are displayed prominently on the left side of the screen. Each card is positioned in a unique manner, slightly overlapping one another at the corners. When a user interacts with a card by clicking on it, it undergoes a transformative effect, enlarging in size and flipping over to reveal additional information. The primary focus of this concept is to provide users with an engaging and interactive experience. Upon clicking on a card, users are presented with personalized information about me, including details about my background and where I'm from. This information is sourced directly from my .JSON file, ensuring accuracy and relevance.</p>

### 🃏 Idea #2 | Deck of Cards v1 🃏

<p>In the second concept, the layout diverges from the previous one, presenting the cards horizontally aligned in a row across the screen. The chosen card expands, occupying a larger space on the right side of the screen, while the remaining cards maintain their original size.
Unlike the first concept, the focus here is on enriching the content displayed on the cards to provide users with a more visually stimulating experience. In addition to displaying basic information such as my name and background, the expanded card incorporates additional elements such as symbols and interactive features related to my age. Unlike the first concept, the focus here is on enriching the content displayed on the cards to provide users with a more visually stimulating experience. In addition to displaying basic information such as my name and background, the expanded card incorporates additional elements such as symbols and interactive features related to my age.</p>

### 🃏 Idea #3 | Deck of Cards v1.5 🃏
<p>In the third concept, a unique and metaphorical approach is taken to present the cards. Traditional cards are laid out next to each other, each positioned at a different angle, reminiscent of a magician's deck. This layout adds an element of intrigue and surprise, inviting users to explore the content in a non-linear fashion, much like discovering qualities about someone in real life. The user interface allows users to select a card from the array presented on the screen, akin to choosing a card from a magician's deck. When a card is selected, it moves to the forefront with an angle of 0 degrees, while the other cards turn grey to subtly emphasize the selected card's importance without overshadowing it.
</p>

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
Upon finalizing my concept selection, I turned to Figma as my preferred tool for developing the low-fidelity (lofi) iteration of my chosen design. Figma stands out for its intuitive interface and robust collaborative features, which expedite the process of transforming design ideas into tangible mockups. Its adaptability and smooth transition capabilities between lofi and high-fidelity designs facilitate seamless iteration and refinement.

In addition to crafting the visual aspects of the website, I felt compelled to incorporate HTML elements into the high-fidelity sketches. This approach not only offers a clear structural framework but also enhances the efficiency of my workflow. By integrating HTML elements early in the design process, I can better visualize the layout and functionality of the website, leading to a more cohesive and informed design direction.
</p>