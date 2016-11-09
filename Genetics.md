Genetics can be used to *evolve* a robot instead of manually programming them. This process involves a [Genetic Algorithms](https://en.wikipedia.org/wiki/Genetic_algorithm) (GA) used to generate random robots, evaluate their fitness by scoring them, and advance generations of the "gene pool" within the simulation.

## Basics

Within the Sandbox go to `Tools => Genetics` or press `G` and it will open the genetic parameters window. There are many parameters and you can hover your mouse over them for a basic idea of how they work. You can leave the default parameters and press `Start` to begin evolving.

Once you have started the genetic simulation you will see a small pink cross on the map where your robot was located when the process began. This is called a "Spawn" and used to keep track of all the simulations you are providing to your robot. You can add additional spawns by right clicking on the map or using the `Spawn Manager`. The more scenarios you expose your robot to the better chance it has of developing successful strategies, but each scenario increases the simulation time.

After a short while you should see the score increase for your "Best" robot in the gene pool. This means it has done something like moving more tiles, collecting more gold, etc. based on the parameters you gave. At anytime you can go to the menu `Genetics => Flash Best` which will load the currently best evolved program into your sandbox robot and the debugger.

## Pinning

Each time you press `Start` you are seeding your gene pool with random programs. Anytime you wish you can "pin" your current best program using the `Genetics => Pin Best` menu. This will force the current best program to be part of the future genetic simulations. Pinning can be used for things as simple as ensuring your gene pool isn't lost when retraining to complex methods of cross-breeding.