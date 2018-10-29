Using this project requires the following:

 - [Node](https://nodejs.org/en/) (10.12 at the time of writing, see [`.nvmrc`](https://github.com/HelpRefugees/project-flamingo/blob/master/.nvmrc) for any updates)
 - [Yarn](https://yarnpkg.com/en/) (1.10.1 at the time of writing, see the `"engines"` section of [`package.json`](https://github.com/HelpRefugees/project-flamingo/blob/master/package.json) for any updates)
 - [MongoDB](https://www.mongodb.com/)

Once you have the required dependencies you can run `yarn install:all` in the root project directory to install the required packages for both client and server, then `yarn ship` to execute all of the test suites and ensure everything is working correctly.

To simplify the development workflow, we also suggest the following:

 - [Node Version Manager](https://github.com/creationix/nvm)
 - [`direnv`](https://direnv.net/)
 - [Visual Studio Code](https://code.visualstudio.com) (the project comes with recommended extensions and some workspace settings overrides in the `.vscode` directory)
 - [`git-duet`](https://github.com/git-duet/git-duet) if pairing

## OS X

If you're using OS X you can use [pivotal/workstation-setup](https://github.com/pivotal/workstation-setup) to set up your machine; follow the installation instructions and run `./setup.sh node` to get started. Once the process has finished, run the following to install NVM, Yarn and Mongo:

```bash
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
nvm install 10.12
brew install yarn --without-node
brew install mongodb
brew services start mongodb
```