Sometimes things need to be done on the server, such as rake tasks, updating groups etc.... Here are some useful commands:

1. `shelly console` logs you into the shelly production console, so that you can do stuff like `Group.find_each(&:save)`

2. `shelly ssh` logs you onto the shelly server, so that you can do things like `rake do_awesome_stuff`

3. `shelly login` logs you onto shelly. From there you can deploy the app by doing `git push shelly`

4. `git push shelly` deploys the app

5. `shelly redeploy` redeploys the app if it's being annoying for some reason