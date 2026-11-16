# FYP_2026_2027
Final Year IDAD Project repository by Solomiya Datskiv C00301892


# 09.11 - 15.11 Progress Report

The website has a short colour test, an easy to understand results page, and guides about colour vision.
The extension lets you open any image (a screenshot, a photo or artwork) and click on it to find the exact colour: HEX code, RGB values and the nearest colour name.

It is useful for people who find some colours hard to tell apart, and for designers who need an exact colour from a picture. IMPORTANT > For this project, nothing is uploaded or stored on a server and the tool never gives a medical diagnosis.

## What I have done so far, this week and previous
- Changed the extension idea. It used to read colours from a website's code, but many sites don't have tidy code. Now it reads colours directly from an image, so it works on anything.
- Made low to medium fidelity wireframes for the main website pages (below)
- Coded a few very simple website pages. They have no final styles yet. My focus to get the structure and navigation working
- Researched visual styles, fonts and an accessible colour palette for the final design

## Wireframes
These show the layout of each page. Not the final look, because I haven't finalized the visual identity yet.

![Low to Medium Fidelity Wireframes](DESIGN/Low_to_Medium_Fidelity_Wireframes.png)

## How will the image colours be read? (question answer)
Reading colours from an image has three separate jobs, so I plan to use a different tool for each:

1. **Finding the colour under the cursor:** the browser's built-in canvas. It can read the exact value of any pixel, so no library is needed.
2. **Analysing the image:** ImageMagick, the library suggested, in its WebAssembly version, which runs inside the browser. I will use it for things like finding the main colours in an image and measuring areas of similar colour.
3. **Colour maths:** a small colour library to convert colours and measure how different two colours are. I will write the colour vision simulation myself, because it is the core of the project.

To check that this is a good choice, I plan to compare ImageMagick with two lighter alternatives, Color Thief and node-vibrant, on about ten different images. I will compare speed, quality of the results, file size and etc.

## Problems so far
- ImageMagick is new to me, and I need to check how it runs inside a Chrome extension.
- Colours look different on different screens, which affects how reliable any colour test can be. So I will state this clearly on the website.

## Next steps
1. Build the extension version that opens an image and shows the colour under the cursor.
2. Run the comparison of ImageMagick and the alternatives.
3. Keep coding the website pages, then add the final styles.
4. Update the project documents to match the new extension idea.




# Reading Week Summary

## What I have done:
- Created the initial folder structure and starter files for the website.
- Changed the extension concept after feedback: it will now read colours from images (uploaded, dragged in or pasted) instead of relying on a website's CSS, so it works on any source and is also useful to designers. Researched and described this extension idea in my report.
- Researched visual references and styles for the visual identity, found legible fonts, created initial logo designs.
- Listed all elements and content for each website page in Website Page Description Document, updated the user journey and started the website wireframes.

## Barriers
- The original extension idea depended on websites having organised CSS, so I had to rethink it and do more research, the current barrier is to understand fully how to code the new version of extension.
- I haven't used ImageMagick before and I need to check how it runs inside a Manifest V3 extension (WebAssembly).
- Colours look different on different screens and affects how reliable the test can be, it's still a barrier.

## Questions
- If possible, feedback on the current design ideas and logo ideas
- What would be te best next steps before next meeting?
- What would be the best way do create this kind of extension from the coding perspective?

## Next steps
- Finish the wireframes and choose a logo direction.
- Update the proposal and documentation for the extension change.
- Build the first prototype
- Then explore ImageMagick more
  
![Project Screenshot](DESIGN/PROJECT_LOGO_IDEAS_AND_VARIATIONS.png)

![Project Screenshot](DESIGN/Homepage_wireframe.png)

![Project Screenshot](DESIGN/Test_page_wireframe.png)


![Project Screenshot](DESIGN/ColorSence_Color_and_Typography_Choices.png)
