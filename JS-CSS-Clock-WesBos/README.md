# JS + CSS Clock

This project follows the second lesson of JavaScript30 by Wes Bos. Open `index.html` in a browser to see the local time. The clock updates every second.

## What I learned

I learned how to use `new Date()` to get the current time and `setInterval()` to run a function every second. I used `querySelector()` to select each hand and changed its angle with JavaScript.

The part that helped me understand CSS rotation was choosing the pivot point. Each hand starts on the left side of the clock and ends in the middle. Setting `transform-origin` to `100%` keeps the right end in place. Adding 90 degrees makes the hand point up at 12.

A full turn is 360 degrees. The second hand moves 6 degrees each second, and the hour hand moves 30 degrees each hour.

## What happens at 59 seconds?

When the seconds go from 59 to 0, the angle changes from 444 degrees to 90 degrees. The CSS transition briefly moves the hand backwards. The video ends with ideas for fixing this, such as turning off the transition during the reset.

## Credits

This project is based on the JavaScript30 course by Wes Bos.

Day 2: JS and CSS Clock.

Course: https://javascript30.com/
