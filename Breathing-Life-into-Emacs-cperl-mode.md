So what is this about?

The reason which made me eventually start this was actually Ovid's [Cor](https://github.com/Ovid/Cor/wiki).  Regardless of how the discussion will reshape it, chances are that we _will_ have some new OO keywords in Perl. I'd prefer to continue to use Emacs and cperl-mode as my IDE to write Perl.  And I _want_ to be able to jump around between different files of my project with ECB or speedbar.  So, I need Cor classes and methods to be recognized by these tools, which needs enhancements in cperl-mode.   So I decided to learn Emacs Lisp (or elisp for short).

Only then I realized that there are other Perl modules as well where I'd like to have guidance by syntax highlighting: "Keywords" which actually are just imported subs are defining the story of a module:
* `is`, `like`, and all the other stuff coming with the Test::* infrastructur.  I find it easier to count tests if they're colored in green (or whatever you like).
* `builder`, `enable` (or `enable_if`), `mount` from Plack::Builder.
* `has`, `with`, `extends` from the Moo* frameworks.

And, of course, on closer look it turned out that cperl-mode doesn't treat new features of Perl too well.

Also, I do not (yet) intend to change the behavior of existing Emacs features (beyond bug fixes) unless there's broad consensus amongst its users - which, I guess, is rather hard to get.

