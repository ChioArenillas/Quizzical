## FIGMA DISEÑO:

https://www.figma.com/design/t9gXbpF8w6b7owQB7n8REZ/Quizzical-App--Copy-?node-id=0-1&t=ScO4sfX0hoL7S3pb-1

# Ayuda:
https://scrimba.com/project-hints

# Trivia API generator:
https://opentdb.com/api_config.php

Aquí seleccionas lo que quieres que te devuelva la API, la cantidad de preguntas, tipo... y te genera la API

# Funcionalidades:
REACT
- Two screens (start & Questions)
- Pull 5 questions from OTDB API (Trivia API)
- When click "Check Answers" dale color a las respuestas correctas o incorrectas y cambia el botón a Play Again


# Extra:

# Hints:
- Use a library to decode the HTML Entries(
    https://www.npmjs.com/package/he#hedecodehtml-options
    https://www.npmjs.com/package/html-entities#user-content-decodetext-options
)
- Create a new array with all answers. Randomly insert the correct_answer into the array with the incorrect_andwers. Use google or ChatGPT for help on how to shuffle items in an array at random or how to insert an item randomly into an array.
- Limit answer choice to 1 and style selected answer: 
    Either track the selected answer index inside each question object
    Or use an HTML form w/ radio inputs using the same name attribute to automatically only allow one section (and check Google on how to style a radio input to look like a button)
