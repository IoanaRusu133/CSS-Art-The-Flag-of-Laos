# CSS Flag Project - Laos

**Part of the Full-Stack Web Developer Course Curriculum**

A pure CSS implementation of the Flag of Laos, created as a challenge to practice **CSS Selectors**, **Specificity**, and **Box Model positioning** without modifying the underlying HTML structure.



## 🎯 Project Objective
The goal was to recreate the flag using a predefined HTML snippet provided in the course. The challenge required:
* Navigating nested `<div>` and `<p>` tags using advanced selectors (e.g., `.flag > div > div p`).
* Positioning a circular element (the moon) centered within a horizontal stripe.
* Managing dimensions ($900\text{px} \times 600\text{px}$) and colors accurately based on the official design.

## 🛠️ Technical Breakdown
* **The Canvas:** A `.flag` container set to $900 \times 600$ pixels with a red background.
* **The Blue Stripe:** Created by targeting the middle `div` to take up 50% of the flag's height ($300\text{px}$).
* **The White Moon:** Achieved by styling a `<p>` tag with `border-radius: 100%` and using `position: relative` to center it.
* **Specificity:** Leveraged combined selectors to ensure styles applied to the correct text elements without using additional classes or IDs.
