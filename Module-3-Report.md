# Report and project revisions
## Tasks
  * Spacing, Containers and Layout.
  * Home Page Wireframe of Outback Nursery.
## Feedback
### Colours Page
  * Primary Text Colours" in plural likely refers to a primary palette of colors designated for text throughout the website.
  * For each, perform a contrast ratio with 'text-primary', which is likely interpreted as the 'c-bg-primary-text' class, given there's no explicit 'text-primary', and claim that all contrast with the text-primary pass, but contrast checkers show they do not, including the primary text on the primary background.
  * Testing the Subheading color with the Primary text color is unusual because these text colors are typically not used together on the same background, reducing practical scenarios where such a contrast check would be necessary.
  * The background class for primary text likely aims to apply a background color related to the primary text color for visual distinction, but it should be applied to elements surrounding the text rather than directly to the text for clarity.
  * For the mobile view the container is random at some width, at some space it is very narrow and has white space.
### Mobile navbar 
  * It appears only to have the links for the top nav and does not have a background, so it cannot be distinguished from the page content.
  * In mobile navbar logo does not go to the Home Page.
  * The active state is blue, which is not mentioned in the palette.
### Typography
  * Add Vertical spacing
  * Provided utility class name but it does not have grouped class names which can be grabbed only once that is needed for each font. 
  * Colours for subheadings and buttons have colors but if there is only h1 and body text.
### Spacing
  * It has a margin but no padding.
  * Content is not centered.
### Containers
  * Totally different style from the rest of the site
### Code
  * Not using BEM for navbars
  * CSS is not formatted correctly, Media Query is placed randomly.
  * Missing BEM and Name Spacing Throughout.
  * Git commits are too long.
  * Git commit is not formatted correctly.
### Wireframes
  * Delivery hours are missing.
  * change the product list view.
  * Accordian is not used.
  * Move introduction to hero section.
## Revisions
**Colours Page**
* I have updated the color variable's name.

![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/ae0a3b67-9771-4271-b554-b3eaf5e0bebc)

* Change the Primary Text and Background Color and run the contrast ratio it shows pass.

![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/dd13660b-3397-4dde-9498-2aa3d6fa6337)

* Removed Subheading Color because it won't be used in the website and also removed the bg class for primary text, and also updated Media query for mobile view due to which the space between containers on left and right will be equal and the container is in the center as we add the colors it will adjust its height.

![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/47639413-dbe2-4a23-bc59-e71d5fb8ff73)

**Mobile Nav Bar**
* For the Mobile, I have added a background color for the navbar from which it can be determined separately (but I have also applied background color in the last assignment. 

![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/4348e295-ec97-440c-9fd7-e9a09a590f2e)

* Added active state to the logo from which by clicking on the logo it will go to the home page.

![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/8d22972f-60b5-4eb2-b7de-c1294d92e4cc)

* Change the active state which is mentioned in the color palette.

`--color-active: #ff5722;/* Deep orange color for active */`

use

`  border-bottom: 1px solid var(--color-active);`

**Typograpgy**

* Added Vertical Padding

![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/b6eb42c6-05fc-4fd6-bee6-ed2e9463eced)

* I have grouped the utility class which can be easily used for both fonts.

![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/bdbd5b70-8867-40e3-bd23-cb15ef254aa6)

**Spacing**

* Margin was there which was displayed in table format but I have added Padding also in table format.
![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/824726c6-340c-47e2-90a5-079b3e5c379a)

* Made all content aligned in the center.

**Containers**

* I have made a completely new container page which has uses, class names, and CSS properties of Flex containers and Grid containers and also added the example of a Full-width container example

![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/fc0ecdf5-2e3a-4c9d-b41e-b7e9e572ea1c) 
![image](https://github.com/nic-dgl309-2024WI/design-system-Hardikvaghasiya/assets/58773340/16239b42-6f96-4ac5-adb1-8e600c6c697b)

**Code**
* I have used BEM for navbar previously which were not used, and CSS was not organised properly for that I have moved Mediq auery to bottom of the CSS to clean the CSS code.
* Used BEM and Namespacing.

**Wireframes**

* I have added delivery hours section in Accordian which can be easily accessible and I will be using accordion for announcement section by which home page will be clean and simple.
* For the product list earlier i have used carousel which is now update by the list of containers which will display all the products in one screen.
* I have made change in Gifts section in which i have created a form for gifts by which user can easily send email to nursery inside the website rather than leaving the page and opening the gmail which will save the users time.
* The Introduction has been added to hero section.

## Reflection
I have learn about how to use spacing and containers and also the wireframe is most important before creating the actual design, and by looking to wireframe you can understand how the website will work and look like, all the things was cleared by instructor during the presentation and the overall experience was good as we got deep knowledge of spacing and containers.



