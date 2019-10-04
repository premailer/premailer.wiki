### Parameters
* **html** [Mixed] is the HTML data to process. It can be either an IO object, the URL of a remote file, a local path or a raw HTML string.  If passing an HTML string you must set the with_html_string option to true.
* **options** [Hash] the options to handle html with.

### Options
* **:line_length** [FixNum]  Line length used by to_plain_text. Default is 65.
* **:warn_level** [FixNum] What level of CSS compatibility warnings to show (see {Premailer::Warnings}).
* **:link_query_string** [String] A string to append to every <tt>a href=""</tt> link. Do not include the initial <tt>?</tt>.
* **:base_url** [String] Used to calculate absolute URLs for local files.
* **:css** [Array(String)] Manually specify CSS stylesheets.
* **:css_to_attributes** [Boolean] Copy related CSS attributes into HTML attributes (e.g. background-color to bgcolor). Default is true.
* **:css_string** [String] Pass CSS as a string
* **:remove_ids** [Boolean] Remove ID attributes whenever possible and convert IDs used as anchors to hashed to avoid collisions in webmail programs.  Default is false.
* **:remove_classes** [Boolean] Remove class attributes. Default is false.
* **:remove_comments** [Boolean] Remove html comments. Default is false.
* **:remove_scripts** [Boolean] Remove <tt>script</tt> elements. Default is true.
* **:preserve_styles** [Boolean] Whether to preserve any <tt>link rel=stylesheet</tt> and <tt>style</tt> elements.  Default is false.
* **:preserve_reset** [Boolean] Whether to preserve styles associated with the MailChimp reset code. Default is true.
* **:with_html_string** [Boolean] Whether the html param should be treated as a raw string. Default is false.
* **:verbose** [Boolean] Whether to print errors and warnings to <tt>$stderr</tt>.  Default is false.
* **:include_link_tags** [Boolean] Whether to include css from <tt>link rel=stylesheet</tt> tags.  Default is true.
* **:include_style_tags** [Boolean] Whether to include css from <tt>style</tt> tags.  Default is true.
* **:input_encoding** [String] Manually specify the source documents encoding. This is a good idea. Default is ASCII-8BIT.
* **:replace_html_entities** [Boolean] Convert HTML entities to actual characters. Default is false.
* **:escape_url_attributes** [Boolean] URL Escapes href, src, and background attributes on elements. Default is true.
* **:adapter** [Symbol] Which HTML parser to use, either <tt>:nokogiri</tt> or <tt>:hpricot</tt>.  Default is <tt>:hpricot</tt>. 
* **:output_encoding** [String] Output encoding option for Nokogiri adapter. Should be set to "US-ASCII" to output HTML entities instead of Unicode characters.