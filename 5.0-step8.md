# Step 8 - Wizards

Wizards are used for complex treatments that require some user input **that
will not be stored in a model**. There are multiple use cases for wizards:
- Ease creation of complex models
- Generate data from a few user-fed inputs
- Trigger complex treatments that require user input

For this step, we will create a simple wizard to help creating multiple
exemplaries of a given book in the system. This wizard will prompt the user for
the number of exemplaries that should be created, a base ``identifier`` value
from which the new exemplaries identifiers will be calculated, as well as an
optional acquisition date / price.

## Wizard structure

Add a new file in your working directory, named ``wizard.py``, and fill it
with:
``` python
from trytond.model import ModelView
from trytond.wizard import Wizard, StateView, StateTransition, StateAction
from trytond.wizard import Button

__all__ = [
    'CreateExemplaries',
    'CreateExemplariesParameters',
    ]


class CreateExemplaries(Wizard):
    'Create Exemplaries'
    __name__ = 'library.book.create_exemplaries'


class CreateExemplariesParameters(ModelView):
    'Create Exemplaries Parameters'
    __name__ = 'library.book.create_exemplaries.parameters'
```
Do not focus on the details of the ``from trytond.wizard`` imports. Just note
that all wizard-related imports are from ``trytond.wizard``.

For now, it looks very much the same than simple model creations, as already
seen in [step 1](5.0-step1). You will notice that
``CreateExemplariesParameters`` only inherits from ``ModelView`` and not
``ModelSQL``.

Let's update the ``__init__.py`` file. Import ``wizard``, then add the
following:
``` python
Pool.register(
    wizard.CreateExemplaries,
    module='library', type_='wizard')
```
As you can see, wizards must be registered differently than standard models
are. This means that a given ``__name__`` can be used for both a wizard and a
model (again, not recommanded unless you love debugging). So remember when we
tried to get the python class for a model by using
``Pool().get('<__name__>')``? For wizard (if you need to, it is not very
frequent), that would be ``Pool().get('<__name__>', type='wizard')``.

Do not forget to add the ``CreateExemplariesParameters`` class in the "model"
``register``.

**Naming**: Wizard ``__name__``s should usually be composed of the model the
wizard will work on (``library.book``), then the action which will be performed
(``create_exemplaries``). The action will usually be a verb.

Now add a new ``wizard.xml`` file (remember to add it in ``tryton.cfg`` in the
``xml`` section!):
``` xml
<?xml version="1.0"?>
<tryton>
    <data>
        <!-- ###################### -->
        <!-- # Create Exemplaries # -->
        <!-- ###################### -->
        <record model="ir.action.wizard" id="act_create_exemplaries">
            <field name="name">Create Exemplaries</field>
            <field name="wiz_name">library.book.create_exemplaries</field>
        </record>
        <record model="ir.action.keyword" id="act_create_exemplaries_keyword">
            <field name="keyword">form_action</field>
            <field name="model">library.book,-1</field>
            <field name="action" ref="act_create_exemplaries"/>
        </record>
        <!-- ################################# -->
        <!-- # Create Exemplaries Parameters # -->
        <!-- ################################# -->
        <record model="ir.ui.view" id="create_exemplaries_parameters_view_form">
            <field name="model">library.book.create_exemplaries.parameters</field>
            <field name="type">form</field>
            <field name="name">create_exemplaries_parameters_form</field>
        </record>
    </data>
</tryton>
```
The ``CreateExemplariesParameters`` part should be easy to understand, it is a
simple form view declaration. Let's focus on the wizard part above.
``` xml
<record model="ir.action.wizard" id="act_create_exemplaries">
    <field name="name">Create Exemplaries</field>
    <field name="wiz_name">library.book.create_exemplaries</field>
</record>
```
The ``ir.action.wizard`` model may remind you of the ``ir.action.act_window``
we created in [step 4](5.0-step4). As we mentionned at that time, there are
different action types in tryton, and ``ir.action.wizard`` is another one. It
has two fields, ``name`` which will be used to show it to the user, and
``wiz_name`` which is the ``__name__`` of the wizard to which this action is
bound.

So this record effectively creates an action which (hopefully) will trigger the
execution of our wizard.
``` xml
<record model="ir.action.keyword" id="act_create_exemplaries_keyword">
    <field name="keyword">form_action</field>
    <field name="model">library.book,-1</field>
    <field name="action" ref="act_create_exemplaries"/>
</record>
```
Contrarly to what it may loooks like, ``ir.action.keyword`` is not another type
of action. Keywords are used to add entries in the toolbar of the client (and
in the right-click menu). Its parameters are:
- ``keyword``: What triggers the keyword. ``form_action`` means that a button
    will be added in the ``Action`` menu in the client, and that clicking on
    that button will trigger the action. There are other possible values you
    can [read about in the
    documentation](http://doc.tryton.org/projects/server/en/5.0/topics/actions.html?highlight=form_action#keyword),
    the most common being ``form_action`` and ``form_relate`` (about which we
    will talk about later)
- ``model``: The model on which the trigger will be placed. Here the model is
    ``library.book``, so the keyword will be added to the ``Action`` menu for
    this model. The ``-1`` is used to match all records. Very rarely, you may
    want to tie the action to a specific record by setting its id here, but
    there are very few use cases for this
- ``action``: The action that should be executed when the keyword is triggered.
    No surprise here, it will be the ``ir.action.wizard`` we defined just
    before

Create a skeleton for the ``view/create_exemplaries_parameters_form.xml`` file
as we did in [step 1](5.0-step1):
``` xml
<?xml version="1.0"?>
<form>
</form>
```
You should now be able to update your database, and when a book is selected, a
new action named ``Create Exemplaries`` should be available.

## States

Open ``wizard.py`` and add the following under the ``CreateExemplaries`` class:
``` python
start_state = 'parameters'
parameters = StateView('library.book.create_exemplaries.parameters',
    'library.create_exemplaries_parameters_view_form', [
        Button('Cancel', 'end', 'tryton-cancel'),
        Button('Create', 'create_exemplaries', 'tryton-go-next',
            default=True)])
create_exemplaries = StateTransition()
open_exemplaries = StateAction('library.act_exemplary')
```
First of all, you will notice that Wizards do not have fields, but states. If
you are familiar with the [state machine
principle](https://en.wikipedia.org/wiki/Finite-state_machine), you should
quickly understand. If you are not, here is a summary. A wizard is **defined**
by a list of states. Only certain paths are allowed to go from one state to
another, they are specified depending on the state type. So let's explain:
``` python
start_state = 'parameters'
```
The ``start_state`` attribute is a special attribute of wizards, to define
**the name of the first state**. Here we set it to ``'parameters'``:
``` python
parameters = StateView('library.book.create_exemplaries.parameters',
    'library.create_exemplaries_parameters_view_form', [
        Button('Cancel', 'end', 'tryton-cancel'),
        Button('Create', 'create_exemplaries', 'tryton-go-next',
            default=True)])
```
The ``StateView`` class is the one that you would most likely associate to a
state. The point of those type of states is to display something to the user.

The **first parameter** is the ``__name__`` of the model that will be used for
the view. Tryton can only display informations by showing a view, which
**must** be based on a model (inheriting from ``ModelView``). The point of the
``parameters`` state is to ask the user for the different informations that
will be needed to create the exemplaries, so we need to create a new model
(``CreateExemplariesParameters``) on which we are going to define the
associated fields, and the view to display them.

The **second parameter** is the XML id of the view that must be used to display
the model. As we already said, the full xml id of an entity is composed of the
module in which it was defined, plus its ``id`` in the xml file. Basically,
``<module>.<id_in_module>``. Here the module is ``library``, and the id is
``create_exemplaries_parameters_view_form``, that of the form view we added in
the ``wizard.xml`` file. With this, the client will be able to know what to
display, and which view to use.

The **third parameter** is the list of the buttons that will appear at the
bottom of the view. Those buttons are instances of the
``trytond.wizard.Button`` class, which accepts four parameters:
- The string under which the button will appear
- The name of the state which should be executed when the button is clicked
- The icon which should be displayed on the button
- Optionally, whether the button should be focused by default

**Warning**: The ``Button`` class is only used in wizards, adding buttons on
"normal" views is possible, but done another way

Here, the two buttons we added are used to go to ``'end'`` or
``'create_exemplaries'``. ``'end'`` is a special state, which terminates the
wizard. It is usually a good idea to have a ``'end'`` button in all state
views, so that the user does not feel blocked.
``` python
create_exemplaries = StateTransition()
```
This is the state which will be triggered by clicking the ``Create`` button on
the ``parameters`` state view. The ``StateTransition`` class takes no
parameters, and is "pure code". Basically, when a ``StateView`` will show
something to the user and wait for its input, a ``StateTransition`` is a
transient state that will never require anything from the user. We will detail
how it work later.
``` python
open_exemplaries = StateAction('library.act_exemplary')
```
This final state is not "referenced" by any other state, but no worry, we will
show later how the ``create_exemplaries`` state will trigger it later.
``StateAction``s are used to trigger actions (...) on the client. Its parameter
looks a lot like the second parameter of a ``StateView``. Indeed, it is a
reference to an entity that was created by xml. Well actually, we will make it
be created now. Add the following under the ``Exemplary`` section of
``library.xml``, below the view definitions:
``` xml
<record model="ir.action.act_window" id="act_exemplary">
    <field name="name">Exemplaries</field>
    <field name="res_model">library.exemplary</field>
</record>
<record model="ir.action.act_window.view" id="act_exemplary_view_list">
    <field name="sequence" eval="10"/>
    <field name="view" ref="exemplary_view_list"/>
    <field name="act_window" ref="act_exemplary"/>
</record>
<record model="ir.action.act_window.view" id="act_exemplary_view_form">
    <field name="sequence" eval="20"/>
    <field name="view" ref="exemplary_view_form"/>
    <field name="act_window" ref="act_exemplary"/>
</record>
```
You should have no problem understanding this by now. Note that we did not
create a menu to display exemplaries, it is not yet necessary.

Back to our ``StateAction``. The ``library.act_exemplary`` is now a
``ir.action.act_window``. What that means is that when the ``open_exemplaries``
state will be executed, it will trigger the ``act_exemplary`` action we just
added, opening a new tab showing exemplaries. The idea is to show the
exemplaries our user will have created after the wizard completes, we will
explain later how we can explain to tryton which exemplaries we want to show.

Our wizard now have all the states it will need, and hopefully the purpose of
each state is now clear:
- ``parameters`` will be used to ask the user for input
- ``create_exemplaries`` will actually create the records based on this input
- ``open_exemplaries`` will show the nexly created records to the user

Let's make it work !

## Making it work

### Parameters

First of all we will add some fields on the
``libraray.book.create_exemplaries.parameters`` model (you will first have to
import ``fields`` from ``trytond.model``):
``` python
book = fields.Many2One('library.book', 'Book', readonly=True)
number_of_exemplaries = fields.Integer('Number of exemplaries',
    required=True, domain=[('number_of_exemplaries', '>', 0)],
    help='The number of exemplaries that will be created')
identifier_start = fields.Char('Identifier start', required=True,
    help='The starting point for exemplaries identifiers')
acquisition_date = fields.Date('Acquisition Date')
acquisition_price = fields.Numeric('Acquisition Price', digits=(16, 2),
    domain=[('acquisition_price', '>=', 0)],
    help='The price that was paid per exemplary bought')
exemplaries = fields.Many2Many('library.book.exemplary', None, None,
    'Exemplaries')
```
A few notes on those fields:
- There is no need for ``Function`` fields in *pure view* models
- For ``XXXtoMany`` fields, the declaration is similar to that of ``Function``
    fields, i.e. there is no need to specify the reverse fields (they are
    usually set to ``None`` or ``''``)
- For ``Many2One`` fields, there is no need to set the ``ondelete`` parameter,
    since there is no storage in the database

You can now udpate ``view/create_exemplaries_parameters_form.xml``:
``` xml
<form>
    <label name="book"/>
    <field name="book" colspan="3"/>
    <label name="number_of_exemplaries"/>
    <field name="number_of_exemplaries"/>
    <label name="identifier_start"/>
    <field name="identifier_start"/>
    <label name="acquisition_date"/>
    <field name="acquisition_date"/>
    <label name="acquisition_price"/>
    <field name="acquisition_price"/>
    <field name="exemplaries" invisible="1"/>
</form>
```
**Warning**: When writing state views, it is important that **all fields are
displayed in the view**. You can hide them (using ``invisible="1"`` if
required), but you **must** include them. The reason is that as the model is not
stored in the database, the only informations that persist when going from
state to state in a wizard is those that were send to the view. So forgetting
to set one in the view may cause some nice debugging, with data seemingly
disappearing when going from one state to another...

*Note*: You *can* use ``ModelSQL`` models as state views. However it is not
recommanded because you have to cope with the constraints of those models,
which are usually far more restrictive than what you want / need for a pure
user input

Now you can update your database, then execute the ``Create Exemplaries``
action on a book: the form view we just wrote should pop into view. Let's give
it some proper initialization.

Add the following imports:
``` python
import datetime

from trytond.transaction import Transaction
```
then under **``library.book.create_exemplaries``** (the wizard, not the view):
``` python
@classmethod
def __setup__(cls):
    super().__setup__()
    cls._error_messages.update({
            'invalid_model': 'This action should be started from a book',
            })

def default_parameters(self, name):
    if Transaction().context.get('active_model', '') != 'library.book':
        self.raise_user_error('invalid_model')
    return {
        'acquisition_date': datetime.date.today(),
        'book': Transaction().context.get('active_id'),
        'acquisition_price': 0,
        }
```
The ``__setup__`` is similar to what we already saw, let's focus on the
``default_parameters`` method.

The same that [standard default methods](5.0-step7) are defined, defaults on
states are managed by creating methods named appropriately
``default_<state_name>``. Contrary to model defaults, default methods for
transitions are instance methods. ``self`` contains the current wizard
instance, which is used to access the data from previous states (as we will see
later on).

The first part of the default method is to check that the wizard was properly
called from a book:
``` python
if Transaction().context.get('active_model', '') != 'library.book':
    self.raise_user_error('invalid_model')
```
We already saw the ``Transaction`` object [earlier](5.0-step5) when we used it
to get a cursor on the database. Here we use it for something completely
different: acessing the ``context``

The ``context`` is a dictionary which hold data about the context (...) in
which the current code is being executed. You will typically find the current
user, the language used, data about date / number formatting, etc... You will
also found some information on where, in the client, the user was when he
clicked a button / triggered an action.

That is what we are interested about right now. The context contains three keys
that can be used in this fashion:
- ``active_model`` is the model which was currently displayed to the user. In
    our case, ``library.book``
- ``active_ids`` is the list of the ids of the records that were selected when
    the action was triggered
- ``active_id`` is the first of those records (or the only one if only one
    record was selected).

So here, we first make sure that the wizard was launched from the proper model
(we raise an error if it was not). Then we set the ``book`` field of our view
to the book that we were working on right before starting the wizard, as well
as a few other things.

The expected result from a default method in a wizard is a dictionary
containing the values of the fields of the view that is displayed to the user.
As for model defaults, the values for ``Many2One`` fields must be ids,
``One2Many``s must be list of dictionaries, and ``Many2Many``s lists of ids.

*Note: We could have used standard model defaults ont the
``library.book.create_exemplaries.parameters`` model, but the proper way for
wizards is usually to use the wizard's default method unless there is a good
reason not to (for instance if the state model is shared among multiple
wizards)*

### Transition

Now let's actually create our new exemplaries. You will need to import:
``` python
from trytond.pool import Pool
```
Add the following error in the ``library.book.create_exemplaries`` model:
``` python
'invalid_date': 'You cannot purchase books in the future'
```
Then finally:
``` python
def transition_create_exemplaries(self):
    if (self.parameters.acquisition_date and
            self.parameters.acquisition_date > datetime.date.today()):
        self.raise_user_error('invalid_date')
    Exemplary = Pool().get('library.book.exemplary')
    to_create = []
    while len(to_create) < self.parameters.number_of_exemplaries:
        exemplary = Exemplary()
        exemplary.book = self.parameters.book
        exemplary.acquisition_date = self.parameters.acquisition_date
        exemplary.acquisition_price = self.parameters.acquisition_price
        exemplary.identifier = self.parameters.identifier_start + str(
            len(to_create) + 1)
        to_create.append(exemplary)
    Exemplary.save(to_create)
    self.parameters.exemplaries = to_create
    return 'open_exemplaries'
```
Same as for the default method, the contents of a ``StateTransition`` is found
in an instance method named ``transition_<state_name>``. This method will be
called when the state is triggered, and should return **the name of the next
state**.

Here you can see how we can access the data that were fed by the user: all
state views are available as attributes of the wizard instance (``self``), so
accessing the ``book`` parameter of the ``parameters`` state is as easy as
writing ``self.parameters.book``.

The creation itself is not very interseting, you may just note how we use the
``save`` method on the ``Exemplary`` class to save all instances at once. We
could have written ``exemplary.save()`` in the loop, however doing it this way
is better optimized because there will be less database access and validation
cost.

*Note*: **saving many records at once is ususally as fast as saving a
single one**, so saving ten records one by one is roughly ten times slower than
saving them at once. Of course, for saving thousands of records, it is
recommanded to work by small "packets" of a few hundred records

The return statement instructs to open a new tab in the client with the list of
exemplaries. You can try it now. However you will note that all exemplaries are
created, not just those that were added. Too bad...

*Note*: Obviously, transition method may have different return values depending
on any kind of parameters (user input, selected data, time of day, etc.). You
can think of them as calculated branches in a flow graph

### Action

``StateAction``s can be any type of actions. For now, that means opening new
tabs in the client (``ir.action.act_window``) or... other wizards
(``ir.action.wizard``)? Yes, you can chain wizards this way.

For now, we will focus on making our current state action to properly filter
the exemplaries we just created rather than showing all exemplaries. Add the
following import to our module:
``` python
from trytond.pyson import PYSONEncoder
```
Then add this moethod in the wizard:
``` python
def do_open_exemplaries(self, action):
    action['pyson_domain'] = PYSONEncoder().encode([
            ('id', 'in', [x.id for x in self.parameters.exemplaries])])
    return action, {}
```
Since we already specified the action we want to use in the ``StateAction``
definition, the only whing we do is customization. There are multiple things
that can be done, but we will keep it simple for now.

As for ``default`` and ``transition`` methods, the customization of state
actions is done by defining a method named ``do_<state_name>``. It is an
instance method with an ``action`` parameter which contains the details of the
action that will be executed. As you can see, it is possible to modify the
values of the action to customize them. Here we set the ``pyson_domain`` key to
force a domain / constraint on the tab, which will make it display only the ids
matching the elements we juste created.

*Note: Here we must use the ``PYSONEncoder().encode`` statement to convert our
domain in a serializable version for the client. In [step 6](5.0-step6) we
explained how *PYSON* was a simple, serializable language, which can be shared
by both the client and the server, and is generally used to describe
constraints to the client. Here we are constraining the result of the view we
are working on, so the expected value is PYSON*

The expected return value of the method is a tuple with first, the description
of the action to execute (which was already generated from the action's
attributes and given as an argument), and a dictionary with additional data. In
our case, we just want to force the records that are displayed to those that
were created, so there is no need to do other modifications.

Technically, we could have ditched the ``create_exemplaries`` transition and
place its code inside ``do_open_exemplaries``, however that would have made
readabillity and possible override more complicated. As much as possible, the
``do_`` methods should only be used to customize the action as we just did.

## More on "defaults"

There are a few fields that should be noted when writing ``default`` methods
for state views.

First of all, when the view will be displayed to the user, ``on_change`` on the
model will be triggered for the fields whose value is set by default. It is
good because it allows to have all the code in a given place. however there is
a little drawback to this: the call order of the ``on_change`` methods is not
defined, which can make writing a robust code rather tricky. You should assume
that the order may vary from a client to another.

Second, ``default`` methods are called every time the view is displayed, **even
when it is not the first time it was**. So imagine that we had inserted a
"confirmation" state between ``parameters`` and ``create_exemplaries``. This
state wouls likely have a ``Previous`` button to switch back to the
``parameters`` state. Now as said above, the default method will be called
*again* for ``parameters``, and will so erase the ``acquisition_date`` and
``acquisition_price`` that were possibly modified by the user. Fortunately
there is a way to bypass this behavior by adding the following at the start of
the default method:
``` python
if self.parameters._default_values:
    return self.parameters._default_values
```
Basically, this says that if the ``parameters`` state already has some values,
just use them and do not go futher.

## Wizard use cases

Wizards do not necessarly have state views. You can imagine a wizard named
``library.book.fuse`` that would merge the selected books into one. There would
be no need to ask anything to the user (if the merge rules are clear), but it
would still have to  be a wizard (since we need to select multiple elements and
trigger an action on them). So this would be a wizard with a single
``StateTransition`` which would make the merging.

Similarly, you could have a wizard which would only open a tab with a
particular search tied to it, for which the parameters could be asked to the
user. This wizard would actually not "do" anything but show some data to the
user, filtered in a configurable way.

The core usage of wizards however is usually doing actions based on some user
input.

## Homework

Your homework for this step will be to create a wizard. From scratch. Here is
the pitch:
- We want to be able to fuse multiple books
- There should be an error if we try to fuse books from different authors
    together
- The user will be shown a screen with aggregate informations (total number of
    exemplaries) as well as the list of selected books. He will be able to
    choose the book into which all other will be merged
- Then the user will be alerted of the fields which do not match among all
    books, and be given the opportunity to abort. A field that "matches" is a
    field that is the same for all books in which it is set
- The next state will display the final informations that will be used for the
    book. That is the matching value, or that of the main book in case of
    conflicts
- Going on will effectively do the merging. This means updating the main book
    with the fused informations, then assigning all exemplaries to this main
    book.

Tips:
- The first state is not necessarly a state view
- For asking something to the user, you can use the [``raise_user_warning``
    method](http://doc.tryton.org/projects/server/en/5.0/ref/models/models.html?highlight=raise_user_warning#trytond.model.Model.raise_user_warning)
- You can use domains on fields of ``ModelView`` models
- You can convert ids to instance by using the ``browse`` method on the model
    and giving it a list of ids
- You can set "future" state view fields in transitions (
    ``self.<state_name>.<field_name> = <value>``)
- Do not forget to set the ``default`` attributes on view buttons, this is
    important in terms of user experience
- You can create temporary objects and display them in a wizard, using the
    ``One2Many`` field
- You can delete records by using ``<Model>.delete([records])``
- You can mass write records by using
    ``<Model>.write([records], {key: value})``
- You may have an error at the very end of your wizard about records thaat
    "cannot be read". Read the correction when you are at this point

This is a difficult and complex exercise. Try to follow the structure we used
in this step (first defining the structure, then writing the code, state by
state). The correction will focus on the python code, we will assume that the
``__init__.py``, ``wizard.xml`` and associated views will be properly handled.

The [correction](5.0-step8-correction) will be written the same way, so you can
safely go check it as you are working to check your progress, or if you are
stuck. Actually you should, writing a wizard is no easy stuff, so do not
hesitate. Try to do as much as you can alone, then go ahead with the
correction.

Once you are done, you can compare your code with that of the
``step8_homework`` branch for differences.

## What's next

You now know (almost) everything you may need to write a module. The next step
will focus on [small but useful features](5.0-step9) of tryton that you will
often help with the user experience.
