**To run this VM, you should have Vagrant installed.**

If you don't have Vagrant, you can run the bootstrap.sh file directly within your virtual machine.

If you do use Vagrant, running vagrant up will automatically install everything you need, and you can follow the next steps

**After cloning the repo, start up the Vagrant box:**

`vagrant up`

**Then, from your local machine:**

`cd www/public_src/libs`

`bower install`

`cd ../../`

`grunt build`

Navigate to `http://localhost:8082` in your browser to see the action!

**Run grunt watch for live editing/minification:**

`grunt watch`