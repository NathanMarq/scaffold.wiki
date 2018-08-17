**To run this VM, you should have Vagrant installed.**

If you don't have Vagrant, you can run the bootstrap.sh file directly within your virtual machine.

If you do use Vagrant, running vagrant up will automatically install everything you need, and you can follow the next steps

**After cloning the repo, start up the Vagrant box:**

`vagrant up`

`...`

`cd application`

`bower install`

`...`

`npm run build`

`...`

Navigate to `http://localhost:8000` in your browser to see the action!

**Run `npm run watch` for live editing and refreshes**

**NOTE:** The bootstrapping process should install all of the npm dependencies for you. In case you get any errors or permissions problems, delete the `node_modules` directory and re-run `npm install` from your host machine.
