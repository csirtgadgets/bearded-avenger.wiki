# Getting Started
**Do NOT try to install from the master repo.**

For installation instructions and various unix distribution guides, use the **DeploymentKit**.

https://github.com/csirtgadgets/bearded-avenger-deploymentkit/wiki

# Getting Involved
There are many ways to get involved with the project. If you have a new and exciting feature, or even a simple bugfix, simply [fork the repo](https://help.github.com/articles/fork-a-repo), create some simple test cases, [generate a pull-request](https://help.github.com/articles/using-pull-requests) and give yourself credit!

If you've never worked on a GitHub project, [this is a good piece](https://guides.github.com/activities/contributing-to-open-source) for getting started.

* [How To Contribute](contributing.md)  
* [Mailing List](https://groups.google.com/forum/#!forum/ci-framework)  
* [Project Page](http://csirtgadgets.org/collective-intelligence-framework/)
* [Advanced Help](https://csirtg.io/support)

# Architecture
```
                                                              cif-gatherer
                                                               ^        +
                                                               |        |
                                                               +        v
csirtg-smrt +--> cifsdk  +--------->  cif-httpd +------------> cif-router +-----> cif-store +-----> elasticsearch
                                                               +
                                           ^                   |        ^
                                           |                   |        |
                                           |                   v        +
                                           |                   cif-hunter
                                           +

                                        cifsdk
```