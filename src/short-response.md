# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:**

The difference is that a **flex container** is the parent **element** that holds **flex items**. In order to make an element a flex container, we have to apply the **CSS** property `display: flex` to that element.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:**

The **main axis** is the main direction in which the **flex items** are laid out, by default it runs from left to right as a row. The **cross axis** runs perpendicular to the main axis and by default will be going top to bottom. `justify-content` aligns items according to the main axis, and `align-items` aligns item according to the cross axis.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:**

I would use **Flexbox** if I was trying to make a 1 directional container, be it horizontal or vertical like a navigation bar, and I would use a **Grid** if I wanted to make a 2 directional container, so using both rows and columns at the same time.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:**

In **CSS Grid** a `fr` represents a fractional unit, having 3 `1fr` would be the same as having 3 '⅓'. `grid-template-columns: 1fr 2fr 1fr` would create 3 **columns** where the first one takes 25% of the available space, the seconde one takes 50% of the available space, and the last one takes 25% of the available space.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:**

**Media queries** allow the use of **CSS** rules based on a device's screen size, this is important for **responsive web design** because websites can adapt their content and layout depending on the device it is being viewed on.

An example of a media query that applies styles for screens 768px and wider:

```css
@media (min-width: 768px) {
  #product-grid {
    grid-template-columns: 1fr 1fr;
  }
}
```

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:**

A **mobile-first design** is to build and design your websites for the smallest screens first and then, use **media queries** to enhance the experience for bigger screens. Some of the benefits would be better performance on smaller devices and it is easier to add features as we scale in size, instead of removing stuff in a **desktop-first design**.
