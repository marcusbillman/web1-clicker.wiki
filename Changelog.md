# Changelog

### 26 March
* Set up the GitHub repository
* Experimented with Jens' starter code
* Started working on a prototype in Figma
* Did the initial planning in the project's [kanban board](https://github.com/NTIG-Umea/clicker-marcusbillman/projects/1).

### 2 April
* Set up the project's file structure
* Wrote markup
* Styled the whole page for mobile
* Styled the whole page for desktop using media queries

### 9 April
* Made the game actually functional
    * Implemented Jens' JavaScript and customized it to work properly with my clicker
    * Implemented the "points/second" counter
    * Implemented the bonus counter
    * Implemented pricing and payment for bonus
    * Fixed a bug where all bonuses get removed when one expires
* Styled the bonus buy button's inactive state
* Animated changing of score with [Odometer](https://github.hubspot.com/odometer/docs/welcome/)
    * Customized its styling
    * Took a moment to appreciate Odometer's coolness 😎
    * Used a monospaced font in the score counter to stop the numbers from **shaking violently**
* Styled some tiny bits
    * Set colours for `::selection`
    * Removed ugly focus outlines and Chrome's blue touch thingy
    * Fixed the width of the score display

### 17 April
* Added some CSS transitions to the plus button and bonus buy button
* Added a cool ripple animation when clicking the plus button
    * I had already created the basic animation in a previous project, so I implemented that one
    * Optimized it by removing the ripple elements when their animations finish
    * Implemented a bigger, _ripplier_ ripple every 100 points
* Added a quirky wiggle animation to the shopping cart icon when a bonus is purchased
* Added a GitHub Pages link to the readme

### 7 May
* Named the bonus Afterglow and added another one called Radiance
* Buffed Afterglow and made it infinite
* Created a system (JSON array) for storing all bonuses
    * Implemented creating HTML elements for every bonus
    * Made bonus buy buttons read pricing from array
    * Made the bonus counters work again
* Removed bonus durations from the code since all bonuses are supposed to be infinite

### 14 May
* Made the bonuses actually kind of useable
    * Implemented changing of bonuses' attributes programmatically
    * Bonus prices now increase after each purchase
    * Implemented unlockable bonuses
* Score now displays in the tab title
* Score per second now displays a rounded number, instead of `7.0000000001 points/s`
* Delta timed the game loop
* Refactored the `update()` function
* **And most important of all:** fixed the wiggle animation on the shopping cart icon only playing once

### 19 May
* Added the Luminosity bonus, giving one extra neon per click
* Made the rest of the clicker support those higher-value clicks
* Made the big button display the current click value
* Oh right, points are called _neon_ now — how fitting 💡
* Revamped bonus unlock conditions so that a bonus can require any other bonus for unlocking
* Removed a redundant `zoom` CSS property that was left in by the creators of Odometer, and which was causing annoying console warnings on every page load
* Added some slick sound effects that I created in FL Studio
* Made locked bonuses display their unlock condition so that you actually know how to progress in the game

### 20 May
* Apparently yesterday I entered broken file paths to the audio files, so I fixed those
* Renamed some elements and variables
* Refactored some JavaScript to make the code slightly shorter

## 28 May
* Ran the site through validators and [WAVE](https://wave.webaim.org/)
* Added headings for accessibility
* Wrote a post mortem concluding the project