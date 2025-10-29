<!doctype html>


<div class="grid">
<main>
<div class="card">
<div class="section-title">About me</div>
<p>Hello! I'm <strong>Sezerano Igor</strong>, a web developer who enjoys building responsive websites and delightful user experiences. I focus on clean code, performance, and accessibility. Experienced with HTML, CSS, and JavaScript.</p>
</div>


<div class="card" style="margin-top:12px">
<div class="section-title">Projects</div>
<div class="projects">
<div class="project">
<h4>Personal Blog</h4>
<p class="muted">A minimal blog template with markdown support and responsive layout.</p>
</div>
<div class="project">
<h4>Landing Page</h4>
<p class="muted">A modern, conversion-focused landing page with animations and forms.</p>
</div>
<div class="project">
<h4>Portfolio Site</h4>
<p class="muted">This very portfolio — single-file, clean design, and easy to customize.</p>
</div>
</div>
</div>


<div class="card" style="margin-top:12px" id="contact">
<div class="section-title">Contact</div>
<p>If you'd like to work together, reach out at <strong>sezerano@example.com</strong> or connect on LinkedIn.</p>
</div>
</main>


<aside>
<div class="card">
<div class="section-title">Skills</div>
<div class="skills">
<div class="skill">HTML</div>
<div class="skill">CSS</div>
<div class="skill">JavaScript</div>
<div class="skill">Responsive Design</div>
<div class="skill">Accessibility</div>
<div class="skill">Git</div>
</div>
</div>


<div class="card" style="margin-top:12px">
<div class="section-title">Education</div>
<p class="muted">B.Sc. in Computer Science — (Your University)</p>
</div>


<div class="card" style="margin-top:12px">
<div class="section-title">Social</div>
<p><a href="#" style="color:var(--accent);text-decoration:none">LinkedIn</a> · <a href="#" style="color:var(--accent);text-decoration:none">GitHub</a></p>
</div>
</aside>
</div>


<footer>
<div>© <span id="year"></span> Sezerano Igor</div>
<div style="opacity:0.9">Built with ❤️ · Single-file HTML/CSS</div>
</footer>
</div>


<script>
document.getElementById('year').textContent = new Date().getFullYear();
</script>
</body>
</html>
