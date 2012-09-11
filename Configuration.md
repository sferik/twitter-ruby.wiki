## <a name="global"></a>Global configuration
Most examples show global configuration for simplicity:

```ruby
Twitter.configure do |config|
  config.consumer_key = YOUR_CONSUMER_KEY
  config.consumer_secret = YOUR_CONSUMER_SECRET
  config.oauth_token = YOUR_OAUTH_TOKEN
  config.oauth_token_secret = YOUR_OAUTH_TOKEN_SECRET
end
```

Subsequent requests can be made, like so:

```ruby
Twitter.update("I'm tweeting with @gem!")
```

## <a name="nonglobal"></a>Non-global configuration
More advanced users may need to make requests on behalf of multiple users with 
different OAuth credentials. In this case, you still probably want to specify 
the `consumer_key` and `consumer_secret` globally (in a Rails application, you 
might put this in `config/initializers/twitter.rb`):

```ruby
Twitter.configure do |config|
  config.consumer_key = YOUR_CONSUMER_KEY
  config.consumer_secret = YOUR_CONSUMER_SECRET
end
```

Then, specify the remaining configuration options when initializing a
`Twitter::Client`:

```ruby
@client = Twitter::Client.new(
  :oauth_token => "a user's OAuth token",
  :oauth_token_secret => "a user's OAuth secret"
)
```

You can then make requests as the authenticated user, like so:

```ruby
@client.update("Tweeting as the authenticated user!")
```

If you prefer, you can specify all configuration options when initializing a
`Twitter::Client`:

```ruby
@client = Twitter::Client.new(
  :consumer_key => "a consumer key",
  :consumer_secret => "a consumer secret",
  :oauth_token => "a user's OAuth token",
  :oauth_token_secret => "a user's OAuth secret"
)
```

This may be useful if you're using multiple consumer key/secret pairs for some
reason (e.g. to work around rate limiting).