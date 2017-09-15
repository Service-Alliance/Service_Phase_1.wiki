Get one from production here:
https://app.cloud66.com/stacks/47322/managed_backups/4303

Connecting to Staging:
- `cx ssh -s "Staging Service Alliance" web`

locally:
- `cp ... tmp/latest.dump`
- `rake db:drop`
- `rake db:create`
- `rake db:rebuild`

to staging:
