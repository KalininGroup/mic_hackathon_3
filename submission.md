---
layout: page
title: Hackathon Submissions
menu_title: Submissions
menu_icon: cloud-upload
permalink: /submissions/
published: true
---

<style>
  .submission-panel {
    background: #f8fafc;
    border: 1px solid #e2e8f0;
    border-top: 5px solid #ff8200;
    border-radius: 12px;
    padding: 2rem;
    margin: 1.5rem 0 2.5rem 0;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
    font-family: inherit;
    color: #1e293b;
  }

  .submission-panel-title {
    font-size: clamp(1.85rem, 4vw, 2.75rem);
    font-weight: 800;
    margin: 0 0 1.25rem 0;
    line-height: 1.15;
    color: #0f172a;
    text-align: center;
  }

  .countdown-box {
    background: #0f172a;
    color: #ffffff;
    border-radius: 10px;
    padding: 1.25rem 1rem;
    margin-bottom: 1.75rem;
    text-align: center;
  }

  .countdown-label {
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #94a3b8;
    margin-bottom: 0.5rem;
    font-weight: 600;
  }

  .countdown-timer {
    display: flex;
    justify-content: center;
    gap: 0.75rem;
    flex-wrap: wrap;
  }

  .countdown-unit {
    background: #1e293b;
    border-radius: 8px;
    padding: 0.6rem 0.9rem;
    min-width: 72px;
  }

  .countdown-num {
    display: block;
    font-size: 1.85rem;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    line-height: 1.1;
    color: #ff8200;
  }

  .countdown-text {
    display: block;
    font-size: 0.72rem;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: #cbd5e1;
    margin-top: 0.25rem;
  }

  .submission-deadline-note {
    margin-top: 0.75rem;
    font-size: 0.92rem;
    color: #e2e8f0;
  }

  .submission-rules p {
    margin: 0 0 0.85rem 0;
    line-height: 1.6;
  }

  .submission-rules ul {
    margin: 0.5rem 0 0 1.25rem;
    padding: 0;
    line-height: 1.6;
  }

  .submission-rules li {
    margin-bottom: 0.5rem;
  }
</style>

<div class="submission-panel">
  <h1 class="submission-panel-title">Project Submission</h1>

  <div class="countdown-box">
    <div class="countdown-label">Time Remaining Until Deadline</div>
    <div class="countdown-timer" id="submission-countdown">
      <div class="countdown-unit">
        <span class="countdown-num" id="cd-days">00</span>
        <span class="countdown-text">Days</span>
      </div>
      <div class="countdown-unit">
        <span class="countdown-num" id="cd-hours">00</span>
        <span class="countdown-text">Hours</span>
      </div>
      <div class="countdown-unit">
        <span class="countdown-num" id="cd-mins">00</span>
        <span class="countdown-text">Minutes</span>
      </div>
      <div class="countdown-unit">
        <span class="countdown-num" id="cd-secs">00</span>
        <span class="countdown-text">Seconds</span>
      </div>
    </div>
    <div class="submission-deadline-note">
      <strong>Deadline:</strong> December 17, 2026, at 11:59 PM EST
    </div>
  </div>

  <div class="submission-rules">
    <p><strong>Submit one form per team per challenge.</strong></p>
    <p>
      Teams may develop multiple solutions for a challenge, but all solutions must be included in a single submission. Multiple solutions do not provide a competitive advantage.
    </p>
    <p><strong>Each submission must include:</strong></p>
    <ul>
      <li>A short video (~2 minutes) explaining your approach and results.</li>
      <li>A 1–2 page project summary.</li>
      <li>A publicly accessible link to your final code (specific GitHub commit, ZIP file, or notebook), including a README. Submissions that are not publicly accessible may be deemed ineligible for awards.</li>
      <li>No pull request is required. We will archive your code on the hackathon GitHub repository and credit your team.</li>
    </ul>
  </div>
</div>

<script>
  (function () {
    const deadline = new Date("2026-12-17T23:59:00-05:00").getTime();

    function updateCountdown() {
      const now = Date.now();
      const diff = deadline - now;

      if (diff <= 0) {
        const container = document.getElementById("submission-countdown");
        if (container) {
          container.innerHTML = '<div style="font-size:1.35rem;font-weight:700;color:#f87171;">Submission Deadline Passed</div>';
        }
        return;
      }

      const days = Math.floor(diff / (1000 * 60 * 60 * 24));
      const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
      const mins = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
      const secs = Math.floor((diff % (1000 * 60)) / 1000);

      document.getElementById("cd-days").textContent = String(days).padStart(2, "0");
      document.getElementById("cd-hours").textContent = String(hours).padStart(2, "0");
      document.getElementById("cd-mins").textContent = String(mins).padStart(2, "0");
      document.getElementById("cd-secs").textContent = String(secs).padStart(2, "0");
    }

    updateCountdown();
    setInterval(updateCountdown, 1000);
  })();
</script>


<iframe data-tally-src="https://tally.so/embed/rD64k2?alignLeft=1&transparentBackground=1&dynamicHeight=1" loading="lazy" width="100%" height="2519" frameborder="0" marginheight="0" marginwidth="0" title="Project submission Form"></iframe>
<script>var d=document,w="https://tally.so/widgets/embed.js",v=function(){"undefined"!=typeof Tally?Tally.loadEmbeds():d.querySelectorAll("iframe[data-tally-src]:not([src])").forEach((function(e){try{/^https?:$/.test(new URL(e.dataset.tallySrc,d.baseURI).protocol)&&(e.src=e.dataset.tallySrc)}catch(r){}}))};if("undefined"!=typeof Tally)v();else if(d.querySelector('script[src="'+w+'"]')==null){var s=d.createElement("script");s.src=w,s.onload=v,s.onerror=v,d.body.appendChild(s);}</script>

<br>
Form not loading? <a href="https://tally.so/r/rD64k2" target="_blank" rel="noopener noreferrer" style="color:#3366cc; text-decoration:none;">Open the Project submission Form form directly here</a>.