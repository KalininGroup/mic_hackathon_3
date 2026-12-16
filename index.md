---
layout: page
title: Machine Learning for Microscopy Hackathon 3
menu_title: Home
menu_icon: house-door
---

<style>
.section-card{
  background:#fafbfd;
  border:1px solid #e8ecf3;
  border-radius:14px;
  padding:26px 24px;
  margin:32px 0;
  box-shadow:0 1px 2px rgba(16,24,40,.04);
}
.section-card h2{
  font-size:1.3rem;
  color:#1d2a56;
  margin-top:0;
  margin-bottom:10px;
  font-weight:600;
  border-left:4px solid #b4c8ff;
  padding-left:10px;
}
.grid-2{ display:grid; grid-template-columns: 1fr 1fr; gap:14px; }
@media (max-width: 760px){ .grid-2{ grid-template-columns:1fr; } }
.table-soft{
  width:100%; border-collapse:separate; border-spacing:0 6px;
}
.table-soft th{
  text-align:left; font-weight:700; font-size:.95rem; color:#344054;
  padding:10px 12px;
}
.table-soft td{
  background:#fff; border:1px solid #eef0f5; border-radius:10px;
  padding:12px;
}

/* CTA Button */
.btn-cta {
  display: inline-block;
  padding: 8px 16px;
  background: #ff8200;
  color: #fff !important;
  text-decoration: none;
  font-weight: 600;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: background 0.2s, box-shadow 0.2s, transform 0.1s;
}
.btn-cta:hover {
  background: #eb7e09;
  box-shadow: 0 4px 12px rgba(235, 126, 9, 0.25);
  transform: translateY(-1px);
}
.btn-cta-lg {
  padding: 14px 32px;
  font-size: 1.1rem;
  font-weight: 700;
  border-radius: 10px;
}

/* Countdown panel */
.countdown-flat {
  text-align: center;
  margin: 24px 0;
}
.countdown-title {
  font-size: 1.15rem;
  color: #1d2a56;
  margin-top: 0;
  margin-bottom: 14px;
  font-weight: 700;
}
.countdown-wrapper {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  gap: 10px;
}
.time-box {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 55px;
}
.time-box span {
  font-size: 2.2rem;
  font-weight: 700;
  color: #ff8200;
  font-variant-numeric: tabular-nums;
  line-height: 1;
}
.time-box small {
  font-size: 0.75rem;
  color: #666;
  margin-top: 6px;
  font-weight: 600;
  letter-spacing: 1px;
}
.colon {
  font-size: 1.8rem;
  font-weight: 700;
  color: #1d2a56;
  line-height: 1;
  padding-top: 4px;
}
.countdown-deadline {
  font-size: 0.92rem;
  color: #344054;
  margin: 14px 0 20px 0;
}
</style>



<div style="text-align:center; margin-top:10px;">
  <!-- <h1 style="font-size:1.7rem; color:#1f2d4f; margin-bottom:8px;">Machine Learning for Microscopy Hackathon 3</h1> -->
  <p style="font-size:1.05rem; color:#475467; margin-bottom:0;">
    <strong>December 15-17, 2026</strong> · Hybrid (In-person + Virtual)
  </p>
  <p style="margin-top:6px;"><a href="https://kaliningroup.github.io/mic-hackathon/">See the 2024 edition</a> · <a href="https://kaliningroup.github.io/mic_hackathon_2/">See the 2025 edition</a></p>
</div>

<!-- Countdown panel -->
<!-- <div class="countdown-flat">
  <h3 class="countdown-title" id="countdown-heading">Hacking starts in:</h3>
  
  <div id="countdown-container" class="countdown-wrapper">
    <div class="time-box"><span id="cd-days">00</span><small>DAYS</small></div>
    <span class="colon">:</span>
    <div class="time-box"><span id="cd-hours">00</span><small>HOURS</small></div>
    <span class="colon">:</span>
    <div class="time-box"><span id="cd-mins">00</span><small>MINUTES</small></div>
    <span class="colon">:</span>
    <div class="time-box"><span id="cd-secs">00</span><small>SECONDS</small></div>
  </div>
</div> -->
<div class="section-card countdown-flat">
  <h3 class="countdown-title" id="countdown-heading">Submissions due in:</h3>

  <div id="countdown-container" class="countdown-wrapper">
    <div class="time-box"><span id="cd-days">00</span><small>DAYS</small></div>
    <span class="colon">:</span>
    <div class="time-box"><span id="cd-hours">00</span><small>HOURS</small></div>
    <span class="colon">:</span>
    <div class="time-box"><span id="cd-mins">00</span><small>MINUTES</small></div>
    <span class="colon">:</span>
    <div class="time-box"><span id="cd-secs">00</span><small>SECONDS</small></div>
  </div>

  <p class="countdown-deadline">
    <strong>Deadline:</strong> December 17, 2026, at 11:59 PM EST
  </p>

  <a href="{{ '/submissions/' | relative_url }}" class="btn-cta btn-cta-lg">Submit Your Project →</a>
</div>

<div class="section-card">
  <h2>What is the Hackathon?</h2>
  <p>
    The <strong>Machine Learning for Microscopy Hackathon</strong> is a hands-on event that brings together
    researchers, students, and professionals to solve real microscopy problems using AI and data-driven tools.
    Participants work in small interdisciplinary teams to explore imaging, spectroscopy, and automation challenges,
    learning from mentors and peers along the way.
  </p>
</div>

<div class="section-card">
  <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px;">
    <h2 style="margin-bottom: 0;">Multi-Site Participation</h2>
    <a href="{{ '/registration/' | relative_url }}" class="btn-cta">Register here</a>
  </div>

  <!-- North America -->
  <h3 style="margin-top:20px; font-size:1.1rem; color:#1d2a56; border-bottom: 2px solid #e8ecf3; padding-bottom: 5px;">North America</h3>
  <div class="grid-2" style="margin-top:10px;">
    <div>University of Tennessee, Knoxville</div>
    <div>Argonne National Laboratory, Illinois</div>
    <div>Auburn University</div>
    <div>Baylor University</div>
    <div>Brookhaven National Laboratory</div>
    <div>California Institute of Technology</div>
    <div>California NanoSystems Institute, University of California Santa Barbara</div>
    <div>Center for Integrated Nanotechnologies (CINT)</div>
    <div>Colorado School of Mines</div>
    <div>Columbia University, New York</div>
    <div>Duke University</div>
    <div>Georgia Institute of Technology</div>
    <div>Indiana University Bloomington</div>
    <div>Johns Hopkins University, Maryland</div>
    <div>National Center for Electron Microscopy (NCEM), LBNL</div>
    <div>North Carolina State University</div>
    <div>Northwestern University, Illinois</div>
    <div>Ohio State University</div>
    <div>Oklahoma State University</div>
    <div>Pennsylvania State University</div>
    <div>Purdue University, Birck Nanotechnology Center</div>
    <div>Rice University, Texas</div>
    <div>Texas A&M University</div>
    <div>University of Arizona</div>
    <div>University of California Merced</div>
    <div>University of Central Florida</div>
    <div>University of Cincinnati</div>
    <div>University of Colorado Boulder</div>
    <div>University of Connecticut</div>
    <div>University of Florida</div>
    <div>University of Houston, Texas</div>
    <div>University of Illinois Urbana-Champaign (UIUC)</div>
    <div>University of Southern California</div>
    <div>University of Texas at Arlington</div>
    <div>University of Texas at Austin</div>
    <div>University of Texas at San Antonio</div>
    <div>University of Toronto, Canada</div>
    <div>University of Virginia</div>
    <div>University of Washington</div>
    <div>University of Wyoming</div>
    <div>Virginia Tech</div>
    <div>Yale University</div>
  </div>

  <!-- Europe -->
  <h3 style="margin-top:24px; font-size:1.1rem; color:#1d2a56; border-bottom: 2px solid #e8ecf3; padding-bottom: 5px;">Europe</h3>
  <div class="grid-2" style="margin-top:10px;">
    <div>Aarhus University, Denmark</div>
    <div>Austrian Centre for Electron Microscopy and Nanoanalysis (FELMI-ZFE), Austria</div>
    <div>BioSense Institute, Serbia</div>
    <div>Chalmers University of Technology, Sweden</div>
    <!-- <div>Constructor University, Germany</div> -->
    <div>Ernst Ruska-Centre for Microscopy and Spectroscopy with Electrons, Germany</div>
    <div>Friedrich-Alexander-Universität, Germany</div>
    <div>Humboldt University of Berlin, Germany</div>
    <div>Imperial College London, United Kingdom</div>
    <div>Institut Català de Nanociència i Nanotecnologia (ICN2), Spain</div>
    <div>Institute for Bioengineering of Catalonia (IBEC), Spain</div>
    <div>Institute of Materials Science of Barcelona (ICMAB-CSIC), Spain</div>
    <div>Italian Institute of Technology, Italy</div>
    <div>Leibniz Institute for New Materials (INM), Germany</div>
    <div>Linköping University, Sweden</div>
    <div>Max Planck Institute for Solid State Research, Germany</div>
    <div>Nanosurf, Switzerland</div>
    <div>Norwegian University of Science and Technology (NTNU), Norway</div>
    <div>Rosalind Franklin Institute, United Kingdom</div>
    <div>Swiss Federal Technology Institute of Lausanne (EPFL), Switzerland</div>
    <div>Technical University of Darmstadt, Germany</div>
    <div>Thermo Fisher Scientific, Neitherlands</div>
    <div>The University of Manchester, United Kingdom</div>
    <div>Trinity College Dublin, Ireland</div>
    <div>TU Wien, Austria</div>
    <div>Ulster University, United Kingdom</div>
    <div>University of Aveiro, Portugal</div>
    <div>University of Leeds, United Kingdom</div>
    <!-- <div>University of Oxford, Department of Materials, United Kingdom</div> -->
    <div>University of Sheffield, United Kingdom</div>
  </div>

  <!-- Asia & Middle East -->
  <h3 style="margin-top:24px; font-size:1.1rem; color:#1d2a56; border-bottom: 2px solid #e8ecf3; padding-bottom: 5px;">Asia & Middle East</h3>
  <div class="grid-2" style="margin-top:10px;">
    <div>AISCIA Informatics, Qatar</div>
    <div>Indian Institute of Science, India</div>
    <div>Indian Institute of Technology Delhi, India</div>
    <div>Indian Institute of Technology Hyderabad, India</div>
    <div>Indian Institute of Technology Kanpur, India</div>
    <div>Kanazawa University, Japan</div>
    <div>Korea Advanced Institute of Science & Technology (KAIST), Republic of Korea</div>
    <div>Sungkyunkwan University, Republic of Korea</div>
    <div>The University of Tokyo, Institute of Industrial Science, Japan</div>
  </div>

  <!-- South America -->
  <h3 style="margin-top:24px; font-size:1.1rem; color:#1d2a56; border-bottom: 2px solid #e8ecf3; padding-bottom: 5px;">South America</h3>
  <div class="grid-2" style="margin-top:10px;">
    <div>Universidad Mayor de San Simón, Bolivia</div>
  </div>

  <!-- Global / Virtual -->
  <h3 style="margin-top:24px; font-size:1.1rem; color:#1d2a56; border-bottom: 2px solid #e8ecf3; padding-bottom: 5px;">Virtual</h3>
  <div class="grid-2" style="margin-top:10px;">
    <div>Online (Global)</div>
  </div>

  <p style="margin-top:20px;"><i>More sites will be added soon. Stay tuned!</i></p>
  <p style="margin-top:10px;">
    <strong>Interested in hosting a site? Contact Sergei Kalinin: <a href="mailto:sergei2@utk.edu">sergei2@utk.edu</a>.</strong>
  </p>
  <p>
    <a href="{{ '/organizer-qa/' | relative_url }}" style="font-weight:600; color:#1d4ed8;">
      → Go to Organizers Q&A
    </a>
  </p>
</div>

<div class="section-card">
  <h2>Why Participate?</h2>
  <div class="grid-2">
    <div><strong>Learn by doing</strong><br>Work with real microscopy datasets and apply state-of-the-art AI methods.</div>
    <div><strong>Collaborate globally</strong><br>Form teams with participants from around the world — fully remote participation supported.</div>
    <div><strong>Contribute to open science</strong><br>Share code, data, and discoveries that extend beyond the event.</div>
    <div><strong>Grow your visibility</strong><br>Showcase your work to researchers, labs, and industry partners.</div>
  </div>
</div>

<div class="section-card">
  <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px;">
    <h2 style="margin-bottom: 0;">Timeline</h2>
    <a href="{{ '/agenda/' | relative_url }}" class="btn-cta">Agenda</a>
  </div>
  <table class="table-soft">
    <thead><tr><th>Phase</th><th>Date</th><th>Description</th></tr></thead>
    <tbody>
      <tr>
        <td>Registration & Team Formation</td>
        <td>Now - Dec 13</td>
        <td>Register to attend online or in-person at one of our sites. Registration for attending in-person closes December 6</td>
      </tr>
      <tr>
        <td>Team Formation</td>
        <td>Now - Dec 15</td>
        <td><a href="https://app.slack.com/t/mic-hackathon/join/9697V6nHVBR">Join Slack</a>, and find collaborators.</td>
      </tr>
      <tr>
        <td>Challenges release</td>
        <td>Dec 14</td>
        <td>Access to <a href="https://miro.com/app/board/uXjVH5mMH78=/">Miro Board</a> and team formation.</td>
      </tr>
      <tr>
        <td>Hackathon Start</td>
        <td>Dec 15</td>
        <td>Opening session.</td>
      </tr>
      <tr>
        <td>Mentorship & Collaboration</td>
        <td>Dec 15-16</td>
        <td>Hands-on work with mentors and cross-site support.</td>
      </tr>
      <tr>
        <td>Final Presentations</td>
        <td>Dec 17</td>
        <td>Team presentations and submissions.</td>
      </tr>
      <tr>
        <td>Judging Period</td>
        <td>Dec 18 - Jan 2027</td>
        <td>Judging of submissions by the Jury.</td>
      </tr>
      <tr>
        <td>Award Announcement</td>
        <td>Jan 2027</td>
        <td>Winners announced after judging is completed.</td>
      </tr>
      <tr>
        <td>Post-Event</td>
        <td>2027</td>
        <td>Paper writing and open-source integration.</td>
      </tr>
    </tbody>
  </table>
</div>


<div class="section-card">
  <h2>Logistics</h2>
  <p>
    The hackathon will take place in <strong>hybrid format</strong> using Zoom for talks and
    <strong>Slack + Miro</strong> for collaboration.
  </p>
  <!-- <p style="margin-top:5px;"><i>Access links coming soon!</i></p> -->
  <ul>
    <li><a href="https://app.slack.com/t/mic-hackathon/join/9697V6nHVBR">Join the Slack workspace</a></li>
    <li>Explore the challenges on the <a href="https://miro.com/app/board/uXjVH5mMH78=/">Miro Board</a></li>
  </ul>
</div>

<div class="section-card">
  <h2>Sponsors</h2>
<p>
    Supported by <strong>Nanosurf</strong>, <strong>Thermo Fisher Scientific</strong>, <strong>NTT DATA</strong>, <strong>Zurich Instruments</strong>, <strong>Park Systems</strong>, <strong>Waviks</strong>, <strong>DENS solutions</strong>, <strong>DECTRIS</strong>, <strong>Quantum Design</strong>, <strong>Asylum Research</strong>, <strong>JEOL USA</strong>, <strong>Anthropic</strong>, <strong>Constructor Labs</strong>, <strong>Covalent</strong>, <strong>Theia Scientific</strong>, <strong>Valency</strong>, <strong>NanoMEGAS</strong>, <strong>MSA Student Council</strong>, <strong>npj Computational Materials</strong>, <strong>Computational Materials Science (Elsevier)</strong>, <strong>Hitachi High-Tech</strong>, <strong>Gatan AMETEK</strong>, <strong>Euro-BioImaging</strong>, <strong>EPFL BioEngineering</strong>, <strong>AISCIA</strong>, and <strong>BlueScientific</strong>.
    <br>Learn more about our sponsors on the <a href="{{ '/sponsors/' | relative_url }}">Sponsors page</a>.
    <p style="margin-top:10px;"><i>Our list of sponsors is growing! Check back closer to the event for the most up-to-date list of our supporters.</i></p>
    <p style="margin-top:10px;">    
    <strong>Interested in becoming a sponsor? Contact Sergei Kalinin: <a href="mailto:sergei2@utk.edu">sergei2@utk.edu</a>.</strong>
  </p>
  </p>
</div>

<div class="section-card" style="text-align:center;">
  <em>Join us to connect AI and microscopy — through collaboration, creativity, and open science.</em>
</div>

<!-- Hacking starts -->
<!-- <script>
// 1. SET YOUR DEADLINE HERE (Format: "Month DD, YYYY HH:MM:SS TZ")
// Include the timezone (like EST or GMT) so it's accurate globally!
const targetDate = new Date("December 15, 2026 09:00:00 EST").getTime();

const countdownInterval = setInterval(function() {
  const now = new Date().getTime();
  const distance = targetDate - now;

  // 2. WHAT HAPPENS WHEN THE TIMER HITS ZERO
  if (distance < 0) {
    clearInterval(countdownInterval);
    document.getElementById("countdown-container").innerHTML = 
      "<div style='font-size:1.4rem; color:#ff8200; font-weight:900;'>Happy Hacking!</div>";
    return;
  }

  // 3. CALCULATE TIME UNITS
  const days = Math.floor(distance / (1000 * 60 * 60 * 24));
  const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
  const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
  const seconds = Math.floor((distance % (1000 * 60)) / 1000);

  // 4. INJECT NUMBERS WITH LEADING ZEROS (e.g. '09' instead of '9')
  document.getElementById("cd-days").textContent = String(days).padStart(2, '0');
  document.getElementById("cd-hours").textContent = String(hours).padStart(2, '0');
  document.getElementById("cd-mins").textContent = String(minutes).padStart(2, '0');
  document.getElementById("cd-secs").textContent = String(seconds).padStart(2, '0');
}, 1000);
</script> -->

<!-- Submission due -->
<script>
const targetDate = new Date("2026-12-17T23:59:00-05:00").getTime();

function updateCountdown() {
  const now = new Date().getTime();
  const distance = targetDate - now;

  if (distance < 0) {
    clearInterval(countdownInterval);
    document.getElementById("countdown-container").innerHTML =
      "<div style='font-size:1.4rem; color:#ff8200; font-weight:900;'>Submissions Are Now Closed</div>";
    return;
  }

  const days = Math.floor(distance / (1000 * 60 * 60 * 24));
  const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
  const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
  const seconds = Math.floor((distance % (1000 * 60)) / 1000);

  document.getElementById("cd-days").textContent = String(days).padStart(2, '0');
  document.getElementById("cd-hours").textContent = String(hours).padStart(2, '0');
  document.getElementById("cd-mins").textContent = String(minutes).padStart(2, '0');
  document.getElementById("cd-secs").textContent = String(seconds).padStart(2, '0');
}

updateCountdown();
const countdownInterval = setInterval(updateCountdown, 1000);
</script>