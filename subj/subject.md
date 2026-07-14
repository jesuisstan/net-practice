# NetPractice

_Summary: Discover the basics of networking._

# Introduction

This activity is a general practical exercise designed to introduce you to the basics of
**computer networking**. You will learn how to configure **IP addresses** , connect devices
through a **router** , and understand the role of a **gateway** within a network.

# General guidelines

You will configure small-scale networks. To do so, it is necessary to understand how
**TCP/IP addressing** works, including concepts such as the **subnet mask** and the **de-
fault gateway**.

You must complete 10 levels (i.e., 10 exercises), create explanation files with breaf but clear, even for an amateur, discription why it should be this way, add screenshot files with properly field-in task props, submit them to the belonging folder corresponding level (task). Descriptions should be in both english and russian.

```
Repository layout (where everything actually lives):

  net-practice/
  ├── README.md              the project README (see "Readme Requirements" below)
  ├── subj/                  subject text, reference screenshots, and the training app
  │   ├── subject.md
  │   ├── Screenshot-01.png
  │   ├── Screenshot-02.png
  │   └── net_practice_starting/  the training interface + run.sh (untouched, as provided)
  └── level-01/ … level-10/  one folder per level, each containing:
        ├── explanation.md          bilingual (EN + RU) write-up of the fix
        ├── Screenshot-levelXX.png  screenshot of the level with all goals OK
        └── levelN.json             the config exported via "Get my config"
```


```
In this activity, the networks you will work with are simulated
and are not real networks. They will be available via a training
interface that you will open in your web browser.
```

# Mandatory part

This project involves solving **networking problems** to make a network function prop-
erly.

- First, check the file attached to the project’s page in the folder ./net_practice_starting (inside this subj/ folder).
- In this folder, run therun.shfile. This shell script will launch a web server and open your preferred web browser to the dedicated page.
- This interface should open in your web browser. Example is on Screenshot-01.png


```
Due to technical design and security constraints on various web
browsers, it is required to use a local web server to deliver
NetPractice’s web pages. If the “run.sh” script does not function
properly, you can access the project manually: first run “python3 -m
http.server 49242” (you may change the port number), then in your web
browser navigate to the URL “http://localhost:49242” (or any other
port you may have chosen).
```
As mentioned on the page:

- You can practice by entering your login in the field to use your personal configuration. my login is "acaren"
- Alternatively, you can use the "evaluation" tab to generate a random configuration, also suitable for evaluations.

There are 10 levels available for training. Below is an example: check file Screenshot-02.png

For each level, a non-functioning **network diagram** is displayed.

At the top of your window, you will see one or more objectives that you must achieve by
adjusting the available configuration so that the network functions properly. There are
two buttons you can use:

- **[Check again]** to verify whether your configuration is correct.
- **[Get my config]** to download your configuration whenever you need to; you will need it when submitting your assignment. Store it in the folder dedicated to that level number, i.e. `level-XX/` at the repository root (see the repository layout above).

When you have successfully completed a level, a new button will appear. Click this button to proceed to the next level.


```
Before moving to the next level, don’t forget to export your
configuration using the Get my config button so you can add it to
the corresponding level-XX/ folder at the repository root.
```

At the bottom of the page, you will see logs. They can help you understand why your configuration is incorrect, for example, if a **gateway** is missing or an **IP address** is invalid.

Here is an example of the type of exercise you will work on:

To succeed, modify the unshaded fields until your **network configuration** is correct.


To complete this assignment, it is strongly recommended that you understand how **ad-dressing** works in a network that includes devices such as **routers** and **switches**. Read about **TCP/IP addressing** to strengthen your understanding of these concepts.


# Readme Requirements

A README.md file must be provided at the root of the project. Its purpose is
to allow anyone unfamiliar with the project (peers, staff, recruiters, etc.) to quickly
understand what the project is about, how to run it, and where to find more information
on the topic.
The README.md must include at least:

- The very first line must be italicized and read: _This project has been created as part_
    _of the 42 curriculum by <login1>._
- A “ **Description** ” section that clearly presents the project, including its goal and a
    brief overview.
- An “ **Instructions** ” section containing any relevant information about compilation,
    installation, and/or execution.
- A “ **Resources** ” section listing classic references related to the topic (documen-
    tation, articles, tutorials, etc.), as well as a description of how AI was used —
    specifying for which tasks and which parts of the project.

```
➠ Additional sections may be required depending on the project (e.g., usage
examples, feature list, technical choices, etc.).
```
_Any required additions will be explicitly listed below._

- The **Resources** section must explicitly mention the networking concepts studied,
    such as **TCP/IP addressing** , **subnet masks** , **default gateways** , **routers and**
    **switches** , **OSI layers** , etc.
- The **Instructions** section must explain how to run the training interface (e.g.,
    usingrun.sh), how to export configurations, and submission requirements.
- **Submission details** must state that 10 exported configuration files (one per level)
    must be placed in each level's own `level-XX/` folder at the repository root (no
    root-level duplicates).


```
Your README must be written in English.
```