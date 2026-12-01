## Installation on Windows

#### Cloning From GitHub
To clone the repository, use the following command with an **administrative shell**

```sh
git clone -c core.symlinks=true https://github.com/CircuitVerse/CircuitVerse.git --recursive
cd CircuitVerse
```

**Note:** If you want to contribute, first fork the original repository and clone your **forked** repository into your local machine. If you don't do this, you will not be able to make commits or change any files.
```sh
git clone -c core.symlinks=true https://github.com/<username>/CircuitVerse.git --recursive
cd CircuitVerse
```

- Use `git submodule update --init` to get the contents of the submodule if you missed using the `--recursive` option while cloning the repository or if you have already done so.

#### Dependencies
> Installation guide links have been added to each dependency
- [Git](https://git-scm.com/download/win) - using a GUI such as [SourceTree](https://www.sourcetreeapp.com/) or [GitHub Desktop](https://desktop.github.com/) can help
- [Ruby 4.0](https://www.ruby-lang.org/en/) (Install from [RubyInstaller Downloads](https://rubyinstaller.org/downloads/) or run `winget install RubyInstallerTeam.RubyWithDevKit.4.0`; Ruby `>= 3.3` is required)
    > During installation, you will be prompted to install MSYS2 & MINGW. Make sure to install those. 
- Redis 7.0 (at least)
    > Note : Redis 7.0 is not officially supported on Windows. Please note that any suggestions for unofficial software are provided solely for informational purposes, and their use is at your own risk.
    - Unofficial Windows port of Redis 7.0 
        - Clone the repository 
            ```bash
            git clone https://github.com/zkteco-home/redis-windows
            ```
        - `cd redis-windows`
        - Open powershell & Run `install_redis.cmd`
    - Memurai (Redis for Windows alternative)
        - Download the installer from [here](https://www.memurai.com/get-memurai)
        - Run the installer
- [ImageMagick](https://imagemagick.org/) - Image manipulation library
- [Node.js 22.x](https://nodejs.org/en/download)
- [Yarn](https://yarnpkg.com/getting-started/install)
- [CMAKE](https://cmake.org/install/)
- OpenSSL
- libpq-dev
- [PostgreSQL](https://www.postgresql.org/) (`12`) - Database


#### Setup
> **Note**: PostgreSQL and Redis *must* be running. PostgreSQL must be configured with a default user

1. Install Ruby bundler : `gem install bundler`
2. Install Ruby dependencies: `bundle install`
     * **Note:** On native Windows, if `rugged` (from the `test` group) fails to build with CMake, set `CMAKE_GENERATOR="Unix Makefiles"` (in PowerShell: `$env:CMAKE_GENERATOR = "Unix Makefiles"`) or skip the `test` group with `bundle config set --local without "test production"`. Note also that `stackprof` relies on POSIX signals and is not supported natively on Windows.
3. Install Yarn dependencies: `yarn`
4. Configure your PostgreSQL database in `config/database.yml` (copy `config/database.example.yml` to create the configuration file): 
     * **Windows (Command Prompt):** `copy config\database.example.yml config\database.yml`
     * **Windows (PowerShell):** `Copy-Item config\database.example.yml config\database.yml`
     * **Note:** The Postgres credentials need to be updated to match your currently running database.
5. Create database: `bundle exec rails db:create`
6. Run database migrations: `bundle exec rails db:migrate`
7. Seed the database with some data: `bundle exec rails db:seed`
8. Open GIT bash in current folder
9. Generate RSA keypairs
     ```bash
     openssl genrsa -out ./config/private.pem 2048
     openssl rsa -in ./config/private.pem -outform PEM -pubout -out ./config/public.pem
     ```
10. Run `./bin/dev` in **Git Bash** to start the application server, background job queue, and asset compiler.
     * **Note:** `bin/dev` is a Bash script and `Procfile.dev` expects `mailcatcher`. In PowerShell, you can instead run the services individually (`bundle exec rails server`, `yarn build:js --watch`, `yarn build:css:compile --watch`, and `bundle exec sidekiq`).

Navigate to `localhost:3000` in your web browser to access the website.