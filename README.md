# Project: New Scene, New Me

## Introduction

Software engineers develop programs to create visual and audio experiences using object-oriented programming. As we begin 2026, your goal is to create an animation program that reflects on your experiences from 2025 and visualizes your goals and aspirations for the year ahead using the Theater and Scene API.

## Requirements

Use your knowledge of object-oriented programming, one-dimensional (1D) arrays, algorithms, and the Theater/Scene API to create your animation program:
- **Write Scene subclasses** – Create two Scene subclasses: one to visualize your 2025 recap (LastYear) and another to project your 2026 goals (ThisYear). Each class must include both a no-argument constructor and a parameterized constructor.
- **Use private instance variables** – Implement proper encapsulation by declaring instance variables as private in your Scene subclasses.
- **Create 1D arrays** – Create at least two 1D arrays to store data for your scenes. One array must be created using an initializer list, and one array must be populated by reading from a text file using the FileReader class.
- **Write a method** – Write a method that finds or manipulates the elements in a 1D array to provide the information your user needs.
- **Access and modify array elements** – Use algorithms to traverse, access, and/or modify elements in your 1D arrays to display personalized content in your scenes.
- **Use logic and iteration** – Incorporate selection statements (if/if-else) and loops (while, for, or enhanced for) to control the flow and display of content in your scenes.
Incorporate variety of media – Use at least four different types of Scene API methods across both scenes (examples: drawImage(), drawText(), drawRectangle(), drawEllipse(), playSound(), setTextStyle(), setFillColor(), etc.).
- **Create a UML diagram** – Design a UML class diagram showing your Scene subclasses with their instance variables, constructors, and methods before you begin coding.
- **Document your code** – Use multi-line comments to explain the purpose of each method (including preconditions and postconditions) and single-line comments to explain code segments.

## UML Diagram 

Put an image of your UML Diagram here. Upload the image of your UML Diagram to your repository, then use the Markdown syntax to insert your image here. Make sure your image file name is one work, otherwise it might not properly get displayed on this README. 

![UML Diagram for my project](UMLDiagram.png) 

## Description of 2025 recap

Last year I did a bunch of things. My favorite had to have been getting my first ever car. I got a nissan 300sx which had been my dream car for the longest time ever. I also got a new dog named Chewy. I started working on my 300sx with my dad as soon as I got it and we've made a ton of progress ever since. I also went to the Long Beach Grand Prix and I can't wait to go again.

## Description of 2026 goals

This year I have some big goals related to my car really. I want to get my license. I really want to start driving as soon as possible. Next, I want to finish working on my car so I can start driving it. Lastly, I want to explore and drive around in my 300sx because I just can't wait!
## Scene API Usage

I used several methods from the Scene API to create my animation and organize it into different sections. The drawText() method allowed me to display titles and captions on the screen, while drawImage() displayed each image from my text file in order. I used the pause() method to control the timing between slides so the animation would not change too quickly. The clear() method helped me switch backgrounds between scenes, such as using a black or white background for different title screens. To improve the appearance of the text, I used setTextHeight(), setTextColor(), and setTextStyle() to change the font size, color, and style for both titles and captions. By organizing these API methods into helper methods like drawTitleScreen() and drawImagesAndCaptions(), I was able to structure my animation clearly and make it visually organized.
