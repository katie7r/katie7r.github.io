---
title: "CV"
url: "/cv/"
---

<article class="cv">
  <!-- I opted to handle varying position for section elements the easy way instead of the right way; someday I'll just use flexbox the way it was intended. ¯\_(ツ)_/¯ -->

<!-- <section class="cv-intro">

  <div class="cv-contact">

  - [{{< svg "icons/send.svg" >}} katie.linero@gmail.com](mailto:katie.linero@gmail.com)
  - [{{< svg "icons/github.svg" >}} github.com/katie7r](https://github.com/katie7r)
  - [{{< svg "icons/layout.svg" >}} k7r.me](https://k7r.me)
  - {{< svg "icons/map-pin.svg" >}} Austin, TX

  </div>

  <div class="cv-summary">

  <div class="cv-contact-compact">

  - [{{< svg "icons/send.svg" >}} katie.linero@gmail.com](mailto:katie.linero@gmail.com)
  - [{{< svg "icons/github.svg" >}} github.com/katie7r](https://github.com/katie7r)
  - {{< svg "icons/map-pin.svg" >}} Austin, TX
  - [{{< svg "icons/layout.svg" >}} k7r.me](https://k7r.me)

  </div>

  Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

  </div>

</section> -->
<section class="cv-main">

  <div class="cv-side">

  <!-- tmp til summary -->
  <div class="cv-contact">

  ## Contact

  - [{{< svg "icons/send.svg" >}} katie.linero@gmail.com](mailto:katie.linero@gmail.com)
  - [{{< svg "icons/github.svg" >}} github.com/katie7r](https://github.com/katie7r)
  - [{{< svg "icons/layout.svg" >}} k7r.me](https://k7r.me)
  - {{< svg "icons/map-pin.svg" >}} Austin, TX

  </div>

  <div class="cv-skills">

  {{% cv-skills %}}

  </div>

  <div class="cv-edu">

  {{% cv-edu %}}

  </div>
  </div>

  <div class="cv-exp">

  {{% cv-exp %}}

  </div>

</section>
<section class="cv-edu-end">

  {{% cv-edu %}}

</section>
</article>
