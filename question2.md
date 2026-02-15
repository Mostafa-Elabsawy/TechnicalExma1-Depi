Question 2
img1:
<picture>
    <source srcset="image1.jpg" media="(min-width: 1000px)" />
    <source srcset="image2.jpg" media="(min-width: 750px)" />
    <img src="image3.jpg" />
</picture>
Answer:
this code load the image based on viewport of the browser if vw>=1000 img1 will load
if vw>=750px img2 will load , otherwise it will load img3
responsive image changing based on vw

---------------------------------------------------------------------------------------------------
img2:
<style>
.example {
    margin-left: calc(5% + 5px);
}
</style>
Answer:
 it will take 5% of the parent container width + 5px for adding margin to the left

---------------------------------------------------------------------------------------------------
img3:
<table>
    <tr>
        <th scope="row">Header</th>
        <td>10</td>
        <td>18</td>
    </tr>
</table>
Answer:
This code defines a header for the entire row, so screen readers know what the numbers in that row represent.