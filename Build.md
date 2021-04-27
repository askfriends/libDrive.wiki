You can either create a build locally, or create a build using GitHub actions.

## Building with GitHub actions

### Prerequisites

- A GitHub account
- A forked [libDrive/libDrive](https://github.com/libDrive/libDrive/fork) repository
- A GitHub personal [access token](https://github.com/settings/tokens)
  - Create the personal access token: <https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token>
  - Give permissions for `repo` (and `admin:org` if the repo is in an org not in your personal account)
- A GPG private key (only required if you also want to build for a heroku repository).
  - Creating a GPG key: <https://docs.github.com/en/github/authenticating-to-github/generating-a-new-gpg-key>
  - Adding a GPG key to your GitHub account: <https://docs.github.com/en/github/authenticating-to-github/adding-a-new-gpg-key-to-your-github-account>
  - Getting the GPG private key: `gpg --export-secret-keys GPG_ID_HERE | base64`

Once you've forked the repository, follow these steps:

### Setting up the workflow

1. Go to the secrets page of the repo (e.g. `https://github.com/USERNAME/libDrive/settings/secrets/actions`)
2. Add the following from the prerequisites:
  - `GPG_KEY`: the private key generated
  - `HEROKU_REPOSITRY`: (optional) the path of the heroku repository, not the URL (e.g. libDrive/heroku)
  - `PAT`: the GitHub personal access token

### Running the workflow

1. Go to the actions page on the forked repository (e.g. `https://github.com/USERNAME/libDrive/actions`)
2. Click the `Release` workflow
3. Then find the `Run workflow` button and click it
4. Fill in the fields, or use the default values if you only want to create a build from commits on the main libDrive repo branch
5. Press `Run workflow`, it'll take some time, but when it finishes, you can find the build in the releases tab of your forked repositry (e.g. `https://github.com/USERNAME/libDrive/releases`)
  
## Building locally

### Prerequisites

- [Git Bash](https://git-scm.com)
- [NodeJS](https://nodejs.org/en/download)
- [Yarn](https://classic.yarnpkg.com/en/docs/install)

To make a development build of libDrive's server locally, follow these steps:

1. Clone the libDrive repository with `git clone https://github.com/libDrive/libDrive.git`
2. Set the root of the cloned repository as your working directory with `cd libDrive`
3. Execute the server.sh bash script with `./scripts/server.sh`
4. When the script is executed, the path of the build will be in the local directory's `build` folder
