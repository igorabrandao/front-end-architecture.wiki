# Style Customization[](#html-structure)

### SCSS Folder Structure

\- manages all scss files in scss/ folder and it also allows users to add their own scss files inside this folder.

*   scss
    *   partials/...
        *   menu/...
        *   ngx-scss/...
        *   other/...
        *   pages/...
        *   responsive/...
        *   tables/...
        *   theme-elements/...
        *   widget-dashboard/...
        *   \_custom.scss
        *   \_dark.scss
        *   \_general.scss
        *   \_generic.scss
        *   \_mixins.scss
        *   \_variables.scss
    *   themify-icons/...
    *   animation.scss
    *   pages.scss
    *   style.scss
    *   widget.scss

### Explanation

**1) bootstrap base css**

bootstrap 4 scss includes from **'~bootstrap/scss/bootstrap'**

**2) core main css**

includes from **partials/** directory

**3) used fonts**

used from **themify-icons** and **assets/icons**

**4) mixins**

contain colors, buttons, shadows, typography and utilities mixins

**5) \_custom.scss**

custom style for particular elements or cards.