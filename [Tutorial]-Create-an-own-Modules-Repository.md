If you wan't to provide an own Modules Repository, you have two options:
* Using an GitHub repository
* Using your own Website or Domain

On both methods, following files are required and must be available at the HTTP-Endpoint:
* `/modules.list`
* `/modules.packages/`
* `/modules.packages/<module>`.zip
* `/<module>/`

# Add your Repository
> fruithost repository add `https://github.com/<User>/<Repository>/`

or

> fruithost repository add `https://example.com/`

Don't forget to fetch the new modules list with

> fruithost update

# Specification
These file has an list of all module names, separated on each line (Example: [modules.list](https://github.com/fruithost/Modules/blob/master/modules.list)):

```txt
your-module
second-module
whatever
```

On your GitHub repository or on your own server, the `modules.list` must be available on the root directory. Each module has their own directory with their module files (the `module.package` is required on each module). The directory `modules.packages` has the packed module files as `ZIP` format.

```txt
/your-module/
/second-module/
/whatever/
/modules.packages/
   - /your-module.zip
   - /second-module.zip
   - /whatever.zip
/modules.list
```

## Update an Module
You need to change two files for an update:
* Change the `module.package` and update their version
* Pack the module directory to `<module>.zip` and move it to the `modules.packages` directory

The module is ready for an update. If you run `fruithost update`, you will see the new version and can upgrade it with `fruithost upgrade <module>`.

## Conflicting
Be unique! If the user has some repositorys added and an module has the same name on an other repository, the modules will be have some conflicts.

**For sample:**

The added Repository `https://example.com` has the module `webserver`. An other repository with the URL `https://other.com/` has the same module with the name `webserver`. On update process, the user get some information:
![Conflict](https://abload.de/img/conflict4mja1.png)