<div class="hero">
<img src="assets/logo.svg" alt="Astha logo" onerror="this.remove()">
<h1 class="glitch" data-t="HACKION">HACKION</h1>
<p>Deepanshu · AI-based Application Security · LLM Offensive Security</p>
</div>
<pre id="term">&gt; llm_redteam_lab</pre>
<h2>&gt; whoami</h2>
<p>B.Tech CSE graduate (2026) aiming for AI-based application security and penetration testing. At UpToSkills, I joined as a Web Manual Testing Intern and became Manual Testing Team Leader.</p>
<h2>&gt; ai_offensive --focus</h2>
<div class="grid">
<div class="card"><h3>🧠 Prompt Injection</h3>Testing how LLM apps can be tricked into ignoring their rules.</div>
<div class="card"><h3>🤖 AI-assisted Recon</h3>Using LLMs to sort and understand recon data faster.</div>
<div class="card"><h3>🛡️ OWASP LLM Top 10</h3>Studying the main risks in AI applications.</div>
</div>
<h2>&gt; ls projects/</h2>
<div class="grid">
<div class="card"><h3><a href="https://github.com/deepansh39/websentinel">WebSentinel</a></h3>OWASP ZAP platform with a Flask dashboard.</div>
<div class="card"><h3><a href="https://github.com/deepansh39/NetProbe">NetProbe</a></h3>Python network scanner.</div>
<div class="card"><h3><a href="https://github.com/deepansh39/soc-log-analyzer">SOC Log Analyzer</a></h3>Detects attacks in Linux logs.</div>
</div>
<h2>&gt; cat achievements.log</h2>
<p>🏆 Evil Trust CTF 2026: rank #10, team Brain Forage<br>🔥 TryHackMe: Top 2%</p>
<h2 id="writeups">&gt; ls writeups/</h2>
<div class="grid">
{% for post in site.posts %}
<div class="card">
<h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
{{ post.date | date: "%d %b %Y" }}
</div>
{% endfor %}
</div>
<h2>&gt; connect</h2>
<p><a href="https://github.com/deepansh39">GitHub</a> · <a href="https://medium.com/@deepanshuladwal29">Medium</a> · <a href="posts/hello-world.md">Articles</a></p>
