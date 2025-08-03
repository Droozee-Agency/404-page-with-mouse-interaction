# 🌌 Lost in the Ether - An Interactive 404 Page

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Made with Love](https://img.shields.io/badge/Made%20with-Love-red.svg)](https://github.com/)

Ever felt that 404 pages are a digital dead-end? **Not anymore.** "Lost in the Ether" transforms a moment of error into a moment of wonder. This isn't just a "Page Not Found" screen; it's a stunning, interactive digital experience designed to captivate your users, even when they're lost.

![Live Preview of the 404 Page](Screenshot.png)
*(Note: This is a placeholder GIF. You can replace it with a screen recording of your actual page.)*

---

## ✨ Features

* **Interactive Particle Network:** A beautiful, animated background of particles that subtly react to the user's mouse movements, creating a sense of depth and interactivity.
* **Sleek Glassmorphism UI:** A modern, frosted-glass effect on the central panel that makes the content feel like it's floating in a digital space.
* **Stunning Dark Theme:** A sophisticated dark background that makes the vibrant, glowing elements pop.
* **Fully Responsive:** Looks gorgeous on any device, from a wide desktop monitor to a mobile phone.
* **Pure Vanilla JS:** No heavy frameworks or dependencies. Just lightweight, performant JavaScript.
* **Easy to Customize:** Cleanly written with comments, making it simple to change colors, text, and particle effects to match your brand.

---

## 🛠️ Tech Stack

This project is built with a focus on performance and simplicity, using only web standards.

* **HTML5:** For the core structure.
* **Tailwind CSS:** For rapid, utility-first styling.
* **Vanilla JavaScript:** For the interactive particle animation logic.

---

## 🚀 Installation

Getting this page up and running is as simple as it gets.

1.  **Download:** Clone or download this repository.
    ```bash
    git clone [https://github.com/Droozee-Agency/404-page-with-mouse-interaction.git](https://github.com/Droozee-Agency/404-page-with-mouse-interaction.git)
    ```
2.  **Integrate:** Copy the `404.html` file (or its content) into your project.
3.  **Configure:** Set up your web server to serve this file for any 404 errors. The method for this varies depending on your server (Apache, Nginx, Vercel, etc.).

And that's it! Your users will now be treated to a much more pleasant "not found" experience.

---

## 🎨 Customization

Want to make it your own? Here’s how:

* **Text:** All text content is directly in the HTML. Just open the file and edit the `<h1>`, `<h2>`, and `<p>` tags.
* **Colors:**
    * **Background & Text:** Easily change colors using Tailwind's utility classes (e.g., `bg-slate-900`, `text-sky-300`).
    * **Particles & Lines:** Modify the RGBA color values within the `<script>` tag in the `draw()` and `connect()` functions.
* **Particle Effects:**
    * Adjust `numberOfParticles` in the `init()` function to make the canvas more or less dense.
    * Tweak the `directionX`, `directionY`, and `size` variables for different animation styles.

---

## 🌟 Showcase

Are you using this 404 page in your project? We'd love to see it! Feel free to open a Pull Request to add your project to a showcase section here.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  Made with ✨ and a bit of stardust.
</p>

