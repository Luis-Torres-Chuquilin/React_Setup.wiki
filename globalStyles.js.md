import { createGlobalStyle } from "styled-components";

const GlobalStyle = createGlobalStyle`

:root {
  --primary-color: #fe5303;

  --heading-font: "Playfair Display", sans-serif;

  --space-xs: 8px;
  --space-sm: 12px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 40px;
  --space-2xl: 74px;

  --font-size-md: 1.3rem;
  --font-sieze-title: clamp(1rem, 5vw, 2.5rem);

  --border-radius: 8px;

  --border-radius2: 16px;

  --background-color2: #f2f2f2 ;

  --font-color1: #222;;
  --font-color2: #828282;;

}

*{
    margin: 0;
    padding:0;
    box-sizing: border-box;
    font-family: 'Playfair Display', sans-serif;
    /* background: red; */

}

html, body {
    overflow-x: hidden;
    color: #222;

}

`;

export default GlobalStyle;
