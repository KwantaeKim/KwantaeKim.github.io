---
layout: research
# hero_height: is-large
show_sidebar: false
hero_image: /img/research/hero_image.png
# hero_shaded: true
menubar_toc: true
---

<style>
/* TOC */
.contents {position: sticky; top: 10%;}
#-oscar {visibility: hidden; height: 0; overflow: hidden;}
#-holistic {visibility: hidden; height: 0; overflow: hidden;}
#-mieli {visibility: hidden; height: 0; overflow: hidden;}
#-bl-spin {visibility: hidden; height: 0; overflow: hidden;}
#-analog {visibility: hidden; height: 0; overflow: hidden;}
#-agentic {visibility: hidden; height: 0; overflow: hidden;}

/* A project figure that is a page of its own, shown in a frame. The script under the frame sets its height. */
.proj-frame {display: block; width: 100%; aspect-ratio: 16 / 9; border: none;}
</style>
<script src="https://kit.fontawesome.com/46ff08c48c.js" crossorigin="anonymous"></script>
<link href="./../emoji.css" rel="stylesheet" type='text/css'>

## <i class="fa-solid fa-star" style="color: #d4a017;"></i> Vision

The rapid advancement of <i class="fa-solid fa-wifi"></i> <b>Internet-of-Things (IoT)</b> sensor platform has been penetrating all corners of our lives, presenting unprecedented levels of demands for power efficiency, computation latency, task complexity, and form factors. The next evolutionary phase of IoT platform will be realized with the following four key features toward further enriching our daily lives: <b>Tiny</b>, <b>Sensory</b>, <b>Intelligent</b>, and <b>Wireless</b>.
<br>

<b>TSirc Group</b> aims to <i>Democratize</i> these features of IoT platform, envisioning a future where everyone can enjoy the benefits. To arrive at this goal, the <b><i class="fa-solid fa-microchip fa-lg" style="color: black;"></i> Integrated Circuit (IC)</b> designers will need to develop highly integrated <b>System-on-Chips (SoCs)</b> that operate efficiently within constrained energy sources and silicon area.

<br><br><br><br><br>

## <i class="fa-solid fa-tower-cell" style="color: #a54e07;"></i> OSCAR

<center>
<iframe class="proj-frame" id="oscar-frame" src="{{ site.base_url }}/assets/projects/OSCAR_Overview.html" aria-label="OSCAR: Open-Source AI-Driven PA-DPD with Computing-In-Memory Acceleration for Energy-Efficient 6G FR3 Wideband Transmitters"></iframe>
</center>

<script>
/* The frame is made as tall as the page in it: the figure, the collaborators and the table of the papers. */
(function () {
  var frame = document.getElementById('oscar-frame');
  function fit() {
    var doc = frame.contentDocument;
    if (!doc || !doc.querySelector('.proj-fig')) return;
    doc.documentElement.style.overflow = 'hidden';
    frame.style.aspectRatio = 'auto';
    frame.style.height = Math.ceil(doc.body.getBoundingClientRect().height) + 'px';
  }
  frame.addEventListener('load', function () {
    fit();
    if (window.ResizeObserver && frame.contentDocument) new ResizeObserver(fit).observe(frame.contentDocument.body);
  });
  window.addEventListener('resize', fit);
  fit();
})();
</script>

<br><br><br><br><br>

## <i class="fa-solid fa-microphone-lines" style="color: #1c8a82;"></i> HolistIC

<center>
<iframe class="proj-frame" id="holistic-frame" src="{{ site.base_url }}/assets/projects/HolistIC_Overview.html" aria-label="HolistIC: Analog-Digital-Algorithm Co-Optimized System-on-Chip for Intelligent Audio IoT Sensors"></iframe>
</center>

<script>
/* The frame is made as tall as the page in it: the figure, the collaborators and the table of the papers. */
(function () {
  var frame = document.getElementById('holistic-frame');
  function fit() {
    var doc = frame.contentDocument;
    if (!doc || !doc.querySelector('.proj-fig')) return;
    doc.documentElement.style.overflow = 'hidden';
    frame.style.aspectRatio = 'auto';
    frame.style.height = Math.ceil(doc.body.getBoundingClientRect().height) + 'px';
  }
  frame.addEventListener('load', function () {
    fit();
    if (window.ResizeObserver && frame.contentDocument) new ResizeObserver(fit).observe(frame.contentDocument.body);
  });
  window.addEventListener('resize', fit);
  fit();
})();
</script>

<br><br><br><br><br>

## <i class="fa-solid fa-brain" style="color: #265ad7;"></i> MIELi

<center>
<iframe class="proj-frame" id="mieli-frame" src="{{ site.base_url }}/assets/projects/MIELi_Overview.html" aria-label="MIELi: Energy-Efficient Neural Networks for Miniaturized On-Device Intelligence"></iframe>
</center>

<script>
/* The frame is made as tall as the page in it: the figure, the collaborators and the table of the papers. */
(function () {
  var frame = document.getElementById('mieli-frame');
  function fit() {
    var doc = frame.contentDocument;
    if (!doc || !doc.querySelector('.proj-fig')) return;
    doc.documentElement.style.overflow = 'hidden';
    frame.style.aspectRatio = 'auto';
    frame.style.height = Math.ceil(doc.body.getBoundingClientRect().height) + 'px';
  }
  frame.addEventListener('load', function () {
    fit();
    if (window.ResizeObserver && frame.contentDocument) new ResizeObserver(fit).observe(frame.contentDocument.body);
  });
  window.addEventListener('resize', fit);
  fit();
})();
</script>

<br><br><br><br><br>

## <i class="fa-solid fa-leaf" style="color: #f28c28;"></i> BL-SPIN

<center>
<iframe class="proj-frame" id="blspin-frame" src="{{ site.base_url }}/assets/projects/BL-SPIN_Overview.html" aria-label="BL-SPIN: Battery-less Sustainable Printed IoT Nodes"></iframe>
</center>

<script>
/* The frame is made as tall as the page in it: the figure and the table of the papers. */
(function () {
  var frame = document.getElementById('blspin-frame');
  function fit() {
    var doc = frame.contentDocument;
    if (!doc || !doc.querySelector('.proj-fig')) return;
    doc.documentElement.style.overflow = 'hidden';
    frame.style.aspectRatio = 'auto';
    frame.style.height = Math.ceil(doc.body.getBoundingClientRect().height) + 'px';
  }
  frame.addEventListener('load', function () {
    fit();
    if (window.ResizeObserver && frame.contentDocument) new ResizeObserver(fit).observe(frame.contentDocument.body);
  });
  window.addEventListener('resize', fit);
  fit();
})();
</script>

<br><br><br><br><br>

## <i class="fa-solid fa-wave-square" style="color: #d9530a;"></i> Analog

<center>
<iframe class="proj-frame" id="analog-frame" src="{{ site.base_url }}/assets/projects/Analog_Overview.html" aria-label="Analog: Ultra-Low-Power Analog Building Blocks for Sensor Interfaces"></iframe>
</center>

<script>
/* The frame is made as tall as the page in it: the figure, the collaborators and the table of the papers. */
(function () {
  var frame = document.getElementById('analog-frame');
  function fit() {
    var doc = frame.contentDocument;
    if (!doc || !doc.querySelector('.proj-fig')) return;
    doc.documentElement.style.overflow = 'hidden';
    frame.style.aspectRatio = 'auto';
    frame.style.height = Math.ceil(doc.body.getBoundingClientRect().height) + 'px';
  }
  frame.addEventListener('load', function () {
    fit();
    if (window.ResizeObserver && frame.contentDocument) new ResizeObserver(fit).observe(frame.contentDocument.body);
  });
  window.addEventListener('resize', fit);
  fit();
})();
</script>

<br><br><br><br><br>

## <i class="fa-solid fa-wand-magic-sparkles" style="color: #265ad7;"></i> Agentic

<center>
<iframe class="proj-frame" id="agentic-frame" src="{{ site.base_url }}/assets/projects/Agentic_Overview.html" aria-label="Agentic: Open-Source Coding-Agent Tools for Analog Circuit Design"></iframe>
</center>

<script>
/* The frame is made as tall as the page in it: the figure and the table of the tools. */
(function () {
  var frame = document.getElementById('agentic-frame');
  function fit() {
    var doc = frame.contentDocument;
    if (!doc || !doc.querySelector('.proj-fig')) return;
    doc.documentElement.style.overflow = 'hidden';
    frame.style.aspectRatio = 'auto';
    frame.style.height = Math.ceil(doc.body.getBoundingClientRect().height) + 'px';
  }
  frame.addEventListener('load', function () {
    fit();
    if (window.ResizeObserver && frame.contentDocument) new ResizeObserver(fit).observe(frame.contentDocument.body);
  });
  window.addEventListener('resize', fit);
  fit();
})();
</script>

<br><br><br><br><br>

<!-- ## <i class="fa-solid fa-hand-holding-dollar"></i> Approved Grants -->

## <i class="fa-solid fa-users"></i> Partners

<!-- Map + partner panel are driven by _data/partners.yml -->
<iframe src="{{ site.base_url }}/worldmap.html" width="100%" height="920"
        style="border: none;"></iframe>
