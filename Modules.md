### About Modules

Houston's functionality may be extended through modules. For example:

 * **[Houston::Slack](https://github.com/houston/houston-slack)** gives Houston the ability to listen to messages—and respond—via Slack
 * **[Houston::Alerts](https://github.com/houston/houston-alerts)** gives Houston the ability to sync tasks from arbitrary sources and display them as a unified queue
 * **[Houston::Feedback](https://github.com/houston/houston-feedback)** adds a view for quickly importing, tagging, and searching project-specific feedback from customers
 * **[Houston::Roadmap](https://github.com/houston/houston-roadmap)** adds a view for planning project milestones


### Adding a Module

Add a module to your instance of Houston by listing it in your `Gemfile`:

```ruby
gem "houston-alerts", github: "houston/houston-alerts", branch: "master"
```

and by using it in `config/main.rb`:

```ruby
use :alerts
```

Some modules take configuration blocks:

```ruby
use :slack do
  token "xoxb-0000000000-abcdefghijklmnopqrstuvwx"
end
```


### Creating a new Module

Houston Modules are [Rails Engines](http://guides.rubyonrails.org/engines.html). Any routes you define will be mounted at `"/"` on your Houston instance. You can also create migrations, new models, and extend existing views in Houston as we will see later.

To create a new module, use Houston's generator:

```
gem install houston-core
houston new --module pomodoro
cd houston-pomodoro
bundle exec rake db:create db:migrate db:test:prepare
bundle exec rake test:all
```

Note that the module name is `Pomodoro`, but it is namespaced within `Houston::` (and the gem is prefixed with `houston-`).


