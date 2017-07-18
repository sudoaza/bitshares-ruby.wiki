
RPC server login credentials can be configured with a hash:

```ruby
  Bithares.configure({
      rpc: {
        username: nil,
        password: nil,
        server: 'http://127.0.0.1:8090/' },
      wallet: nil })
```

Or stored in the following **environment variables**:

  `$BITSHARES_ACCOUNT`

  `$BITSHARES_PASSWORD`

__Environment variables override other configuration methods.__

From a **yaml configuration file**

```Ruby
Bitshares.configure_with 'path-to-yaml-file'
```

