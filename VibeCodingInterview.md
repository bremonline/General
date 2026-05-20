# Vibe Coding: An Interview with Larry Brem

What does it mean to "vibe code" — and does it matter whether you know how to code? Larry Brem is a software development manager at the National Cancer Institute with a professional coding background stretching back to the late 1990s. After years of leading development teams rather than writing code himself, he decided to dive into the world of AI-assisted development firsthand. Not out of curiosity alone, but out of necessity. In this interview, Larry shares what he's learned from building a complex board game, wrestling with ServiceNow, and planning enterprise AI projects — and why he believes a coding background isn't just helpful in the vibe coding era, it's essential.

## Q1: Background

**Interviewer: Let's start with the basics — how long have you been coding, and what's your background?**

Larry: I was a professional coder for many years. Mostly in Java in the late 90's and early 2000's. After that I became a manager. And with the exception of a few times, mostly led teams rather than code. Now I consider myself an advanced amateur coder who knows enough to both be dangerous and know it.

## Q2: What Pulled You Back

**Interviewer: So what pulled you back to hands-on coding? Was it a specific project, curiosity about AI tools, boredom, or something else entirely?**

Larry: I have tried to always keep myself a bit into coding. I figure if I lead teams of developers, I should at least have some idea what they have to do and how the field is changing. But lately, vibe coding seems like an entirely different discipline than normal coding. I want to, no, I need to understand it if I am going to guide my teams into the AI era.

## Q3: What Is Vibe Coding

**Interviewer: For anyone who might be reading this blog who isn't familiar with the term — how would YOU describe "vibe coding"? What does it mean to you in practice?**

Larry: Vibe coding is where the 'developer' asks the AI to write the code. The developer may not even know how to code, but can produce great results in-line with professional developers.

## Q4: Does Experience Give You an Edge

**Interviewer: You mentioned even non-coders can produce professional results. Have you seen that firsthand? And as someone with a real coding background, do you find your experience gives you an edge — or does it even matter?**

Larry: That was one of the big questions I wanted answered. I saw a lot of blogs and YouTube videos of clearly non-coders building some impressive stuff. I wanted to know just how easy it is. Also, as a professional, I wanted to know exactly how big a threat to my field this is. Having now done it in multiple different environments, I do think there is a lot I can do as a former professional coder that gives me not only an edge, but is a necessity.

## Q5: The Necessity

**Interviewer: Let's dig into that — what specifically do you think your coding background gives you that a non-coder wouldn't have? What's the "necessity" you're referring to?**

Larry: Yeah, when you are vibe coding, if everything works great, it's easy and anyone can do it. But the AI often takes shortcuts that a professional knows to avoid (e.g., hardcoding variables, not generalizing the functions enough). I can see it and know which prompts to give to get it fixed. The quick vibe coding solution handles the 'happy case' where everything works as intended, but in a production enterprise solution there may be thousands or even millions of requests, many of them may not fit into the normal patterns. A professional knows to test these as well.

## Q6: Projects and Environments

**Interviewer: You mentioned you've done this across multiple different environments. Can you walk us through some of the projects or tools you've experimented with?**

Larry: I am trying to really understand vibe coding. I have four specific projects I am working on, or planning on working on to see how vibe coding works.

The first is a sample project with no relation to anything I am doing professionally. I want to computerize a game I played in the 90's. I wanted to start with this because the rules are clear, success is well defined (can you play the game and have fun) and it is complicated enough to pose a real challenge. I had a goal to complete it start to finish in 2 weeks. I am on week 3, so I didn't achieve that goal, but I am almost done, far enough along that I am pretty happy with the results. Besides, I got sidetracked on building up a testing infrastructure for most of that time.

My next project is with ServiceNow. We need to create a new workflow very similar to an existing workflow. I wanted to know if I could even vibe code in a low-code solution like ServiceNow. I was doing great until I got stuck hard, wasted a few hours, finally gave up and had the pro dev help me get it going. Now I can continue and hopefully finish it fast. Maybe we need to build into the business model the ability for a vibe coder to get professional help when needed.

Soon I plan to work on another platform we have called NIDAP, which uses Snowflake under the hood. It is hopefully where the NCI will gather all its data into one place — this should be a perfect environment for doing advanced analysis really quickly.

Finally, I plan on fixing up my Family Health History Pedigree Builder. This is code I am trying to do professionally to support the CHARMS effort and potentially several other efforts at the NCI and NIH. It's a tool I think the research community needs.

## Q7: The Game Project

**Interviewer: Let's go deeper on the game project since it's your purest test case. What game is it, and what made it complicated enough to be a real challenge?**

Larry: The game is called Titan, made in the 80's by Avalon Hill. It has multiple boards (Main board and Battle Board). They are triangle and hex based so standard geometry doesn't work. They have units in stacks, and stacks that can move, recruit and fight. Over 20 different units, many with special abilities. Very complex game. But the game itself is not important. I am using GitHub Copilot for it and I thought I was using the Claude model, but on closer thought, it looks like I was using a lot of different models since I told Copilot to pick the model for every request.

## Q8: Amazing and Frustrating

**Interviewer: With a project that complex, what did the AI do well, and where did it really struggle? Were there moments where you thought "wow, this is amazing" — and moments where you wanted to throw your laptop out the window?**

Larry: Both. When I first asked it to make the game, it actually found the ruleset, parsed the rules, and built a game based on its understanding without me even doing anything. I was very impressed until I tried to play it. It got some of the rules right, but it made a grid-based game, which was clearly wrong, and it only got some of the rules correct. So yeah, this was both amazing and frustrating at the same time.

Later, I asked it to help me write unit tests. While I was still thinking of the approach, it wrote all the tests, ran them, determined the coverage, updated them, reran them, and got the coverage into the 90% range. Wow, it was so good I seriously doubted it did it right, but over time I am convinced now that it did a good job of it.

When I started to dig into behavioral tests, I discovered that it didn't do any server-side validation — it took anything the client sent as true, so one could very easily cheat. I am still fixing this, which is why it is taking so long to complete.

— End of Interview, Part 1 —  
