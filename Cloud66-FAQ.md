## How to connected to a totally locked server? (Cloud66 blocks all the ports)
* Download their toolbelt
* `cx ssh --stack "Staging" web`  -- to open firewall for 20 minutes
* ![In stack information](https://app.cloud66.com/stacks/47375/information) you can find a command to launch Rails console: `cd /var/deploy/service_alliance__3_/web_head/current; bundle exec rails c production`
