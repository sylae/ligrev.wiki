Ligrev has been rebuilt pretty much from the ground up to be easily extendable for developers and admins looking to add new commands. What follows is a simple how-to guide to make a simple command--in this case the :sybeam command included with Ligrev.

# Prepare for the journey ahead

When a command is run, Ligrev scans for any classes in the autoloader that have the same name in the Ligrev\Command. So, if I run `:foo`, Ligrev looks for `Ligrev\Command\foo`.

The command itself should be extended over the `Ligrev\command` class, which provides us with some handy methods and does some legwork in the constructor for us.

For most basic commands, we shouldn't need to worry about any of that. Stick with the default constructor, but implement a `process()` method. This method doesn't get any arguments, and we don't look at what it returns.

_**Note**: Ligrev will first call the constructor, then the `process()` method. In case you really needed to know that, there you go._

```php
<?php
namespace Ligrev\Command;

class sybeam extends \Ligrev\command {

  function process() {

  }

}
```

Yeah, pretty simple.

# Gather your tools

The command class we extend provides some handy tools for us to work with. You can view all of them in the API docs, but here's the big ones:

* **`$this->_split(string)`** - `_split()` will transform a string into an array of arguments (essentially explode() with spaces). The major benefit of this command is that it allows the user to escape spaces with backslashes.
* **`$this->text`** - This is the full text the user typed in, command and all, in string format.
* **`$this->_send(recipient, message, isMarkdown=true)`** - Send a message to the recipient
* **`$this->getDefaultResponse()`** - If a PM, this returns the MUC user's JID. Otherwise, it returns the MUC room's JID. Combine with `_send()` for great success.
* **`$this->fromJID`** - This returns an xmppEntity object for running commands off of true JIDs (probably a better idea to use permissions for this (IF THEY EXISTED YET)).
* **`$this->authorHTML`** - Throw this in the response/message string where you want the user's name to be. It'll add cadence-friendly classes while keeping a plaintext body for clients who don't support XMPP-IM.
* prolly more but it's late and im tired.

# Strike the earth!

Combine these bits as you would and you're all set! The following blob will allow a user with a *true JID* of 'sylae@calref.net' to spam the chat with 1-100 :sybeam: emotes.

```php
<?php

/**
 * makes many sybeams
 *
 * @license http://www.gnu.org/licenses/gpl-3.0.txt GNU General Public License 3
 * @author Sylae Jiendra Corell <sylae@calref.net>
 */

namespace Ligrev\Command;

class sybeam extends \Ligrev\command {

  function process() {
    if ($this->fromJID->jid->bare == "sylae@calref.net") { // make sure only sylae@calref.net can do anything
      $textParts = $this->_split($this->text);

      // \Ligrev\bc is a basic maths calculator. Use it anywhere a number is
      // expected to let users do, say, 2*(3+2) :sybeams:
      $sybeams = new \Ligrev\bc((array_key_exists(1, $textParts) ? $textParts[1] : 1));

      $num = max(1, min(100, $sybeams->result)); // ->result of the bc class is our number...or a string error...shhh
      $string = str_repeat(':sybeam:', $num);
      $this->_send($this->getDefaultResponse(), $string); // spam that shit, yo
    } // if
  } // process()

} // the whole fukken class
```

@TODO: make this less horrible