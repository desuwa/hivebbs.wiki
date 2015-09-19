# Temporary Doc Page

#### Admin page
It's at `/manage`. Disable `secure_cookies` if you don't have SSL or you won't be able to log in.

#### Per-board configuration
The *Config* field accepts the same options as in config.rb, in JSON format. Example:
```
{
  "forced_anon": true,
  "anon": "VIPPER"
}
```
Overridable options are `tegaki`, `anon`, `forced_anon`, `file_uploads`, `tegaki_width`, `tegaki_height`, `tegaki_data_limit`, `captcha`, `file_limits`, `file_types`, `thumb_dimensions`

#### Capcodes and posting commands.
Posting commands are entered in the *Name* field, use a hash (#) as separator and come after tripcodes.  
This can be used to implement all kind of inane features such as *fortune* and *dice rolls*. Right now it's only used for capcodes.

Example:
```
Name: VIPPER#secretviptripcode#command
  => VIPPER!3/XzkH/T1/Ze + effects of `command'
Name: #secretviptripcode#command
  => Anonymous!3/XzkH/T1/Ze + effects of `command'
Name: ##command
  => Anonymous + effects of `command'
```
Capcode commands are `capcode_{usergroup}`:

```
Name: ##capcode_admin
  => Anonymous!Admin
```

#### Tripcodes
The implementation is temporary and is likely to change:
```ruby
def make_tripcode(data)
  digest = OpenSSL::Digest.new('sha1')
  [OpenSSL::HMAC.digest(digest, TRIP_KEY, data)[0, 9]].pack('m0')
end
```

#### IPv6
It just works.  
IPv6 bans cover the /64 block.

#### Syntax highlighting inside code blocks
Download [Google Code Prettify](https://github.com/google/code-prettify). Don't use their hosted/autoloading version.

Put `prettify.js` inside `public/javascripts/prettify`.  
Pick a color theme and put the css inside `public/stylesheets/prettify`.  
Then add the paths to `views/assets.erb`:
````
<link rel="stylesheet" href="<%= asset('/stylesheets/prettify/Active4D.css'.freeze) %>">
<script type="text/javascript" src="<%= asset('/javascripts/prettify/prettify.js'.freeze) %>"></script>
````

#### Tegaki
Grab the files from [here](https://github.com/desuwa/tegaki).  
Put the *js* file into `/javascripts`, the *css* into `/stylesheets` and set the `tegaki` config option to `true`.  
File uploads need to be enabled, which means you'll also need ImageMagick.
