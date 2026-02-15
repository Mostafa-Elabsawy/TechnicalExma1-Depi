1- Explain :has() pseudo-class.
Answer:
:has() is a CSS pseudo-class used to select elements that contain specific child elements.
For ex: section:has(div, h1, button.btn) selects every section that contains a div or h1 or button with class btn.
It can be combined with combinators like +, >, or ~
Nested is invalid :has(:has()) is not supported
It can affect performance, it reevaluates on every DOM changes

---------------------------------------------------------------------------------------------------

2- What is CSS aspect-ratio property?
Answer:
CSS property that defines the ratio between width and height in order.
For ex: aspect-ratio = 2 / 1 (width is double the value of the height)
aspect-ratio = 0.5 (height double value of the width, often can be single value represent (width/height) value)

---------------------------------------------------------------------------------------------------

3- How would you optimize CSS for performance?
Answer:
stop duplicating the same class and code.
stop overwriting classes unnecessarily.
avoid using @import in css.
Use the minified version of CSS files.
Avoid using excessive pseudo-classes like :nth-child, :is(), :where(), :has().
Avoid excessive animations, transform.
Avoid using properties that keep reevaluating with slight changes, like calc().

---------------------------------------------------------------------------------------------------

4- What are CSS Custom Properties (Variables) and their advantages over Sass variables?
Answer:
in these cases Sass variables are static but css variables
can be changed using JavaScript.
If a parent element changes the value of a variable, all children will inherit the updated value,

---------------------------------------------------------------------------------------------------

5- If the width of the container is 500 pixels, what would the width of the three
Answer:
columns be in this layout?
50px 150px 300px

---------------------------------------------------------------------------------------------------

7- What is the purpose of the CSS clamp() function?
Answer:
clamp() function is used to create responsive designs. It takes three parameters:
clamp(min-value , preferred-value, max-value)
most of the time, the min and max values are fixed, while the preferred value is dynamic, using units like rem, em, vw, or vh.
for ex: => font-size: clamp(16px, 2vw, 24px);

---------------------------------------------------------------------------------------------------

8- In the context of CSS performance, what is 'Layout Thrashing'?
Answer:
JavaScript reads and writes layout-related properties (hight , width , margin , padding ) repeatedly, which lead the browser to recalculate styles and reflow the layout over and over in a short time. This can decrease performance.

---------------------------------------------------------------------------------------------------

9- What is the best way to code three
Answer:
radio button is best choice
<input type="radio" name="choices"  value="choice_1">
<input type="radio" name="choices"  value="choice_2">
<input type="radio" name="choices"  value="choice_3">

---------------------------------------------------------------------------------------------------

10- Using the :nth-child pseudo-class, what would be the most efficient
way to style every third item in a list, no matter how many items are
present, starting with item 2?
Answer:
li:nth-child(3n+2)
ul li:nth-child(xn+y) that will be formula to solve it x = step , y = starting chield
in the question asked to select third item starting from 2 if start styling from element 2 then 5 and so on
answer=ul li:nth-child(3n+2){/style/} step =3 ,start=2
if u mean start counting so li2 , li3 , li4(start style) then
answer = ul li:nth-child(3n+4){/style/}