# Hometask 1 Report

## Task 1 Report from different tools 

### Google Chrome Accessibility Audit

1. Each ARIA `role` supports a specific subset of `aria-*` attributes. Mismatching these invalidates the `aria-*` attributes
<img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207311562-cc831bf2-d8c6-4a21-87be-c5dc7b2561d3.png">

2. When a button doesn't have an accessible name, screen readers announce it as "button", making it unusable for users who rely on screen readers.
<img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207311607-6316940c-e26f-4aa0-819f-98041356bd82.png">

3. Labels ensure that form controls are announced properly by assistive technologies, like screen readers.
<img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207311657-77209ed2-a406-4585-af04-dd60042e4686.png">

4. Link text (and alternate text for images, when used as links) that is discernible, unique, and focusable improves the navigation experience for screen reader users
<img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207311687-6dd82e7d-2e8a-4d85-ae17-00021204f305.png">

5. Disabling zooming is problematic for users with low vision who rely on screen magnification to properly see the contents of a web page.
<img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207311735-bba69c70-61e1-4a49-a7f7-88eb2c208cdf.png">

6. Low-contrast text is difficult or impossible for many users to read.
<img width="314" alt="image" src="https://user-images.githubusercontent.com/45437538/207311766-aba3eadb-6f7a-4144-954a-04491d6585fe.png">

7. Screen readers have a specific way of announcing lists. Ensuring proper list structure aids screen reader output.
<img width="314" alt="image" src="https://user-images.githubusercontent.com/45437538/207311810-024a4e08-631b-4ef0-ae80-d6c094616cca.png">

### Accessebility Cheker

**List of issues**
 
<img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207311984-16b7cdf6-f976-4170-a74d-e85e2e3fb4f1.png">

<img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207312007-622584df-ab98-4f89-9a87-2f56960942d0.png">

1. Link without a text alternative - each <a> tag
2. Button without a text alternative - each <button> tag f.e.: Button.slider-arrow.slider-arrow--prev
3. Page zoom is restricted - The viewport element on this page prevents users from zooming in or scaling text content.
4. Text not included in an ARIA landmark - f.e.: <div class="hero-banner__heading">Jumpstart ... </div>
5. Container element is empty - some of the tags are empty inside, f.e: <ul class="chosen-results"></ul>
6. Color contrast is not sufficient - for some elements, contrast is less than 4.5:1 f.e.: <div class="menu-control__toggle>EN</div> element has contrast 1.83: 1
7. Line height is below minimum value - The line-height for paragraphs should be at least 1.5 times the font size.
8. Font size is fixed - font-size use px unit instead em/rem
9. Form field is not labeled - Every form element should have a descriptive text label.
10. Line height is fixed - line-height use px unit instead em/rem



### Wave

1. <img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207312064-f267ccfe-42f5-4fae-af6c-2ecef19c183c.png">

### Summary

In my opinion, all three tools gave us a list of existing problems for our site in varying degrees, but the most important and main problems were highlighted in all three audits


## Task 2 Work with VoiceOver

1. links

<img width="200" alt="image" src="https://user-images.githubusercontent.com/45437538/207312329-6118e0e3-6049-4aa0-ac54-9c9b97c87d33.png">
<img width="200" alt="image" src="https://user-images.githubusercontent.com/45437538/207312341-efe99e7b-6099-4818-9e2e-a9c39061da20.png">

2. headings

<img width="225" alt="image" src="https://user-images.githubusercontent.com/45437538/207312415-d41e3879-be7e-4092-abf3-e8b8364b1015.png">

3. form elements

<img width="225" alt="image" src="https://user-images.githubusercontent.com/45437538/207312451-df28f58c-9895-4301-b7e6-8c2f965781b6.png">

4. landmarks

<img width="202" alt="image" src="https://user-images.githubusercontent.com/45437538/207312566-7f5f487d-7ba1-4826-9793-a3f055dae3c1.png">


## Task 3 Work with contrast - Color Contrast Analyzer

<img width="468" alt="image" src="https://user-images.githubusercontent.com/45437538/207312878-98c678d4-b762-4ac0-8bcb-9ec980c98294.png">

List of contrast issues:
1. As a general result we can see that the long list of elements has bad contrast and doesn't highlighted because has contrast ratio less then 4.5:1
2. Bad contrast for the h1 title as we have additional animated elements (snowflakes)
3. Bad readable selection title “Find your training” as it used so light gray color
4. Bad readable cart title and language options
<img width="340" alt="image" src="https://user-images.githubusercontent.com/45437538/207313131-9d687a17-bb5d-4c2a-8c69-01a06e3f28d3.png">










