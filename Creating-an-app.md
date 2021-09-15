# Creating an app

Creating an app for PiTFT Manager is fairly straightforward.

* First, create a new file in `apps/`, make sure it's a `.py` file
* Second, edit your file and start with this code:
```python
import logging
from apps import AbstractApp


class App(AbstractApp):
    def reload(self):
        self.blank()
```

Now you're ready to code! Use the Python Imaging Library to draw on `self.image`, or use some of the convenience functions provided by `AbstractApp`.