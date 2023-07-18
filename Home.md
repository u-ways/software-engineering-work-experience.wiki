# Software Engineering - The Work Experience Edition (Wiki)

## Table of Contents

- [Introduction](#introduction)
- [The Basics](#the-basics)
  - [The Agile Methodology](#agile-methodology)
  - [Software Development LifeCycle](#software-development-life-cycle-sdlc)
  - [EXtreme Programming](#extreme-programming)
  - [A Programming Language: Kotlin](#a-programming-language-kotlin)
  - [Version Control With Github](#version-control-with-github)
- [The Firmament Challenge](#the-firmament-challenge)
  - [The Challenge](#the-challenge)
  - [The Solution](#the-solution)

# Introduction

Welcome to the Software Engineering - Work Experience Edition Wiki!

This wiki is a collection of resources that you can use to learn more about the different topics covered in this tour.
Feel free to explore these resources, or use your own. The choice is yours!

# The Basics

## Agile Methodology

Agile Methodology is a type of project management process, mainly used for software development, where demands and 
solutions evolve through the collaborative effort of self-organizing and cross-functional teams. It advocates adaptive 
planning, evolutionary development, early delivery, and continual improvement, and it encourages flexible responses to 
change. This involves breaking the project into phases and emphasizes continuous collaboration and improvement. Teams follow a 
cycle of planning, executing, and evaluating.

Agile is so popular that [71% of organizations use it to manage their projects in the private sector](https://www.zippia.com/advice/agile-statistics/#:~:text=As%20far%20as%20the%20private,the%20world%20use%20Agile%20methodology). 
And there is even a [Manifesto for Agile Software Development](https://www.atlassian.com/agile/manifesto), which is a set 
of values and principles that guide the Agile approach to software development.

### Agile and Waterfall project management

For starters, have a look at the difference between [Agile and Waterfall project management](https://www.atlassian.com/agile/project-management/project-management-intro). Then, it would be helpful to learn about Stories and epics:

- [**Stories**](https://www.atlassian.com/agile/project-management/user-stories), also called “user stories,” are short requirements or requests written from the perspective of an end user.
- [**Epics**](https://www.atlassian.com/agile/project-management/epics) are large bodies of work that can be broken down into a number of smaller tasks (called stories).

Usually a project will have a number of epics, each with a their own number of stories. The stories are then broken down
into tasks within the same story, this is then assigned to team members. Once all tasks in a story are then completed, we
can say a story is marked as done, and once all stories in an epic are marked as complete we can then say that the epic is 
complete.

![Agile - Epic vs a story](agile_epic_vs_story.png)

### The Kanban Board

What goes well with Agile? A Kanban board! A Kanban board is a visual workflow tool that enables you to optimize the flow.
Kanban boards use cards, columns, and continuous improvement to help technology and service teams commit to the right amount
of work, and get it done!

Here is a video that explains the Kanban board in more detail:
- [What is Kanban? - Agile Coach (2019)](https://www.youtube.com/watch?v=iVaFVa7HYj4)

![Agile - Kanban Board.png](agile_kanban_board.png)

For further details, please read: [What is a kanban board?](https://www.atlassian.com/agile/kanban/boards)

###  Agile Ceremonies

In Agile, certain meetings are have specific names and purposes. Some of the most common ceremonies are:

- **Sprint Planning**: A sprint planning meeting is held before the start of a sprint. The purpose of this meeting is to 
  determine the sprint plan and set a sprint goal. The team also decides which user stories to complete during the sprint, 
  and the sprint backlog is created.

- **Daily Stand-up**: A daily stand-up meeting is held every day during a sprint. The purpose of this meeting is to
  discuss the progress of the sprint and identify any obstacles that need to be removed. The team members also discuss 
  what they did the previous day, what they plan to do today, and any issues they are facing.

- **Sprint Review**: A sprint review meeting is held at the end of a sprint. The purpose of this meeting is to review 
  the work that was completed during the sprint and demonstrate the completed work to the stakeholders. The team also 
  discusses what went well during the sprint and what can be improved in the next sprint.

At our team we have 2 other ceremonies that we do at a smaller scope:

- **kick-off**: A kick-off meeting is held at the start of a new story. The purpose of this meeting is to discuss the 
  requirements of the story and the anticipated solution after analysis. The team also discusses the acceptance criteria 
  and the definition of done.

- **sign-off**: A sign-off meeting is held at the end of a story. The purpose of this meeting is to review the work that 
  was completed during the story and demonstrate the completed work to the stakeholders. The team also discusses what 
  would be needed to test the story and what further actions were produced from the story, if any.

## Software Development Life Cycle (SDLC)

You will hear the acronym "SDLC" a lot in the software development world, especially on paper. It stands for Software
Development Life Cycle, and it is a process that is followed by software developers to ensure that the software they
develop is of high quality and meets the needs of the users.

SLDC provides a structured and standardized process for all phases of any software development project. This ensures 
that everyone involved understands their roles and the expected outputs at each stage.

The SDLC process includes several distinct stages including planning, analysis, design, development, testing,
deployment, and maintenance. Here's a simple explanation of each phase:

- **Planning**: This is the initial stage where the overall goal of the prospective software product is determined. It 
  includes identifying the scope of the system, estimating resources, creating a rough timeline, and understanding 
  potential risks. This is also where the stakeholders define the requirements for the project.

- **Analysis**: The requirements gathered during the planning phase are analyzed to make them clear and unambiguous. 
  It includes studying how the proposed system should function and how users are going to interact with it. The system's 
  feasibility is also studied in this phase.

- **Design**: During this phase, the software solution is defined in detail. The architecture of the software is established, 
  including database structure, data flow diagrams, and more. This phase results in a design document that precisely defines 
  the functionalities and design of the software system.

- **Development**: At this stage, the actual coding and development of the software begin based on the design document. 
  The system is built and the software product starts taking shape.

- **Testing**: After the software is developed, it's put through rigorous testing to identify and rectify any bugs or 
  defects. Various testing methodologies are used, such as unit testing, integration testing, system testing, and 
- user acceptance testing.

- **Deployment**: Once the software is thoroughly tested and approved, it's deployed into a live environment for actual 
  use. This could involve installing the software on the client's systems or making it available for download.

- **Maintenance**: After the system is in place, ongoing maintenance is necessary to ensure that it continues to meet 
  its user requirements. This might include fixing bugs, adding new features, or dealing with any issues that come up.

Each of these stages are important in ensuring the final product is robust, efficient, and meets the needs of the users. 
The specific approach to the SDLC may vary based on the methodology being used (e.g., Waterfall, Agile, etc.). In general,
the goal of the SDLC is to produce high-quality software that meets or exceeds customer expectations, reaches completion 
within times and cost estimates, works effectively and efficiently in the current and planned IT infrastructure, and is 
inexpensive to maintain and cost-effective to enhance.

## EXtreme Programming

Agile project management methodology comes in different flavors, and one of popular models is Extreme Programming (XP).

Extreme programming (XP) is an Agile project management methodology that targets speed and simplicity with short development 
cycles. XP uses five guiding values, five rules, and 12 practices for programming.

To read about them in detail, see: [Extreme Programming (XP)](https://www.agilealliance.org/glossary/xp/)

Our team uses some XP practices, to be precise, we are big fans of pair programming and test driven development (TDD).

### Pair Programming

[Pair Programming](https://www.agilealliance.org/glossary/pairing/) means all production software is developed by two people sitting at the same machine. The idea behind 
this practice is that two brains and four eyes are better than one brain and two eyes. You effectively get a continuous 
code review and quicker response to nagging problems that may stop one person dead in their tracks.

Watch this funny video to learn more about pair programming: [Introduction to Pair Programming](https://www.youtube.com/watch?v=rG_U12uqRhE)

### Test Driven Development (TDD)

[Test Driven Development (TDD)](https://www.agilealliance.org/glossary/tdd/) is a software development practice enabling 
developers to create proper specifications about how their code should be written and implemented.

It can be succinctly described by the following set of rules:
1. write a “single” unit test describing an aspect of the program
2. run the test, which should fail because the program lacks that feature
3. write “just enough” code, the simplest possible, to make the test pass
4. “refactor” the code until it conforms to the simplicity criteria
5. repeat, “accumulating” unit tests over time

Watch this arguably funnier video to learn more about TDD: [Introduction to Test Driven Development](https://www.youtube.com/watch?v=Jv2uxzhPFl4)

## A Programming Language: Kotlin

Kotlin is a modern but already mature programming language designed to make developers happier.

We use Kotlin for our server-side development, and we are very happy with it. It's optional to use Kotlin to solve our
coding challenge, but the code boilerplate is already written for you in Kotlin, so you can focus on solving the problem.

Learning Kotlin couldn't be easier with Kotlin's interactive tour:

1. [Variables](https://kotlinlang.org/docs/kotlin-tour-hello-world.html#variables)
2. [Basic types](https://kotlinlang.org/docs/kotlin-tour-basic-types.html)
3. [Collections](https://kotlinlang.org/docs/kotlin-tour-collections.html)
4. [Control flow](https://kotlinlang.org/docs/kotlin-tour-control-flow.html)
5. [Functions](https://kotlinlang.org/docs/kotlin-tour-functions.html)

On top of that, you can also experiment and practice your Kotlin skills in this online playground:
- [Kotlin online Playground](https://play.kotlinlang.org/)

Here is a compressive blog that explains the [reasons why Kotlin is a great language to learn](https://shakuro.com/blog/reasons-to-start-learning-kotlin-in-2023).

## Version Control With Github

You've probably heard of Github before, but what is it exactly? Github is a code hosting platform for version control 
and collaboration. It lets you and others work together on projects from anywhere. Simply put, Github is a social
network for developers.

### What is version control?

You might wonder what is "version control" and why there is a whole platform dedicated to it. Well, version control is
a system that records changes to a file or set of files over time so that you can recall specific versions later. This 
tool is extremely useful for many reasons, and this is why version control is a **critical component** of any software 
team's workflow in professional settings across the world.

If there is one thing that is an assured positive investment in this document, it is understanding version control, so
let's break down the concept of version control into simple terms:

Imagine you're working on a very important document, like a book. You write a bit every day. But one day, you decide you
want to change a large part of the book. You spend hours rewriting and editing. The next day, you decide you liked it 
the way it was before. Unfortunately, there's no easy way to get back to the previous version of your book. This is 
where version control comes in.

Version control, in its essence, is like a powerful 'undo' button. It keeps track of all the changes made in a file or 
a set of files over time so that you can recall specific versions later.

Let's apply this idea to software development:

- **Managing changes**: When developing software, you often need to try out new ideas while not messing up your working 
  code. Version control allows you to do that. You can take a snapshot of your code at any point in time, and then make 
  changes. If the changes work out, great! If not, you can easily revert back to your previous code snapshot.

- **Collaboration**: Version control also becomes crucial when you're working with a team. If everyone is changing code 
  at the same time, it can become chaotic and conflicting. Version control helps manage this chaos. Everyone can work on 
  their own "version" of the software, and then these different versions can be merged together.

- **History & accountability**: Version control records who made what changes and when, which helps if you need to find 
  out when a bug was introduced or who might be the best person to fix it.

In summary, version control is like a time machine. It lets you go back in time (to recover old versions of your work), 
see the future (what changes others have made that you might need to incorporate), and helps you manage the present 
(allowing multiple people to work together without stepping on each other's toes).

### Where does Github come in?

Github is a platform that hosts Git repositories. If you're not familiar with Git, it is a free and open source
distributed **version control system** designed to handle everything from small to very large projects with speed and
efficiency.

So it's just a nice layer on top of Git that makes it easier to use and collaborate on projects. It also adds a lot of
social features that make it easy to follow projects, developers, and even contribute to open source projects.

This project is hosted on Github, and the Wiki documentation you're reading now is also hosted on Github!

Here is a little promotional video: [What is Github?](https://www.youtube.com/watch?v=pBy1zgt0XPc)  

# The Firmament Challenge

Finally, we get to the fun part! The Firmament Challenge is a coding challenge that will test your problem-solving
skills, your ability to analyse requirements, and your ability to work with others. The goal is not to produce
working code, but to demonstrate your thought process and what you've learned in this document.

## The Challenge

You are hired for a new project at Firmament. Firmament is a Broadband and Telecommunications company that provides
services to customers in the UK. They have gained a lot of popularity in the last few years, and they are now looking
to automate their manual ordering processes to improve their efficiency.

You're tasked to work on the server-side logic of the project. The piece of logic to develop is responsible for 
processing orders and sending them to the appropriate teams for fulfilment. 

The challenge details can be found here: [Challenge - The Firmament Project](https://github.com/u-ways/software-engineering-workexperience/blob/main/docs/challenge_-_the_firmament_project.md)

Given your acquired knowledge of Agile, SDLC, and XP, you should try to:
- Create an epic, stories, and story tasks out of the project requirements document.
- Before starting to write code, uphold a kick-off ceremony with your team (us). 
- If you're attending with another person, try to pair program.
- If you're feeling ambitious try to use TDD while solving the challenges.
- Maybe also use version control through GitHub.
- At the end of the day, we can hold a sign-off ceremony to review the work done and had it over to a tester.

Try to use Kotlin to solve the challenge, or use a different programming language that you're more
comfortable with. The choice is yours!

If you have any questions, please don't hesitate to ask us. We're here to help!

## The Solution

A sample solution to the challenge will be shared at the end of the session. We will also share our thought process, 
and how we approached the challenge.

___

