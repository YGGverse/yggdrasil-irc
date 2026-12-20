# IRC presets for the [Yggdrasil](https://yggdrasil-network.github.io/) network

> [!TIP]
> Add a new channel by submitting a [pull request](https://github.com/YGGverse/yggdrasil-irc/pulls)

## [Halloy](https://halloy.chat/)

``` config.toml
[servers.bashfail]
nickname = "ygg"
server = "ygg.bash.fail"
port = 6697
use_tls = true
dangerously_accept_invalid_certs = false
channels = []

[servers.benisnet]
nickname = "ygg"
server = "203:b00a:1684:860d:880f:ea9c:92dc:fabb"
port = 6667
use_tls = false
channels = ["#yggdrasil"]

[servers.bonobonet]
nickname = "ygg"
server = "200:6f99:2afe:41fd:fc3b:b1f7:af9d:f3a0"
port = 6667
use_tls = false
channels = ["#yggdrasil"]

[servers.ilita]
nickname = "ygg"
server = "324:71e:281a:9ed3::41"
port = 6667
use_tls = false
channels = ["#meshforum"]

[servers.octonet]
nickname = "ygg"
server = "200:eda5:b1:41e8:30bd:f072:83f3:4177"
port = 8000
use_tls = false
channels = []

# Internet only; uncomment or use the proxy option below
# [servers.libera]
# nickname = "ygg"
# server = "irc.libera.chat"
# port = 6667
# use_tls = false
# channels = ["#yggdrasil"]

# Uncomment to prevent remote content preload
# [preview]
# enabled = false

# [proxy.socks5]
# host = "127.0.0.1"               # yggstack
# host = "324:71e:281a:9ed3::fa11" # acetone's proxy
# port = 1080
```
