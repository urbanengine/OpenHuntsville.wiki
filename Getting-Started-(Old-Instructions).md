# Getting Started (Old Instructions)

## Install Ruby, Ruby Gems, PostgreSQL and Pakyow

- [Ruby 2.4.0](http://www.ruby-lang.org/en/downloads/)
- [Ruby Gems](http://rubygems.org/pages/download)
- [PostgreSQL](http://www.postgresql.org/)
- `gem install pakyow`

## Set up DB

- Create Postgres DB
- Copy .env.example to .env and edit to contain your Postgres peoplename, password and database
  - You can also us the url in the Slack channel
- From the hntsvll directory, run the rake reset `bundle exec rake db:reset`

## Running the application

Start the app server in the command line:

  `bundle exec pakyow server`

You'll find your app running at [http://localhost:3000](http://localhost:3000)!