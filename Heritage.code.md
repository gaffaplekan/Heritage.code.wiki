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
## Continuation of the work:

Next, I started implementing the layering with a sideways offset.
<p>&nbsp;</p>
![gif5](https://github.com/user-attachments/assets/07cc39c6-92ba-45b6-b4d0-c30b9bb46b19)
<p>&nbsp;</p>
After that, I repeated each letter’s ornament four times so that it would spread out horizontally and vertically.
<p>&nbsp;</p>
![gif6](https://github.com/user-attachments/assets/f4e0a97e-3dab-43a7-8906-4df0a629d320)

