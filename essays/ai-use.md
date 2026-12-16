---
layout: essay
type: essay
title: "Why, AI"
# All dates must be YYYY-MM-DD format!
date: 2026-12-13
published: true
labels:
  - Artificial Intelligence
  - Software Engineering
---

<div style="text-align: center;">
  <img width="1000px" style="display: block; margin: 0 auto" class="rounded pe-4" src="../img/ai-use/llms.jpg">
</div>

# I. Introduction

Back in 2022-2023 when publicly available Large Language Models (LLMs) such as ChatGPT were starting to get popular. I remember the concerns there were with using this technology in education due to the potential for cheating in writing essays and generating code but they can also help with learning if used correctly. Initially, I was reluctant to use these AI technologies in my classes but overtime I got accustomed to using them.

 For ICS 314: Software Engineering in particular, the AI tools I made use of were ChatGPT, Github Copilot (as part of VSCode), and Google Search AI Overview.


# II. Personal Experience with AI

Except the saved chats from ChatGPT, I did not document all of my usages of AI as a lot of the early use during the course are from the Google Search AI Overview or Copilot inline suggestions.

## Experience quizzes e.g. E18

For the experience quizzes E49-E54 Digits that made use of the nodejs application template, I used ChatGPT to help debug errors I was getting in the setup process for seeding the Contact users into the database. My initial prompt was "running npm run seed gives this error <code>npm run seed...Node.js v26.10.0</code>" which includes the entire error message from my IDE that I replaced with the ellipses. This helped me because it was able to tell me why the error occurred, how to fix it, and what to check for that deepened my understanding of the issue as well as solve the problem.

## Practice quizzes

For the quizzes on UI design, I would copy and paste a snippet of my code into Google Search along with a request like "make navbar elements hide on smaller screen size" or "not evenly spaced". I would generally get a decent enough result that I could use outright but in some cases I would need some small changes.

## Quizzes

During the quizzes on functional programming and pretty much the same as the practice quizzes, the Copilot inline suggestions on VSCode essentially provided the solution to the problems before I had even finished typing out the line so I found its use here very useful.


## Essays

For the design patterns essay, I searched about software design patterns to get better background information on what to write about. Since this included the AI Overview, I should have included that disclosure in the actual essay. Admittedly, my essay was lacking which is mostly on me but I try to refrain from directly using what the AI generates. From my experience with using AI tools to generate writing is that while its content might be fairly accurate, the way it writes and presents it does not match how I would do it myself which could be due to my inexperience with the tools.

## Final project

I made extensive use of AI tools like ChatGPT for my group's final project, <a href="https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application" >Rate My Accessibility</a>. In order to create an email verification feature for the site, I did some researching using ChatGPT and Google Search on how to implement it where I eventually settled on using Resend. Using ChatGPT,
I attached the current (template) files of the project along with the prompt <code> 
  How can I verify that the emails used to create an account is a @hawaii.edu email as well as send a verification code to create their account using Resend and the app is hosted on Vercel.
  https://resend.com/docs/send-with-nextjs
  Custom Domain is:
  https://www.uhm-rma.com/
</code>
and 
<code> 
  Walk me through setting up vercel and using resend to send out the verification emails using my domain and create a email-template.tsx 
</code>

From this, I was guided through setting up the email server through Resend and went back and forth with more prompts to iron out any issues to eventually getting a working solution that is currently on the deployed site. Since I was working with an entirely unfamiliar service and was still a beginner at software engineering, using ChatGPT for this was extremely helpful and I was satisfied with the result.

<div style="text-align: center;">
  <img width="1000px" style="display: block; margin: 0 auto" class="rounded pe-4" src="../img/ai-use/uhm-rma_verificationEmailExample.png">
  The email the user receives for their verification code (actual code and email redacted)
</div>

## Learning a concept / tutorial

During the introduction to functional programming with Typescript, I used a combination of the function documentation and searching up the name of the function + " examples" to help with using functions like <code>reduce()</code>.

## Answering a question in class or in Discord

I asked questions in the homework-help channel on Discord when I was having trouble with a certain part of the homework or quizzes. In the cases where I was unable to get a response or find a fix in the available material, I would troubleshoot fixes with assistance from AI in the form of Google Search and ChatGPT that helped in successfully fixing the ESLint setup for the first few homeworks.

## Asking or answering a smart-question

I don't consider the questions I have asked to to the AI to be considered "smart-questions" as they are often short prompts or copy pasted error logs and code snippets. For asking smart-questions in the homework-help channel, I did not use AI to ask the question itself because I believe the asker should be responsible for providing the necessary info that they are asking for. I also did not use AI for answering other people's smart-questions since I never responded to any.

## Coding example e.g. “give an example of using Underscore .pluck”

Same as learning a concept, I used a combination of the function documentation and searching up the name of the function + " examples" to get examples for functional programming. I would use the Google Search AI Overview with a question like <code>javascript reduce() examples</code> to get practical examples for the function. This gave me more use cases for the function that I was able to learn and adapt to my current quiz/homework.

## Explaining code

Similar to explaining the coding examples, I used the Google Search AI Overview with the code snippet + " explain" or " break down" in order to explain what it does which I used mostly for functional programming like <code>reduce()</code>. I am still not great with functional programming as I find a lot of it to be difficult to parse so the explanations and breakdowns provided by AI tools is really helpful.

## Writing code

As mentioned in the final project section with the same prompts, I used ChatGPT to write the code for the signupActions.ts that handled the email verification as well as edit the auth pages to include the verification feature. Of course I still needed to adjust the functions with more prompts and editing to work correctly which I could improve on with better initial prompting. Nevertheless, using AI tools for writing code in this case was very helpful and especially for concepts that I am not well versed in.

## Documenting code

My use of AI for documenting code is limited to the comments that it provides in its generated code. One case of this is the test messages in the availability tests I used ChatGPT to make for the final project such as <code>'[feature detail] Seeded feature must link to a numeric feature ID.'</code>. These were helpful for debugging failing tests and for the more recent tests I prompted ChatGPT to make the messages more detailed.

## Quality assurance 

During the email verification setup for the final project, I needed to fix the bugs with the initial implementation ChatGPT provided so in the back and forth one of the prompts I used was, “why is the user unable to change their password despite correctly entering the string?". I was able to get the targeted fixes to the functions that I needed in order to fix the bugs so the use of AI was very helpful.

## Other uses in ICS 314 not listed

In one of the first homeworks, I had written the code for the function myself but I needed a quick way to check if my output was correct so I quickly searched up the math expression that was being evaluated. This was helpful for checking my answer without having to do the math myself and this is considered AI use because of the AI Overview in Google Search.


# III. Impact on Learning and Understanding:

I felt that using AI greatly helped my understanding and learning for the various software engineering concepts like the User Interface Frameworks of React and Bootstrap, as well as guiding me through the implementation of email verification with Resend, and working through bugs in the code. The explanations and examples provided for the functions and features helped me better understand how they worked and how to use them.

At the same time however, I felt that I had an overreliance on AI for generating code in the final project so to actually further my learning I would need to put in the time and practice myself.

# IV. Practical Applications

For a practical use outside of ICS 314, I used ChatGPT in combination with the course textbook for a different ICS course to create a table of all of the notation used with explanations for each one. I found this incredibly helpful as the course often used super specific notation that is used almost nowhere else or they used different notation for concepts that I learned in other courses. Of course I still needed to adjust the results when putting it into my note sheet but it saved me the time of having to flip back and forth between the textbook for explanations (there aren't any) for the notation. In real-world software engineering, this process can be used to align coding standards for disconnected developers or keep things better organized for developers and users by essentially providing documentation which can be extended to more than just notation.


# V. Challenges and Opportunities

The main challenge with using AI is that the more complex a problem the less likely it will provide a 100% working solution right away. I mentioned earlier was the back and forth I needed to go through for getting the initial generated code into a working solution. I believe that these problems mainly come from not being able to understand the full extent of what the generated code does and also how it integrates into an existing system. Part of the problem comes from going between attached files and the chat interface for ChatGPT instead of installing Codex to better integrate the tools. 

I think that teaching the efficient use of AI tools in software engineering education will need to be more robust as it increasingly becomes the norm in classrooms but also in professional environments.

# VI. Comparative Analysis

I think one of the most important parts of traditional teaching methods is guided instruction either with peers or through the instructor's lesson. Having hands-on experience and practice with the concepts are incredibly effective for developing the relevant knowledge and skills. Kind of similar to the rubber duck method of explaining the process helping you catch mistakes, being able to talk to someone such as the instructor that can provide feedback from a different perspective is extremely valuable. 

AI tools are powerful in providing answers and explaining what you want to hear but they can't exactly ask these kinds of questions that make you reconsider the initial approach and especially since a stubborn user can just ignore the AI and push forward. 

By combining traditional learning and collaboration with AI powered development and explanations can allow for more informed development and better engagement in learning by being able to take in feedback from both sources to improve.

# VII. Future Considerations

AI continues to develop and is becoming more integrated into software engineering as well as in our daily lives whether we like it or not. At this point, it is important that we learn to adapt to what is new and incorporate it into software engineering education. 

Based off of my own newbie experience using AI in this course, students need to learn how to use AI tools more effectively which can be done through teaching them about what tools are available, how to integrate it, better prompting, and likely much more that I am not aware of. Students can greatly expedite the process of development thanks to AI but they still need to keep in mind that vetting the output of the machine is just as important as creating the code hence the importance of learning the software engineering fundamentals in tandem.

# VIII. Conclusion

 I used AI tools to generate code, implement features, and debug code more than I had ever done before taking ICS 314: Software Engineering. The capabilities and convenience offered by these tools were really helpful in completing my tasks and getting a better understanding of the concepts. As the course progressed, especially with the final project, I was honestly getting a little concerned with how much I was relying on the AI.

 In a sense AI is expected to be used by the students implicitly with how many courses are structured. Expanding on this assumption, teaching students about smarter ways to use AI instead of leaving them solely to their own devices would lead better results for integrating it into their workflows and making effective use of the AI in a way that can be tailored to specific needs.