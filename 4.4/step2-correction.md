# Step 2 - Homework correction

## The ``editor`` field

You should have one more field on the ``library.author`` model. It should be
wisely named ``editor``, and be defined right before or after the existing
``genre`` field (since it is a data field).
``` python
editor = fields.Many2One('library.editor', 'Editor', ondelete='RESTRICT',
    required=True)
```
``ondelete`` should be to ``'RESTRICT'`` because once an editor edited a book,
it will remain as an editor whether he liked it or not.

``required`` should be ``True`` since every book is edited by someone. However
``False`` could be understandable for ancient books. Later on we will consider
it ``required``.

## The mystery structural field

The missing relation is that between authors and books.

A given book have one and only one author (there are exceptions to this of
course, but for the sake of simplicity we will stick to this).

So we add a new ``Many2One`` field on the ``library.book`` model, right at the
top because it is structure:
``` python
author = fields.Many2One('library.author', 'Author', required=True,
    ondelete='CASCADE')
```

## The other one

Since ``author`` is structural to books, we can (and should) define the
corresponding ``One2Many`` field:
``` python
books = fields.One2Many('library.book', 'author', 'Books')
```
