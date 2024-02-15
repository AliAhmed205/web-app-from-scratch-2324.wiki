# <img width="25%" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/6f91f672-78e3-4568-9659-74be36cb1164" alt="">

## HTML 
<p>For some reason, my bioEl(p-element) was blue on mobile. Most likely since I changed the  to `button` for accessibility. Allowing the user to navigate with the keyboard. However, since I didn't override the entire styling of the button (At least, from what was visible).</p>

<p><img width="315" alt="Scherm­afbeelding 2024-02-15 om 08 34 25" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/6e8aa1ed-ff7c-4e53-917c-1e9f3a8a24ce"></p>

### <p>Luckily, simply adding this line of code to the CSS fixed it. 

```CSS
button {
    color: black;
}

```

## CSS 
<p>The footer below didn't seem to be aligned with the main. Or was it the main that wasn't aligned with the footer? After carefully reviewing my code with one of my teachers, we realized there was some overflow on the main. So the footer was in fact centered, though the main was centered based on its own width. I was told that this could be quickly fixed with border-box.</p> 

```CSS
* {
    box-sizing: border-box;

}
```
<img width="322" alt="Scherm­afbeelding 2024-02-15 om 08 41 35" src="https://github.com/AliAhmed205/web-app-from-scratch-2324/assets/118130116/a73345e2-6b60-479d-8ae7-ae0ab3e58050">




