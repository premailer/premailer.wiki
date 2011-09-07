I had a little bit of problems on this one, so I wrote a quick installation-guide that should get you up-and-running in no time (this is likely to work in most Linux-Distributions but tested only in Ubuntu 9.10):

1. Install the required packages: <pre>sudo aptitude install ruby-dev rubygems</pre>
2. Add gemcutter.org to gem-sources: <pre>sudo gem sources -a http://gemcutter.org</pre>
3. Install the gems: <pre>sudo gem install htmlentities premailer</pre>

Now you can write a little bit of HTML and use the test-script from the readme-file:

```ruby
require 'rubygems'
require 'premailer'

premailer = Premailer.new('test.html', :warn_level => Premailer::Warnings::SAFE)

# Write the HTML output
fout = File.open("output.html", "w")
fout.puts premailer.to_inline_css
fout.close

# Write the plain-text output
fout = File.open("output.txt", "w")
fout.puts premailer.to_plain_text
fout.close

# Output any CSS warnings
premailer.warnings.each do |w|
        puts "#{w[:message]} (#{w[:level]}) may not render properly in #{w[:clients]}"
end
```
