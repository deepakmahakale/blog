---
title: How to use Rails credentials with the config gem
description: &description >
  The config gem (rubyconfig/config) 5.7.0 can load Rails encrypted credentials into Settings. Turn on use_rails_credentials and call Settings.stripe.secret_key.
excerpt: *description
date: 2026-12-23 12:00:00 +0530
categories:
  - Rails
tags:
  - RubyGems
  - Config
  - Rails Credentials
header:
  og_image: /assets/images/opengraph/2026-12-23-how-to-use-rails-credentials-with-config-gem.png
---

We use the [config gem](https://github.com/rubyconfig/config){:target="_blank"} in most of our Rails projects to manage settings.
Until now it had no support for Rails credentials.

Settings go in `config/settings.yml` and the secrets usually come from ENV.

```yaml
# config/settings.yml
app_name: MyApp

stripe:
  publishable_key: pk_test_xxxxx
  secret_key: <%= ENV["STRIPE_SECRET_KEY"] %>
```

Rails already has encrypted credentials for secrets.
So you end up with `Rails.application.credentials` in some places and `Settings` in others.

config `5.7.0` was released today and it fixes this.
With the new `use_rails_credentials` option you can read Rails credentials through `Settings`.

<!--more-->

## Upgrade the config gem to 5.7

```ruby
# Gemfile
gem 'config', '~> 5.7'
```

```bash
bundle update config
```

## Add your secrets to Rails credentials

```bash
bin/rails credentials:edit
```

```yaml
stripe:
  secret_key: sk_test_xxxxx
  webhook_secret: whsec_xxxxx
```

Rails encrypts these and stores them in `config/credentials.yml.enc`.

## Turn on use_rails_credentials

`use_rails_credentials` is off by default.
Add the following in the initializer.

```ruby
# config/initializers/config.rb
Config.setup do |config|
  # ...
  config.use_rails_credentials = true
end
```

## Read credentials with Settings

Now you can read the credentials like any other setting.

```ruby
Settings.stripe.publishable_key # from settings.yml
Settings.stripe.secret_key      # from credentials
Settings.stripe.webhook_secret  # from credentials
```

Notice that the `stripe` key is present in both places.
The gem merges them, so you can keep the public values in the YAML file and the secrets in credentials.

You can remove the ERB line from `settings.yml` now.

```yaml
# Before
stripe:
  publishable_key: pk_test_xxxxx
  secret_key: <%= ENV["STRIPE_SECRET_KEY"] %>

# After
stripe:
  publishable_key: pk_test_xxxxx
```

## Per environment credentials

If you use separate credentials for each environment (Rails 6 and above), it works the same way.

```bash
bin/rails credentials:edit --environment production
```

In production Rails reads `config/credentials/production.yml.enc` and the gem picks up the values from there.

## Which value wins: settings.yml, credentials or ENV?

Credentials are loaded after all your settings files.
So if the same key is present in both, the value from credentials is used.

If you have `use_env` turned on, ENV still wins over credentials.

```
settings files < credentials < ENV
```

**NOTE:** Rails needs the master key to decrypt the credentials.
Make sure `RAILS_MASTER_KEY` is set or `config/master.key` is present on the server.
Otherwise `Settings.stripe.secret_key` will be `nil`.

A couple of other things:

- On Rails versions below 7.2, `Rails.application.secrets` is loaded as well.
- If you are not using Rails, this option does nothing.

That's it. Your secrets stay encrypted and the rest of your code keeps using `Settings`.

The PR for this was opened by [Alexander Dischberg](https://github.com/noxasch){:target="_blank"} back in March 2024.
I helped fix the failing CI on it so it could finally be merged.
Happy to see it out in a release.

## References

- [rubyconfig/config 5.7.0 release](https://github.com/rubyconfig/config/releases/tag/5.7.0){:target="_blank"}
- [rubyconfig/config#355](https://github.com/rubyconfig/config/pull/355){:target="_blank"}
- [Rails Guides: Custom Credentials](https://guides.rubyonrails.org/security.html#custom-credentials){:target="_blank"}
