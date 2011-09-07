Premailer's options and interface have gotten pretty gnarly over the years.  I'm planning on cleaning things up significantly for a 2.0 release and looking for input.

In particular, I'm looking for comments and suggestions on the invocation order and what would work best for your uses.  Method naming suggestions, etc... are also welcome.

Premailer will target Ruby 1.9.2 and aim to have full character encoding support.  Ruby 1.8 will still be supported, but the character encoding support will be much more limited (i.e. only UTF-8).

Feedback is welcome via GitHub, Twitter (@TheCHANGELOG) or by e-mail: code@dunae.ca.

### Initializing


Each document will still require its own instance of Premailer.

Instead of trying to guess at the source (IO, raw HTML string, local file path) the constructor will rely on the first param's type.

```ruby
    pm = Premailer.new(source, {
      :verbose => false,
      :debug => false,
      :io_exceptions => false,
      :base_url => nil,
      :encoding => 'ascii-8bit'
    })
```

#### Source param

The source param can be:

  - `URI` for remote files
  - `IO` for local or remote files
  - `String` for raw HTML
  
#### Options

<dl>
  <dt>:verbose</dt>   <dd>IO object for message output</dd>
  <dt>:debug</dt>     <dd>IO object for message output</dd>
  <dt>:io_exceptions</dt> <dd>Raise IO exceptions?</dd>
  <dt>:base_url</dt>      <dd>URI object</dd>
  <dt>:encoding</dt>      <dd>The encoding of the source HTML</dd>
  
  
</dl>
    
### Append CSS to the document

Users will be able to add additional CSS to be inlined.  As with the constructor, the param's type will be used to figure out how to load the CSS.
    
    pm.add_css!(URI || IO || String)
    #> Boolean (success/failure)
    
    pm << (URI || IO || String)
    #> Boolean (success/failure)

### Output methods

All possible options are moved to one of the three output methods so that users can get multiple outputs without needing a new instance.

#### Make CSS inline

```ruby
  pm.to_inline({
    :adapter => :nokogiri,
    :remove_classes => false,
    :remove_ids => false,
    :absolute_links => true,
    :append_query_string => nil || String,
    :preserve_styles => false
  })
```
    #> String of HTML with inline CSS, absolute links, etc...
    
A Nokogiri or Hpricot document can also be generated for further modification.  The same options as `to_inline` apply to `to_inline_doc`.

```ruby
  pm.to_inline_doc(options)
```

    #> Nokogiri or Hpricot document with inline CSS, absolute links, etc...
    

#### Create a plaintext version

```ruby
    pm.to_plaintext({ 
      :line_length => 65
    })
    #> String of plain text
```

#### Get HTML and CSS warnings

This method would only be available after `to_inline` or `to_inline_doc` have been run.

```ruby
  pm.warnings({ :warn_level => Warnings::SAFE })
```
    #> Array of CSS and HTML warnings
    
### Other public methods

    pm.document
    #> Original Hpricot or Nokogiri document

## Another Concept

Premailer could extend Nokogiri::HTML::Document and move away from Hpricot entirely.

Advantages: easier manipulation of the DOM, easier interop with other scripts, plenty of nice convenience methods for free.

Disadvantages: losing the Hpricot parser.

The flow would look something like this:

```ruby
    pm = Premailer.new(source, {
      :verbose => false,
      :debug => false,
      :io_exceptions => false,
      :base_url => nil,
    })
```

    #> Nokogiri::HTML::Document
    
    pm.add_css!(source)
    #> Boolean
    
    pm.absolute_links!
    pm.remove_classes!
    pm.remove_ids!
    pm.remove_head_styles!
    pm.append_qs!('utm_source=email')
    #> Boolean (document is updated)

    # the main event
    pm.inline_css!     
    #> Boolean (document is updated)
    
    # output methods inherited from Nokogiri::XML::Node
    pm.to_s
    pm.to_xhtml
    pm.to_html
    #> String

    # selectors inherited from Nokogiri::XML::Node
    pm.css(sel)
    pm.xpath(sel)  
    
    pm.to_plaintext(options)
    #> String
    
    # retrieve the unmodified original
    pm.original
    #> Nokogiri::HTML::Document