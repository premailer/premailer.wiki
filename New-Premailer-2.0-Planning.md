This is the new planning page for version 2.0.0. The old one is still [here](Old-Premailer-2.0-Planning).

If you're willing to contribute, please add your GitHub username to the list (preferably in alphabetical order).

- [@agis-](/agis-)
- [@amclin](/amclin)
- [@breckenedge](/breckenedge)
- [@dropofwill](/dropofwill)
- [@ethiraj](/ethirajsrinivasan)
- [@fphilipe](/fphilipe)
- [@pduersteler](/pduersteler)
- [@stujo](/stujo)
- [@terryyin](/terryyin)
- [@thedeerchild](/thedeerchild)

## Proposed Changes

- [ ] Drop ruby 1.8 support.
- [ ] Drop hpricot support since it's no longer maintained, doesn't support JRuby, and is merely an implementation detail the gem consumer doesn't really care about.
- [ ] Simplify the interface by only doing one thing, accepting an HTML string, a CSS string and inlining it.
    - [ ] The [options currently in 1.8.0](Premailer-Parameters-and-Options) are now documented so we can evaluate what should exist in 2.0
    - [ ] There are some vagaries around exactly how the CSS should be inlined, HTML Entities, UTF-8 encoding, base URLs, and such that lead to the contradictory mess that exists in 1.8
- [ ] Extract command line utility into a "plugin" gem premailer-cli.
- [ ] Create a "plugin" gem for generating text versions of emails.
- [ ] Remove CSS analysis, or extract into plugin gem.
- [ ] Create interface for third party plugins to extend Premailer.
- [ ] Fix special character encoding, ex. leave &mdash, &ndash, &copy, etc. alone (or at least give option to)
    - [ ] Hpricot supported this, but Nokogiri isn't as flexible https://github.com/premailer/premailer/issues/68#issuecomment-2032025
- [ ] The current `:preserve_styles` option has two responsibilities: the `link rel` stylesheets *and* the `<style>` styles. Break this into two distinct options that can be controlled separately.
- [ ] An option that automatically fetch images and data-uri as attachments.
