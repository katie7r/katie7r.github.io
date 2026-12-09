---
title: "CV"
url: "/cv/"
---

<article class="cv">
  <!-- I opted to handle varying position for section elements the easy way instead of the right way; someday I'll just use flexbox the way it was intended. ¯\_(ツ)_/¯ -->

<section class="cv-side">

  <div class="cv-side-right">

  ## Contact

  - [{{< svg "icons/send.svg" >}} katie.linero@gmail.com](mailto:katie.linero@gmail.com)
  - [{{< svg "icons/github.svg" >}} github.com/katie7r](https://github.com/katie7r)
  - [{{< svg "icons/layout.svg" >}} k7r.me](https://k7r.me)
  - {{< svg "icons/map-pin.svg" >}} Austin, TX

  </div>

  <div class="cv-side-left">

  {{% cv-skills %}}

  </div>

  <div class="cv-edu">

  {{% cv-edu %}}

  </div>

</section>
<section class="cv-main">

  <!--
  <div class="cv-summary">

  {{% cv-summary %}}

  </div>
  -->

  {{% cv-exp %}}

</section>

<section class="cv-edu-end">

  {{% cv-edu %}}

</section>
</article>
