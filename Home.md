## Tryton framework training (4.4)

This repository aims to give you a basic understanding of the
[tryton](https://www.tryton.org/) framework.  After completing this training,
you will be able to:

- Understand how to implement a data model using tryton
- Design views, with dynamicity
- Fine tune tryton fields
- Write wizards to ease user input

### How to use this repository

Using this module requires a basic [git](https://git-scm.com/) understanding.
If you are not familiar with, you should start with training on git,
[here](https://try.github.io) or
[here](https://www.codecademy.com/fr/learn/learn-git).
If you just want the minimum, you can use this [cheat sheet](git-cheat-sheet)
to find your way around.

Also, tryton uses a database server (usually
[PostgreSQL](https://www.postgresql.org/)) and requires that you know your way
around a SQL database, know how to perform slightly complex qeries (using
``joins``, ``having`` clauses, etc...), and what transactions are. You may
complete this [tutorial](https://www.codecademy.com/learn/learn-sql) to refresh
your skills if needed.

Obviously, tryton being a [python](https://www.python.org/) framework, a
minimum python knowledge is expected as well, though it is not necessary to
master all its subtleties.

When starting your training, you will need to:
- Install a tryton development environment
- Clone the training repository alongside it
- Create a database to work on

The guideline of the module is to show you how a library management module
suite could be created using the tryton framework, and explain how everything's
done along the way. The final steps will include maintenance oriented exercises
and some extension work.

For each step, you will write code following the supplied instructions. When
completing the step, you will be able to compare your code against a reference
implementation, which should allow you to analyze the differences and hopefully
understand where you went wrong. There will sometimes be references to the
[Tryton documentation](http://doc.tryton.org), in which case it is highly
recommended to read what is referenced there.

Standard step order:
- Update to **stepX** git branch
- Read the step contents, writing code in your working folder as required
- Compare against the **stepX_completed** git branch, and check for
    differences. If there are any, analyze them by replaying the step contents
    until you find it
- Do you homework. The solution will be available in **stepX_homework**, with
    an explanation on the answer and rationale behind decisions in the
    referenced wiki page
- Go to next step

*Note: you may do "more" in your homework if you feel like it. At least check
that you can update your module (and view / test your changes once you went
through the UI steps of the module). However, when starting a new step, it is
recommanded to start from a fresh checkout of the associated git branch. This
means losing what you wrote that was not asked for in the homework*

### Training steps

The training is written for the **4.4** version of tryton.

- [Step 1 - Module overview](4.4-step1)
- [Step 2 - Link models together](4.4-step2)
- [Step 3 - Adding data to fields](4.4-step3)
- [Step 4 - User Interface](4.4-step4)
- [Step 5 - Function fields](4.4-step5)
- [Step 6 - Domains and states](4.4-step6)
- [Step 7 - Advanced dynamicity](4.4-step7)
- [Step 8 - Wizards](4.4-step8)
- [Step 9 - One last thing](4.4-step9)
- [Step 8 - Overriding a module](4.4-step10)

### Tryton theory

For a pure theory on trytond's behavior, quirks, and all, a full article is
available [here](theory/Home). It is not recommended to read it at first, but
will be helpful to better understand some more advanced features later on.
