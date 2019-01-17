# Step 8 - Homework correction

## Creating the states

There shoud be five states in the wizard:
- ``check_authors``, a transition that will validate that all selected books
    have the same authors
- ``select_main``, a view that will display all selected books to the user, and
    allow him to chose in which one of those the others will be merged
- ``check_compatibility``, another transition which will analyze the books vs
    the main book, and warn the user of the fields with differences
- ``preview`` will show the main book informations, and allow to go bak to the
    ``select_main`` state or complete the fusion process
- ``merge`` will be the final transition, that effectively merges the books

Do not forget to set ``start_state`` to the name of the first step
(``check_authors``), and to register the wizard in ``__init__.py``

## Adding the entry point

The xml for the wizard is very similar to that of the "Create exemplaries"
wizard:
``` xml
<!-- ############## -->
<!-- # Fuse Books # -->
<!-- ############## -->
<record model="ir.action.wizard" id="act_fuse_books">
    <field name="name">Fuse Books</field>
    <field name="wiz_name">library.book.fuse</field>
</record>
<record model="ir.action.keyword" id="act_fuse_books_keyword">
    <field name="keyword">form_action</field>
    <field name="model">library.book,-1</field>
    <field name="action" ref="act_fuse_books"/>
</record>
```

## Check Authors

State definition:
``` python
check_authors = StateTransition()
```
State code:
``` python
def transition_check_authors(self):
    if Transaction().context.get('active_model', '') != 'library.book':
        self.raise_user_error('invalid_model')
    Book = Pool().get('library.book')
    books = Book.browse(Transaction().context.get('active_ids'))
    if len({x.author for x in books}) != 1:
        self.raise_user_error('multiple_authors')
    return 'select_main'
```
We use ``browse`` to convert the selected ids to book instances

## Select Main

State definition:
``` python
select_main = StateView('library.book.fuse.select_main',
    'library.fuse_select_main_view_form', [
        Button('Cancel', 'end', 'tryton-cancel'),
        Button('Preview', 'check_compatibility', 'tryton-go-next',
            default=True)])
```
Model definition:
``` python
class FuseBooksSelectMain(ModelView):
    'Fuse Books Select Main'
    __name__ = 'library.book.fuse.select_main'

    main_book = fields.Many2One('library.book', 'Main Book', required=True
        domain=[('id', 'in', Eval('selected_books'))])
    selected_books = fields.Many2Many('library.book', None, None,
        'Selected books', readonly=True)
    number_of_exemplaries = fields.Integer('Number of exemplaries',
        readonly=True)
```
Note how we use a domain on the "possible values" for the ``main_book`` field.
This is a common pattern when developing with tryton. In wizard we rely on
"real" fields, in models, if there is no simple way to write a domain, on
``Function`` fields.

View contents:
``` xml
<?xml version="1.0"?>
<form>
    <label name="main_book"/>
    <field name="main_book" widget="selection" colspan="3"/>
    <label name="number_of_exemplaries"/>
    <field name="number_of_exemplaries" colspan="3"/>
    <field name="selected_books" colspan="4"/>
</form>
```
State Code:
``` python
def default_select_main(self, name):
    if self.select_main._default_values:
        return self.select_main._default_values
    Book = Pool().get('library.book')
    books = Book.browse(Transaction().context.get('active_ids'))
    return {
        'selected_books': [x.id for x in books],
        'main_book': Transaction().context.get('active_id'),
        'number_of_exemplaries': sum(x.number_of_exemplaries for x in
            books),
        }
```
Here we get all our data from the transaction's context. As explained in the
training part before, we make sure that we do not overwrite existing values
(since we may have to go "back" to the state, this might happen, and we would
not want to delete user input).

## Check Compatibility

State definition:
``` python
check_compatibility = StateTransition()
```
The state code is a little complicated since we want to merge "cleverly", not
just override all values with that of the main book. Yours may be better, this
one is just a possible implementation:
``` python
def transition_check_compatibility(self):
    values = self._get_merge_values()
    bad_matches = [k for k, v in values.iteritems() if not v[1]]
    if bad_matches:
        self.raise_user_warning('bad_matches_warning' + str(
                self.select_main.main_book.id), 'bad_matches',
            {'fields': ', '.join(bad_matches)})
    return 'preview'

def _get_merge_fields(self):
    return ['isbn', 'editor', 'genre', 'summary', 'description',
        'publishing_date', 'cover', 'page_count', 'edition_stopped',
        'author']

def _get_merge_values(self):
    result = {}
    for fname in self._get_merge_fields():
        main_value = getattr(self.select_main.main_book, fname, None)
        for book in self.select_main.selected_books:
            book_value = getattr(book, fname, None)
            if book_value is None:
                continue
            if main_value is None:
                main_value = book_value
                continue
            if main_value == book_value:
                continue
            result[fname] = (main_value, False)
            break
        else:
            result[fname] = (main_value, True)
    return result
```
Here, the ``_get_merge_fields`` method is used to allow for later overrides. We
want to be able to add another field to the list of fields to merge easily. The
``_get_merge_values`` method is separated from the transition's contents
because we will use it when defining the defaults in the preview, and doing the
actual merge. We do not touch the ``title`` field because it is necessarly
different since there is a unicity constraint.

The warning was defined in the ``_error_messages`` attributes, the same way
standard errors are:
``` python
'bad_matches': 'The following fields will not be a perfect '
'match: %(fields)s',
```
The ``%(<name>)s`` allows to use a dictionary (``{'<name>': <value>}``) rather
than a tuple to pass parameters.

*Note*: Warnings are raised more or less the same way that errors are. The
difference is that we need to provide a unique (as much as possible) identifier
(the first parameter) so that we can find it "back" when the user decide to go
ahead. Here we add the main book's id as a string to the warning name, but in
other cases you may have to find another way.

## Preview

State definition:
``` python
preview = StateView('library.book.fuse.preview',
    'library.fuse_preview_view_form', [
        Button('Previous', 'select_main', 'tryton-go-previous'),
        Button('Cancel', 'end', 'tryton-cancel'),
        Button('Merge', 'merge', 'tryton-go-next', default=True)])
```
State Model:
``` python
class FuseBooksPreview(ModelView):
    'Fuse Books Preview'
    __name__ = 'library.book.fuse.preview'

    final_book = fields.One2Many('library.book', None, 'Final book',
        readonly=True)
    number_of_exemplaries = fields.Integer('Number of exemplaries',
        readonly=True)
```
This may seem weird (why a ``One2Many``???), but there is a rationale behind
it. We want to display how the final book will look like, but we do not want to
create it yet. So we are going to create a book "on the fly", and display it to
the user using a custom view. ``One2Many`` fields are the only one that allow
to "inline" the contents of a model in a view, so that's how we will do it.

*Note*: We could have used the ``libary.book`` model as the state view model,
however this is not ideal because for instance the ``number_of_exemplaries``
field could not be displayed

View contents:
``` xml
<?xml version="1.0"?>
<form>
    <field name="final_book" colspan="4" mode="form"/>
    <label name="number_of_exemplaries"/>
    <field name="number_of_exemplaries" colspan="3"/>
</form>
```
Here we use the ``mode`` parameter to force a form view (we know there will
only be one element in the list, so no need to display the tree view).

State code:
``` python
def default_preview(self, name):
    book = {k: v for k, (v, _) in self._get_merge_values().iteritems()}
    for fname in ['editor', 'author', 'genre']:
        book[fname] = book[fname].id if book[fname] else None
    book['title'] = self.select_main.main_book.title
    return {
        'final_book': [book],
        'number_of_exemplaries': self.select_main.number_of_exemplaries,
        }
```
Here we do not use the ``_default_values`` trick, because when the user go back
to the previous step, he may select another main book. In that case, we want to
recompute the preview values.
``` python
for fname in ['editor', 'author', 'genre']:
    book[fname] = book[fname].id if book[fname] else None
```
This loop is used to transform records to ids. Remember, ``book['editor']``
contains the value of ``main_book.editor``. It is a ``Many2One`` field, so its
value (when accessed this way) is a python object corresponding to a record of
the ``library.editor`` model. However, the ``default`` methods in wizards
cannot return python instances (they are meant to be send over the network to
the client), so we must get their ``id``. That's the point of this loop.

## Merge

State definition:
``` python
merge = StateTransition()
```
State code:
``` python
def transition_merge(self):
    pool = Pool()
    Book = pool.get('library.book')
    Exemplary = pool.get('library.book.exemplary')
    book = self.select_main.main_book
    for fname, (value, _) in self._get_merge_values().iteritems():
        setattr(book, fname, value)
    book.save()
    other_books = [x for x in self.select_main.selected_books if x != book]
    Exemplary.write(sum([list(x.exemplaries) for x in other_books], []),
        {'book': book.id})
    Book.delete(other_books)
    return 'end'
```
This is the method in which the actual merging is done. We start by updating
the main book with the merged values:
``` python
    for fname, (value, _) in self._get_merge_values().iteritems():
        setattr(book, fname, value)
    book.save()
```
Then we update the book field of all the exemplaries bound to the "other" books
to reference the main book. That will make the ``exemplaries`` field of the
main book hold all exemplaries, since the reverse ``Many2One`` field is
``book``.

The ``write`` methods takes a list of instances as first parameter (which is
built using the ``sum`` function), and a dictionary containing modifications to
write on it. Here, the only value we want to write is the ``book`` field to
**change ownerwhip** of the exemplaries.

*Note*: The write method actually accept as many parameter as you want, as
follow: ``write(records1, {data1}, records2, {data2}, etc...)``. This allows to
optimize writing by doing only one validation pass on all records

## Refresh the view

If you use the wizard as it is written here, you will note that on completing
the wizard, an error message pops up: "You cannot read the record XXX because "
"it does not exist".

This is because when the wizard is completed, it will try to re-read the
records that were selected. However, since we merged records, at least one of
them was deleted. So the client, trying to read it, fails.

Fortunately, it is possible to instruct the client to fully refresh the view on
wizard completion. It will thus perform the search again, and obviously our
deleted books will not appear anymore. This can be done by writing:
``` python
def end(self):
    return 'reload'
```
The ``end`` method will be executed once the wizard is deleted (that is, after
it is completed). Its return value will be sent to the client as an action to
be performed. The possible actions are available
[here](http://doc.tryton.org/4.4/trytond/doc/topics/views/index.html#button)
