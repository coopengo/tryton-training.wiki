## Tryton framework training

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

### Training steps

- [Step 1](4.4/step1)
- [Step 2](4.4/step2)

### Tryton theory

For a pure theory on trytond's behavior, quirks, and all, a full article is
available [here](theory/Home). It is not recommended to read it at first, but
will be helpful to better understand some more advanced features later on.
