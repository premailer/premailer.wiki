This is the new planning page for version 2.0.0. The old one is still [here](Old-Premailer-2.0-Planning).

If you're willing to contribute, please add your GitHub username to the list (preferably in alphabetical order).

- [@amclin](/amclin)
- [@elm232](/elm232)
- [@fphilipe](/fphilipe)
- [@pduersteler](/pduersteler)

## Proposed Changes

- Drop ruby 1.8 support.
- Drop hpricot support since it's no longer maintained, doesn't support JRuby, and is merely an implementation detail the gem consumer doesn't really care about.
- Simplify the interface by only doing one thing, accepting an HTML string, a CSS string and inlining it.
- Extract command line utility into a "plugin" gem premailer-cli.
- Create a "plugin" gem for generating text versions of emails.
- Create interface for third party plugins to extend Premailer.
- Fix special character encoding, ex. leave &mdash, &ndash, &copy, etc. alone (or at least give option to)
    - Hpricot supported this, but Nokogiri isn't as flexible https://github.com/premailer/premailer/issues/68#issuecomment-2032025