---
layout: default
title: Portfolio Feedback | Ian Kelley
description: Share feedback on my professional portfolio, case studies, writing samples, and website experience.
permalink: /feedback/
---

<div class="feedback-page">

    <h1>Portfolio feedback</h1>

    <p>
        I welcome feedback on my portfolio, case studies,
        writing samples, and website experience. Your
        perspective helps me continue improving how I
        present my work.
    </p>

    <form class="feedback-form"
          action="https://formspree.io/f/mbgyavby"
          method="POST">

        <div class="form-group">

            <label for="name">Name (optional)</label>

            <input type="text"
                   id="name"
                   name="name"
                   autocomplete="name">

        </div>

        <div class="form-group">

            <label for="email">Email (optional)</label>

            <input type="email"
                   id="email"
                   name="email"
                   autocomplete="email">

        </div>

        <div class="form-group">

            <label for="category">Feedback category</label>

            <select id="category" name="category" required>

                <option value="" disabled selected>
                    Select a category
                </option>

                <option>General feedback</option>
                <option>Content and writing</option>
                <option>Case studies</option>
                <option>Website design and navigation</option>
                <option>Accessibility and usability</option>
                <option>Technical issues</option>
                <option>Other</option>

            </select>

        </div>

        <div class="form-group">

            <label for="feedback">Feedback</label>

            <textarea id="feedback"
                      name="feedback"
                      rows="8"
                      required
                      placeholder="Share your thoughts, suggestions, or observations..."></textarea>

        </div>

        <button type="submit" class="feedback-submit">
            Submit feedback
        </button>

        <p class="feedback-privacy">
            Feedback is submitted through Formspree and
            will not be published on this website.
            Please avoid including confidential or
            sensitive information.
        </p>

    </form>

    <p>
        Thank you for taking the time to share your
        perspective.
    </p>

    <a href="{{ '/' | relative_url }}">
        &larr; Return to homepage
    </a>

</div>
