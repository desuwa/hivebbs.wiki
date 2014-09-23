# Temporary Doc Page

#### Admin page
It's at `/manage`.

#### Per-board configuration
The *Config* field accepts the same options as in config.rb, in JSON format. Example:
```
{
  "forced_anon": true,
  "anon": "VIPPER"
}
```
Although, there's not much you can override for now.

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