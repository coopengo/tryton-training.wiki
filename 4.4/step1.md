## Step 1

For this first step, you will need to checkout the associated git branch in the
training module:

``` bash
git checkout step1
```

This step will focus on explaining the file structure of a module, and its basic
components.

### Module structure

When checking out the branch, you will find the ``library`` module under the
``modules`` directory of your local copy of the training repository. For now
all files are empty, but that shall change shortly.

Here is the structure of a basic tryton module :

```
library
   ├─ tryton.cfg
   ├─ __init__.py
   ├─ library.py
   ├─ library.xml
   └─ view
        ├─ author_form.xml
        └─ author_list.xml
```

We are going to detail each and every one of those files, and start to build up
our module.

### The tryton.cfg file

Open the ``tryton.cfg`` file and write down the following:
```
[tryton]
depends:
    ir
    res
xml:
    library.xml
```

This file will be used by tryton to understand how it should install / upgrade
your module.

### depends

The ``depends`` section contains the modules on which your module
depends. Here we only specify the ``ir`` and ``res`` modules. Those modules are
the basic tryton modules, and are directly built into the server.

When your module extends models from other modules, or requires in any way that
another module be installed for your it to behave as intended, you should add
it there. There is no requirement on the module order, though for readability
purposes it is recommanded to order them depending on their level in the module
hierarchy (i.e. more general to more specific).

#### ir

The ``ir`` module stands for *Internal Resources*. It contains all the models
that are needed to manage the client interface. That includes menus, views,
actions, etc...

The source code of this module is available
[here](http://hg.tryton.org/trytond/file/tip/trytond/ir) for further reading.

#### res

The ``res`` module stands for *Resources*. It contains other resources that are
needed for the trytond server to behave as expected. Typically, you can find in
there all the models that are used for user / access-right management.

The source code of this module is available
[here](http://hg.tryton.org/trytond/file/tip/trytond/res) for further reading.

### xml

The ``xml`` section is the list of xml files that should be loaded by the
server when installing or upgrading your module. Here there is only
``library.xml``, which we will describe later on. The order is important here,
because the contents of a file may depend on that of another. So if the order
is wrong, installing or updating your server may fail because the server will
look for an entity it does not yet installed.

Those xml files are used to create the necessary informations in the database
for your module. This will usually include UI related elements (views, entry
points, etc...), authorizations defaults, and configuration elements. This will
be further detailed later on.

### The \_\_init\_\_.py file

Open the ``__init__.py`` file and write down the following:
``` python
from trytond.pool import Pool

import library


def register():
    Pool.register(
        library.Author,
        modules='library', type_='model')
```

