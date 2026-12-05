---
layout: about
title: About
permalink: /
# subtitle: <a href='#'>Affiliations</a>. Address. Contacts. Motto. Etc.

profile:
  align: left
  image: photo_website.png
  image_circular: false
  more_info: '<div style="text-align: center; width: 100%; line-height: 1.3;"><div style="font-size: 1.5em; font-weight: 500; margin-bottom: 2px;">Danhou Li <span style="margin-left: 5px;"> 李丹厚</span></div><div style="font-weight: 400; font-size: 1em;">PhD Candidate in Economics<br>National University of Singapore</div></div>'

selected_papers: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

<div class="about-bio" style="font-weight: 400; font-size: 1.15em; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;" markdown="1">

Welcome to my homepage! I am Danhou Li, a PhD candidate at the Department of Economics, National University of Singapore (NUS). Before joining NUS, I obtained my Bachelor’s and Master’s degrees in Economics from the Chinese University of Hong Kong (CUHK).

My research interests lie in industrial organization, platform economics, and digital economy including AI. My recent projects focus on platform leakage (disintermediation) and price discrimination of Internet service providers, encompassing both theoretical and empirical approaches.

Happy to connect and chat!

I am on the 2026--2027 academic job market.

<p>Here is my <a href="{{ 'assets/pdf/CV_Danhou Li.pdf' | relative_url }}" target="_blank" style="color: #0056b3 !important; text-decoration: underline !important;">CV</a>.</p>

<p>Email: <a href="mailto:danhou@u.nus.edu" style="color: #0056b3 !important; text-decoration: underline !important;">danhou@u.nus.edu</a></p>

</div>

<style>

  html {
    overflow-y: scroll;
  }

  /* 1. Hide the giant name block on the homepage */
  .post-header,
  h1.post-title {
    display: none !important;
  }

  /* 2. Force the name to appear in the top navbar on the homepage */
  /* Targets both old Bootstrap and new Tailwind title classes */
  nav .navbar-brand,
  nav .title,
  header .title {
    display: block !important;
    opacity: 1 !important;
    visibility: visible !important;
  }

  /* 3. Apply the new sans-serif font to all text */
  body,
  p,
  h1,
  h2,
  h3,
  h4,
  h5,
  h6,
  a,
  span,
  div,
  .title {
    font-family: 'Roboto', sans-serif !important;
  }

  /* 4. Resize and perfectly center the profile photo */
  .profile img {
    max-width: 230px !important; /* Change this number to adjust size */
    width: 100% !important;
    height: auto !important;
    margin: 0 auto !important;
    display: block !important;
  }

  /* 5. Force the container below the photo to align to the center */
  .profile .address,
  .profile .more-info {
    text-align: center !important;
    width: 100% !important;
  }

  /* 6. Push the footer to the absolute bottom of the screen */
  body {
    display: flex;
    flex-direction: column;
    min-height: 100vh; /* Forces the body to be at least the height of your screen */
  }

  body > .container,
  body > div.container {
    flex-grow: 1; /* Forces the middle of the page to stretch and fill the empty space */
  }

  /* Expand the about page content to match, but force it to stay perfectly centered */
  article.post,
  .post-content {
    max-width: 100% !important;
    padding-left: 0 !important;
    padding-right: 0 !important;
    margin: 0 auto !important; /* "auto" guarantees it stays dead-center! */
  }

  /* 2. SHRINK THE FOOTER */
  footer,
  footer.fixed-bottom,
  footer .container {
    font-size: 0.8rem !important;
    padding-top: 6px !important;
    padding-bottom: 6px !important;
    margin-top: 0px !important;
    height: auto !important;
    text-align: left !important;
  }

  /* (Optional) Force the footer to stay at the bottom of short pages */
  body {
    display: flex !important;
    flex-direction: column !important;
    min-height: 100vh !important;
  }

  .container {
    flex-grow: 1 !important;
  }

  /* Nudge the right-side menu buttons to perfectly align with other pages */
  nav .navbar-collapse,
  nav .navbar-nav {
    padding-right: 0px !important; /* Increase this to push buttons further left, or decrease to push right */
  }

  /* NAVIGATION BUTTONS */
nav .navbar-nav .nav-link {
  font-weight: 400 !important;
  transform: scale(1.1);
  transform-origin: center;
  margin-left: 3px !important;
  margin-right: 3px !important;
}

  /* CHANGE THE ACTIVE PAGE HIGHLIGHT COLOR TO BLUE */
  nav .navbar-nav .nav-item.active .nav-link,
  nav .navbar-nav .nav-link.active,
  nav .navbar-nav .nav-link:hover {
    color: #0056b3 !important; /* A nice, professional dark blue */
  }

  /* 1. OVERRIDE THE TEMPLATE'S MASTER PURPLE VARIABLE */
  :root {
    --global-theme-color: #0056b3 !important;
  }

  /* 2. HIDE THE BORDER AT THE TOP OF THE PAGE */
  header nav.navbar {
    border-bottom: 0.2px solid transparent !important;
    box-shadow: none !important;
    transition: all 0.3s ease-in-out !important;
  }

  /* 3. FORCE BLUE ONLY WHEN SCROLLING DOWN */
  /* (Removed the permanent "fixed-top" class from here!) */
  header nav.navbar.scrolled,
  header nav.navbar.top-nav-collapse,
  header nav.navbar.auto-hiding-navbar {
    border-bottom: 0.2px solid var(--global-theme-color) !important;
    box-shadow: 0 1px 0 0 var(--global-theme-color) !important;
  }

  /* INCREASE FONT THICKNESS */
  body,
  p,
  ul,
  ol,
  li,
  a,
  td,
  th {
    font-weight: 400 !important;
  }

  /* RESTORE DEFAULT FOOTER FONT WEIGHT */
  footer,
  footer p,
  footer a,
  footer span,
  footer div,
  footer .container {
    font-weight: 300 !important;
  }

  /* Paragraph Gap */
  .about-bio > p {
  margin-top: 0;
  margin-bottom: 0.85rem;
}
</style>

  <script>
  document.addEventListener("DOMContentLoaded", function() {
    /* 1. EXACT CLONE OF THE NAVBAR NAME */
    const navbarContainer =
      document.querySelector('nav .container') ||
      document.querySelector('nav');

    if (navbarContainer && !document.querySelector('.navbar-brand')) {
      const myName = document.createElement('a');

      /* Use the exact template classes used on your other pages */
      myName.className = 'navbar-brand title font-weight-lighter';
      myName.href = '#';
      myName.innerText = 'Danhou Li';

      myName.style.fontFamily = "'Roboto', sans-serif";
      myName.style.display = 'inline-block';
      myName.style.fontWeight = '400';

      navbarContainer.insertBefore(
        myName,
        navbarContainer.firstChild
      );
    }
  });

    document.addEventListener("DOMContentLoaded", function () {
  document.querySelectorAll("nav a.nav-link").forEach(function (link) {
    if (link.textContent.trim() === "CV") {
      link.setAttribute("target", "_blank");
      link.setAttribute("rel", "noopener noreferrer");
    }
  });
});
</script>
