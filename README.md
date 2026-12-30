# JavaScript Drum Kit

## Project Description

This project is a virtual drum kit built using HTML, CSS and
JavaScript. It allows users to play different drum sounds by
pressing keys on their keyboard. Each time a key is pressed,
a sound is played and the corresponding key is highlighted.

## What I Learned

Through this project, I learned how to:

- Use addEventListener() to detect keyboard events.
- Select HTML elements using querySelector() and querySelectorAll().
- Use template literals to select elements dynamically.
- Play and restart audio using play() and currentTime.
- Add and remove CSS classes using classList.
- Use forEach() to loop through multiple elements.
- Handle CSS transitions with transitionend.
- Use conditions and return to prevent errors.

## Challenges I Faced

One of the problems I faced was getting an error when pressing
a key that had no sound. I solved this by checking if the audio
element existed before playing it.

Another challenge was that the keys stayed yellow after being
pressed. I learned how to use transitionend to remove the
playing class automatically.

## Credits

This project is based on the JavaScript30 course by Wes Bos.