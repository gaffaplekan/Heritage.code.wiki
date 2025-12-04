## Ahafiia Plekan | ESAD-orleans | DAD | Nouvelles Narrations Numériques

***

The project emerged within the course Nouvelles Narrations Numériques, whose goal is to explore new forms of narration using digital and interactive tools. I decided to bring to life an idea that had long been rooted in my mind — to integrate traditional ornament into contemporary pixel art using the encoding system defined by Volodymyr Pidhornyak, a researcher of folk art.

<p>&nbsp;</p>
<div style="display:flex; padding:0; margin:0;">
  <img src="https://github.com/user-attachments/assets/00584a58-581e-45f6-a85f-80ae89f96436" width="400" style="margin:0; padding:0;">
  <img src="https://github.com/user-attachments/assets/00584a58-581e-45f6-a85f-80ae89f96436" width="400" style="margin:0; padding:0;">
</div>
<p>&nbsp;</p>


In Ukraine, there is a well-known expression: “Vyshyvanka is the code of the nation.”
The vyshyvanka has always been a significant marker of one’s origin and identity — it encoded history, preserved it, and carried it into new generations. By looking at it, one could tell which region a family came from, what it was known for, and what values it embedded into its way of life. In recent years, this expression has gained even greater significance against the backdrop of the existential threat faced by my country.

Volodymyr Pidhornyak succeeded in deciphering these codes and translating their meanings into Cyrillic — the linguistic sign system used in the Ukrainian alphabet. Thanks to this, it becomes possible to create one’s own patterns and embed personal words and meanings into them; the language of ornaments becomes accessible and understandable.

<p>&nbsp;</p>
<div style="display:flex; padding:0; margin:0;">
  <img src="https://github.com/user-attachments/assets/f433ef6a-f312-46fc-b920-729ef714da7a" width="400" style="margin:0; padding:0;">
  <img src="https://github.com/user-attachments/assets/c309f699-5876-4de5-9cd1-edf1cdfd4a39" width="400" style="margin:0; padding:0;">
</div>


***

## My Workflow Plan

1. **Creating vector illustrations of the ornaments.**

2. **Integrating them into the code:**
   - Writing the algorithm for rendering them on the canvas  
   - Writing the algorithm for repetition and layering to form the ornament  
   - Generating the next ornament after pressing the Space key  

3. **Designing the page layout in Figma**
   - Transferring the layout into code  
   - Creating an interactive keyboard on the website
4. Implementing the layout and mechanics, building the website

***



## Getting Started



So the first thing I started doing was creating vector objects for the letters.
<p>&nbsp;</p>
<div style="display:flex; padding:0; margin:20px;">
  <img src="https://github.com/user-attachments/assets/832c59cc-fc2e-40db-86b6-0d1777d07498" width="1000" style="margin:0; padding:0;">
</div>
<p>&nbsp;</p>
To create this project, and after consulting with my professor, I chose to work in p5.js. At the beginning, I had no experience with coding at all, so I spent the first week watching tutorials and learning the basics of creative coding. Step by step, I started integrating the ornament-letters into the code, connecting them to the Cyrillic keyboard layout.

Each letter has two versions: a horizontal-vertical one and a diagonal one. I wanted to include both for the sake of variety, so I decided to add a Shift system — when Shift is pressed, the diagonal version is used.
<p>&nbsp;</p>


![gif2](https://github.com/user-attachments/assets/5bc24401-0117-4d1c-aeb1-e64c151eef2b)
https://editor.p5js.org/gaffa/full/iYKEFd4_L
<p>&nbsp;</p>



During the process and experiments, I came across a cluster of similar websites that were also dedicated to encoding with vyshyvanka patterns. At first, I was a bit disappointed that I wasn’t the first to combine coding algorithms with ornament. However, I soon noticed that these sites only worked as a code for a single, complete pattern, ignoring the usual sentence structure of language. I, on the other hand, wanted to create a full system for writing, where it would be possible to include a large number of sentences, using the patterns as a sort of cipher.

<p>&nbsp;</p>
<img width="985" height="525,6" alt="image" src="https://github.com/user-attachments/assets/835b00cb-f675-4295-a838-71d5513c335f" />

Текстова вишиванка - https://vyshyvka.ukrzen.in.ua/
<p>&nbsp;</p>
<img width="861" height="591" alt="image" src="https://github.com/user-attachments/assets/2217c2b8-9156-48ba-80b6-a13656f16d15" />

Ornament Name - https://ornament.name/creator

***
## Continuation of the work

Next, I started implementing the layering with a sideways offset.

![gif5](https://github.com/user-attachments/assets/735a73ba-0df3-406d-89f6-def6c921c592)

After that, I repeated each letter’s ornament four times so that it would spread out horizontally and vertically.

![gif6](https://github.com/user-attachments/assets/fbf223ec-b17d-4b67-83d0-4512e4235c3a)

The initial system was built.

***

## Creating the Layout
Next, I moved on to creating the template. I wanted it to be clear, simple, with a touch of retro and coding style. To achieve this, I focused on accent colors that work well together and a dark version of the site. 

<img width="921,6" height="518,4" alt="layout" src="https://github.com/user-attachments/assets/bda2faae-2e5e-4b09-a9c6-714cfa40264f" />


I divided the interface into zones and windows:

1. Information panel — containing the text and a short description of the project
1. Main window — where the ornament is created
1. Text input window
1. Interactive keyboard

I wanted to integrate the keyboard directly on the site for the convenience of users who don’t have a Cyrillic keyboard layout.


***
## Integrating the Layout

The first version looked like this:

https://github.com/user-attachments/assets/ad04f608-cd73-44f5-a375-da87efdf14fc

I ran into a problem where the ornament was a bit too large and it was impossible to see it completely. So, I decided to reduce the size of the ornament and add the ability to move it within the field using the mouse or the keyboard arrows, allowing the entire ornament to be seen.

https://github.com/user-attachments/assets/9462fe13-b213-46e9-8fe9-71ad056a9eaa

Next, I began refining the ornament creation, this time implementing horizontal generation.

https://github.com/user-attachments/assets/6252e015-7ee0-4413-98b3-3f026af2b7db

https://editor.p5js.org/gaffa/full/7Pjihn0qN

At this stage, the project is still in development and requires further refinement, but I am already satisfied with the results achieved so far.

***
## Goals for Improvement:

I would like to further refine several aspects of the project:

* Reduce the spacing between diagonally generated ornaments.
* Fix the interactive keyboard(problem with "?")
* Enable the input and display of longer text.

