---
layout: project
type: project
image: img/final-project/uhm-rma-landing.png
title: "Rate My Accessibility"
date: 2026
published: true
labels:
  - Typescript
  - GitHub
  - Next.js
  - React
  - Prisma
  - PostgreSQL
  - Playwright
  - Resend
summary: "Platform for students to make their voice heard by through rating accessibility features on the UH Manoa campus."
---
<a href="https://rate-my-accessibility-application.vercel.app" >Rate My Accessibility</a> - 
<a href="https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application" >GitHub Repository</a> -
<a href="https://rate-my-accessibility.github.io" >Project Page</a> 

# Our Goal

Everyone who enters the University of Hawaii at Manoa (UHM) campus needs to get around using various accessibility features. However, people's access to these features vary and so does the actual quality of these features. Part of creating an inclusive and welcoming environment for all community members is ensuring that everyone has access to the campus safely and comfortably.

Rate My Accessibility is the final project for ICS 314: Software Engineering at UH Manoa created by our team: Nathan Leung (myself), Ian Kubo, Maximo Vicente, Mace Mori, and Donovan Tapper.

Our team decided on creating an interactive campus map that allows users to locate, review, and rate accessibility features throughout the UHM campus. This serves to help people locate these features as well as provide more info about the quality of these features than other maps. The ratings system would allow for community members to put a spotlight on which accessibility features need improvement so that faculty knows what to focus on for campus improvement.

<div style="text-align: center;">
  <img width="90%" style="display: block; margin: 0 auto" class="rounded pe-4" src="../img/final-project/rma-map.png">
  Our interactive map
</div>

# My Contributions

My thanks to my team members:
<ul>
    <li>
        Ian for designing the majority of the UI and making all the pages look much nicer than what we had initially, implementing the filters, and especially for dealing with the Vercel deployment problems.
    </li>
    <li>
        Maximo for creating the ratings system and getting all of our feature data in the system as well as the list pages to view them.
    </li>
    <li>
        Mace for creating the interactive map, review page, and feature suggestion page.
    </li>
    <li>
        Donovan for creating our logo, taking photos, maintaining our project page, and finishing our feedback form.
    </li>
</ul>

For this project, my main responsibilities were taking photos of the accessibility features (elevators, ramps), adding additional user authentication features such as email verification and forgot password functionality, and implementing the availability tests using Playwright. Almost every elevator photo and every ramp photo on our site as default photos for the locations were most likely taken by myself. Throughout the project, I also handled most of the communications and organizing meeting times over Discord.

## User Authentication

The user authentication features are my favorite contributions to the app and what I proposed in the initial planning stages. We weren't able to use the system that UH uses to verify accounts so we needed to create our own which I am proud of.

### Email Verification

Due to the difficulty in modifying user content in the reviews, we decided that tying the posting of this content to people's account to put the burden of responsibility on them without having to worry about external or fake accounts. For our <a href="https://github.com/orgs/Rate-My-Accessibility/projects/1">first milestone</a>, my responsibility was creating the email verification feature in order to ensure only users within the UH system can post reviews by limiting account creation to @hawaii.edu emails.

<div style="text-align: center;">
  <img width="90%" style="display: block; margin: 0 auto" class="rounded pe-4" src="../img/final-project/rma-signup-ex.png">
  Sign up only allows @hawaii.edu email addresses
</div>

<br>
The authentication pages additionally allow users to reveal their password while typing. Upon entering a valid email address, our system sends an email using <a href="https://resend.com">Resend</a> with a verification code for the user to input in order to create their account. With AI assistance, I was able to implement this functionality for our app in the sign up page and create the email with the code.

<br>

<div style="text-align: center;">
  <img width="90%" style="display: block; margin: 0 auto" class="rounded pe-4" src="../img/ai-use/uhm-rma_verificationEmailExample.png">
  The email the user receives for their verification code (actual code and email redacted)
</div>

### Forgot Password

For our <a href="https://github.com/orgs/Rate-My-Accessibility/projects/3">second milestone</a>, one of my tasks was creating the forgot password functionality which was suggested in feedback from classmates as well as inspired by other projects. I also would sometimes forget my own password during development so this feature was useful for myself as well.

<div style="text-align: center;">
  <img width="90%" style="display: block; margin: 0 auto" class="rounded pe-4" src="../img/final-project/rma-forgot-pass.png">
  Forgot Password Page
</div>
<br>
Upon entering the email of a verified account, their email gets sent an email through <a href="https://resend.com">Resend</a> (again) that contains a link to a secure page for them to reset and their password in case they cannot recover their original one.
With AI assistance, I was able to implement this feature, and create the email, as well as make the necessary changes to our database to handle user verification but most of the work was already done from the email verification section.
<br>

<div style="text-align: center;">
  <img width="90%" style="display: block; margin: 0 auto" class="rounded pe-4" src="../img/final-project/uhm-forgot-pass-email.png">
  Forgot Password Email (link redacted)
</div>

## Playwright Tests

<div style="text-align: center;">
  <img width="85%" style="display: block; margin: 0 auto" class="rounded pe-4" src="../img/effort/m2-issue.png">
  GitHub Issue for Availability Testing
</div>

My primary task for our <a href="https://github.com/orgs/Rate-My-Accessibility/projects/3">second milestone</a> and <a href="https://github.com/orgs/Rate-My-Accessibility/projects/5">third milestone</a> was creating the availability tests for our app using Playwright. Before starting this task, I only knew how to use Playwright to make basic value tests so I had heavy AI assistance in creating the tests. Despite having the assistance, it was still really frustrating to get the tests working in development then get it working on the deployment on Vercel, then make sure the CI tests on GitHub pass as well. These tests check whether users can access the pages according to their permission level (USER vs ADMIN), if test inputs in forms work correctly, and so on.

# Looking Back

Even with AI assistance on my parts, the tasks were not easy by any means. There was plenty of headache and back and forth testing but at the end of the day, our team was able to pull through and get <a href="https://rate-my-accessibility-application.vercel.app" >Rate My Accessibility</a> completed. 

In the beginning, our communication was a bit lackluster which made our initial progress slow and disorganized for the first milestone but I like to think our team really picked up since then.

Working with tools like PostgresSQL to manage the database, Vercel to handle our app's deployment and environment variables, Resend to handle email sending, Next.js for app development, and GitHub for version control was frustrating but incredibly rewarding.

Does our app have everything we would have liked to add? 

No, but I'm still proud of what we were able to accomplish and working on this project was a valuable learning experience for working together in a team and software engineering. Once again, thanks you to my teammate for helping to make all of this possible (and doing the hard stuff) and please try out <a href="https://rate-my-accessibility-application.vercel.app" >Rate My Accessibility</a>. We worked really hard you know!

