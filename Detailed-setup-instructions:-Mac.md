# Setup instructions: Mac
This is a Ruby on Rails API application with a PostgreSQL database. If you already have Ruby 3.2, PostgreSQL 14, and Ngrok installed, you can safely skip this page. I'm using Homebrew on a Macbook, and if you're using a similar machine and are stuck on how to run this app, you may find this guide helpful. You may also find it helpful even if you're not using a Mac, but you may need to look up commands that are appropriate for your system if that's the case.

1. Get [homebrew](https://brew.sh/)
You can check homebrew's site for the latest instructions, but here's what I used:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Installing Ruby
I used [rbenv](https://github.com/rbenv/rbenv) to install Ruby. Quick steps:
```
brew install rbenv ruby-build
rbenv init
# follow instructions provided by the output of rbenv init
rbenv install 3.2.2
gem install bundler
```
3. Installing PostgreSQL
You may have to tap the postgresql cask in order to get this to work. The output of the first command should let you know if that's something you need to do.
```
brew install postgresql@14
brew services start postgresql
# enter your password, and remember it for later! You'll need it during app setup (documented in the README)
```
4. Installing [ngrok](https://ngrok.com/)
Head to ngrok's website, and sign up for a free account. Once you're signed up, you should be able to find install instructions based on the type of machine you're running. Install it and add your authtoken.